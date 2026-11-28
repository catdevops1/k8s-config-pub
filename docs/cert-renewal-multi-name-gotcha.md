# When one hostname blocks a certificate renewal

I run a single TLS certificate covering all the hostnames served by my Gateway.
It renewed itself quietly for months, then one day it didn't, and the way it
failed took a while to understand. This is what I learned.

## One bad name stops everything

An ACME order is all or nothing. If the certificate lists nine hostnames, all
nine have to pass validation. Eight passing and one failing gets you nothing.

That's easy to miss because nothing looks broken at first. The old certificate is
still valid, sites keep working, and the Certificate object still reports
`READY: True`. All that means is the certificate you already have hasn't expired
yet. It says nothing about whether the renewal went through.

The thing to check is the expiry date:

```bash
kubectl get certificate <name> -n <ns> -o jsonpath='{.status.notAfter}{"\n"}'
```

If that date is still the old one 30 days out, the renewal is stuck.

## The ways a name fails

**The DNS record is gone.** You retire or pause an app, delete its DNS record,
and forget that its hostname is still listed on the certificate. cert-manager
tries to reach it and gets nothing back:

```
Waiting for HTTP-01 challenge propagation: failed to perform self check GET request
... dial tcp: lookup app.your-domain.com on 10.96.0.10:53: no such host
```

A hostname lives in three places: the certificate, the tunnel or proxy config,
and DNS. Remove it from one and not the others and you've planted a failure that
won't show up until the next renewal, which could be months away. That delay is
what makes it confusing when it finally breaks.

**The name sits behind a login.** If a Zero Trust or SSO layer intercepts
requests before they reach the cluster, the challenge request gets a login page
instead of the token:

```
Waiting for HTTP-01 challenge propagation: did not get expected response when
querying endpoint, expected "<token>" but got: <!DOCTYPE html>...
```

HTTP-01 can't work here. Let's Encrypt can't log in. Either add a bypass rule for
`/.well-known/acme-challenge/*` or move to DNS-01.

**The solver can't create its route at all.** This one hit every name at once:

```
couldn't Present challenge ...: gateway api is not enabled
```

cert-manager only creates HTTP-01 solver routes on a Gateway when it runs with
`--enable-gateway-api`. I had upgraded cert-manager by re-applying the upstream
static manifest, which replaced the Deployment and quietly dropped the flag. The
solver pods started, but nothing routed traffic to them, so the challenges never
even reached Let's Encrypt. My Certificate and Issuer were in git; the controller
that reads them wasn't.

## Why it got worse over time

cert-manager keeps retrying a failing order, and with the HTTP-01 solver pointed
at a Gateway, each retry leaves another solver HTTPRoute behind. They pile up.

Every route change makes the Envoy Gateway control plane re-translate the whole
route set and push it again over xDS. As the pile grew, so did the work, until
the controller couldn't answer its health probes or renew its leader lease in
time and the kubelet started killing it. It restarted in a loop for hours.

Traffic never stopped, which is the interesting part. The Envoy proxies keep
serving the last configuration they were given, so visitors saw nothing wrong.
The cost only shows up when something needs to change: the renewed certificate
sat in its Secret and never reached Envoy, because the controller kept dying
before it could push it.

That's why it's worth checking what's actually on the wire rather than trusting
the Secret:

```bash
echo | openssl s_client -connect <YOUR-METALLB-IP>:443 -servername your-domain.com 2>/dev/null \
  | openssl x509 -noout -enddate
```

## Finding the stuck name

```bash
kubectl get challenges -A -o wide
```

Each pending challenge names the hostname and the reason. That one command would
have saved me a lot of guessing.

The leftover solver routes are visible too:

```bash
kubectl get httproute -n envoy-gateway-system | grep acme
```

They clean themselves up once the order completes. If the challenges are gone but
routes remain:

```bash
kubectl delete httproute -n envoy-gateway-system -l acme.cert-manager.io/http01-solver=true
```

## Getting out of it

The quick fix is to drop the hostnames that can't validate from the Certificate's
`dnsNames`. The names that already passed reuse their existing authorizations, so
issuance usually happens within a minute or two.

The real fix is DNS-01 with a wildcard:

```yaml
solvers:
  - dns01:
      cloudflare:
        apiTokenSecretRef:
          name: cloudflare-api-token
          key: api-token
```

```yaml
dnsNames:
  - your-domain.com
  - "*.your-domain.com"
```

DNS-01 proves you own the domain by writing a TXT record through your DNS
provider's API. It never visits the site, so the tunnel, the proxy, a login layer
and the state of the Gateway stop mattering. No solver pods, no solver routes, no
feature flag. And with a wildcard the certificate no longer lists individual app
hostnames, so adding, pausing or retiring an app can't break a renewal again.

One catch: a wildcard covers a single label. `*.your-domain.com` doesn't cover
the apex, so list both.

Give the API token only `Zone:DNS:Edit` and `Zone:Zone:Read`, scoped to your
zones, and keep it out of git. Mine lives in Vault and reaches cert-manager
through an ExternalSecret in the `cert-manager` namespace, which is where a
ClusterIssuer looks for its secrets.

### Don't hand-delete the order when you switch

After changing the Certificate, I deleted the old orders and challenges to "start
fresh". cert-manager had already created a new DNS-01 order on its own, and my
delete left the new challenges stuck at `Presented: true`, waiting on DNS
propagation, while the authoritative nameserver had no TXT record at all.

My best explanation: the deleted challenges' cleanup removed the records, the
recreated order reused the same authorizations (so the same TXT values), and the
new challenges saw the old records before the deletes landed and skipped creating
them.

When a DNS-01 challenge says "not yet propagated", ask the zone's authoritative
nameserver, not a public resolver, which may be caching the earlier "no record":

```bash
dig +short TXT _acme-challenge.your-domain.com @<your-zone-ns>.ns.cloudflare.com
```

Empty while the challenge says `Presented: true` means delete only the challenges
(not the order), and they'll recreate the records.

## Put the controller in git too

The Certificate and Issuer being in git didn't help when the thing that reads them
drifted. cert-manager now runs as an Argo CD Application: the Helm chart, pinned
to the version I was already running, with `releaseName: cert-manager` so Argo CD
adopted the existing resources instead of creating new ones. The first-sync diff
was only two labels per resource, but they landed in pod templates too, so the
pods rolled once.

Auto-sync runs with `prune: false`. Deleting cert-manager's CRDs deletes every
Certificate in the cluster, so nothing should remove them automatically.

## Make the certificate actually matter

While I was in the tunnel config, I found that every cloudflared rule had
`noTLSVerify: true`. cloudflared was accepting any certificate from Envoy,
expired or for the wrong name, and the public only ever saw Cloudflare's edge
certificate. My certificate wasn't protecting anything.

Now each rule verifies:

```yaml
- hostname: app.your-domain.com
  service: https://<envoy-gateway-metallb-ip>:443
  originRequest:
    originServerName: app.your-domain.com
```

The service is an IP, so `originServerName` tells cloudflared which name to send
as SNI and to check the certificate against. cloudflared reads its config only
at startup, so restart it after a change.

The trade-off: a broken certificate is now an outage instead of a silent no-op.
That's the right trade, but only with the monitoring below.

## What I'd monitor

- A Certificate stuck with an `Issuing` condition for more than an hour
- Expiry under 21 days, which means renewal has been failing for over a week
- With origin verification on: any tunnel hostname returning 502, which is what a
  certificate cloudflared rejects looks like from outside
- Restart count climbing on the Envoy Gateway control-plane Deployment, since
  nothing else makes that visible
