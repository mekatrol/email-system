# Secure Self-Hosted Webmail — Infrastructure and Security Architecture

| Field | Value |
|---|---|
| Document | architecture.md |
| Version | 1.0 — production architecture baseline for review |
| Date | 25 December 2026 |
| Companion | Web Mail Client Functional Specification (WMC-FS-001) |
| Runtime | Latest supported .NET LTS (currently .NET 10 LTS), Vue.js, ARM64 Linux |
| Security goal | Default deny, least privilege, explicit trust, defence in depth, no public ingress at home |

> **Deployment status:** Reference architecture and configuration templates, not an installation report. No live Cloudflare zone, VPS, Pi, mail infrastructure or identity provider has been inspected or configured. Replace all example public addresses, DNS names, secret references, image digests and network interfaces; confirm non-overlapping subnets, Cloudflare plan capabilities, Docker/firewall versions and actual traffic paths. Stage and test from a provider/local console before changing firewalls. Do not paste a generic configuration over an existing host without auditing its other services. Application-specific session persistence, authorisation, MIME parsing and other controls referenced here require implementation and verification.

## Contents

1. [Executive summary and security principles](#1-executive-summary-and-security-principles)
2. [Network topology, trust boundaries and port matrix](#2-network-topology-trust-boundaries-and-port-matrix)
3. [Layer 1 — Cloudflare](#3-layer-1--cloudflare)
4. [Layer 2 — Cloud VPS, WireGuard and Nginx](#4-layer-2--cloud-vps-wireguard-and-nginx)
5. [Layer 3 — Raspberry Pi, Docker and network firewall](#5-layer-3--raspberry-pi-docker-and-network-firewall)
6. [Authentication and session security](#6-authentication-and-session-security)
7. [ASP.NET Core and Vue.js security configuration](#7-aspnet-core-and-vuejs-security-configuration)
8. [Webmail content security and mail transport](#8-webmail-content-security-and-mail-transport)
9. [Deployment, secrets and operations](#9-deployment-secrets-and-operations)
10. [Security verification and incident response](#10-security-verification-and-incident-response)
11. [Decisions, limitations and references](#11-decisions-limitations-and-references)

## 1. Executive summary and security principles

The webmail service is exposed through a single canonical HTTPS origin: `https://webmail.example.com`. Cloudflare is the Internet-facing application gateway. A hardened Linux VPS runs Nginx and functions as an authenticated reverse proxy, not as a mail data store. The Raspberry Pi initiates an outbound WireGuard relationship with the VPS. All application requests travel over this private, authenticated tunnel to a single unprivileged ARM64 ASP.NET Core container. The home router has no public inbound port forwarding.

The Vue SPA and BFF (Backend-for-Frontend) share one browser origin. The browser authenticates using an opaque, secure session cookie; OAuth 2.0/OpenID Connect tokens, if required, remain server-side. Baseline mail access uses server-to-server authenticated IMAP to Dovecot and SMTP submission to Postfix. Mailboxes, original delivery recipients and authorised From identities are governed by the application's own access policy, not by claims from an untrusted email.

### 1.1 Security properties

- **No public home ingress:** No WAN port forwards, DMZ host, UPnP-created forwarding, public IPv6 application exposure or direct public SSH at home. WireGuard packets return through a Pi-initiated outbound NAT mapping/stateful firewall.
- **Zero Trust:** Neither LAN membership nor VPN membership is application authorisation. Authenticate each connection boundary, establish explicit proxy trust, and authorise every mailbox, message, attachment, search, send identity and operation.
- **Authenticated edge:** Full (strict) validates the VPS's TLS server certificate. A custom zone-specific or hostname-specific Authenticated Origin Pull (AOP) client certificate independently authenticates Cloudflare's connection for this deployment.
- **Important:** Cloudflare's default/global AOP certificate is shared across accounts. An IP allowlist and the global AOP certificate alone do not prove a request belongs to this Cloudflare account. The requirement to reject another Cloudflare account requires a dedicated client certificate and an exclusive origin trust anchor.
- **Trust minimisation:** The VPS is trusted to terminate HTTP TLS and construct forwarding headers. It must never become a general LAN router, mail relay or application credential store.
- **Least privilege:** Docker runs as a non-root UID, drops every Linux capability, denies privilege escalation, uses a read-only root filesystem and publishes one private port. Only the trusted reverse proxy can reach it.
- **Fail closed:** Expired/incorrect certificates, untrusted proxy headers, unapproved identity, revoked session, malformed/unsafe mail, failed attachment checks and unauthorised mailbox access deny the affected action.
- **Tokenless browser:** No access token, ID token or refresh token in localStorage, sessionStorage, IndexedDB, application state, frontend source or browser-readable cookies. The anti-CSRF request token is not an OAuth token and may reside in memory.
- **Mail is hostile input:** Every sender-controlled MIME part, header, attachment, URL and display name is untrusted. WAF and authentication do not make email HTML safe.
- **Accountability:** Independent human accounts and scopes, including shared catch-all mailboxes. Audit the acting individual and effective Send As identity internally without leaking internal details to recipients.
- **Continuous verification:** Security tests, least-privilege review, updates, logging, backup/restore and incident response are release and operational requirements.

### 1.2 Assumptions and exclusions

- The VPS is a dedicated public reverse-proxy appliance. It has provider-console access and is not running Docker or serving arbitrary applications on the same IP.
- The Pi is a dedicated webmail application host. The examples use a separate existing mail service on the LAN; if Postfix/Dovecot share the Pi, substitute explicit isolated mail-service networking and policy rather than opening the host broadly.
- The existing incoming mail delivery path is separate. Cloudflare's ordinary HTTP proxy does not deliver SMTP or IMAP. If public SMTP is necessary, the existing external mail ingress/relay must remain reachable independently of the home webmail connection. Do not expose the home Pi or add home port forwarding to implement Internet mail delivery.
- The default layout proxies **all** HTTP traffic to the Pi; the application serves the compiled Vue.js SPA. This is deliberately selected over splitting static assets between the VPS and Pi because it simplifies same-origin policies, CSP and deployment consistency.
- The reverse proxy uses HTTP inside WireGuard (encryption and peer authentication are provided by WireGuard). If the threat model requires TLS independently between processes, use HTTPS/mTLS on the tunnel in a separate reviewed change. A compromised VPS can otherwise observe and modify decrypted web traffic; AOP does not eliminate that risk.
- The database/session store technology is not selected here. Durable server-side ticket sessions, local users and authorisation, and encrypted application state are required. Their storage implementation belongs to an application/data architecture specification.
- Cloudflare terminates browser TLS and can see HTTP content. This architecture does not provide end-to-end encryption from browser to Pi or encrypt mail from sender to recipient. Approve Cloudflare as a data processor and assess privacy, jurisdiction, plan features and logs before production.

## 2. Network topology, trust boundaries and port matrix

### 2.1 Reference addressing

All public IPs and example.com hostnames below are documentation placeholders, not operational addresses.

| Component | Example value |
|---|---|
| Public application hostname | webmail.example.com |
| VPS public IPv4 | 203.0.113.10 |
| VPS public IPv6 (optional origin AAAA) | 2001:db8:100::10 |
| VPS public interface | ens3 |
| Approved administrator public IP (example) | 198.51.100.20/32 |
| VPS WireGuard IPv4 | 10.77.0.1/24 |
| Pi WireGuard IPv4 | 10.77.0.2/24 |
| Optional administrator WireGuard peer | 10.77.0.3/32 |
| WireGuard interface, both hosts | wg0 |
| Public VPS WireGuard listener | UDP 51820 |
| Pi local WireGuard listener | UDP 51821 (no router forwarding) |
| Pi LAN IPv4 | 192.168.50.20 |
| Pi LAN interface | eth0 (or wlan0, adjust accordingly) |
| Dedicated Docker bridge | br-webmail |
| Docker subnet | 172.30.77.0/24 |
| Docker bridge gateway | 172.30.77.1 |
| ASP.NET Core container IP | 172.30.77.10 |
| Published Pi host address/port | 10.77.0.2:5000 |
| Kestrel container port | TCP 8080 (HTTP within WireGuard path) |
| Existing managed mail server | mail.internal.example.com / 192.168.50.10 |
| Approved local DNS resolver | 192.168.50.53 |
| OIDC authority | Provider-specific HTTPS issuer; a specific approved tenant/authority |

Neither the Docker subnet nor VPN subnet may overlap the LAN, VPS provider network, other VPNs, or other Docker networks. Only the VPS and Pi exchange each other's VPN /32 routes; the network does not advertise the LAN or Docker subnet.

### 2.2 ASCII network and traffic flow

```text
                            INTERNET / UNTRUSTED NETWORK
+-------------------------+                           +--------------------+
| Browser                 |--- HTTPS TCP 443 -------->| Cloudflare Edge    |
| Vue SPA                 |    TLS 1.3 only           | Orange-cloud DNS   |
| __Host-webmail cookie*  |<-- validated edge cert ---| TLS ends here      |
| CSRF request header     |                           | WAF + rate limits  |
+-------------------------+                           | HTTP -> HTTPS      |
        | top-level OIDC HTTPS redirect                +---------+----------+
        +-------------------------------------------> IdP        |
                code + state return via Cloudflare               | HTTPS TCP 443
                                                                 | TLS (separate session)
                     VPS public firewall                         | Full (strict) server cert
                 Cloudflare IPv4/IPv6 only                       | custom zone/host AOP mTLS
                                                                 v
                                            +------------------------------+
                                            | VPS Linux / Nginx            |
                                            | ens3: 203.0.113.10:443       |
                                            | optional IPv6 :443          |
                                            | :80 CF-only, redirect/drop  |
                                            | TLS terminates here          |
      Admin IP/VPN only --> TCP 22 -------->|                              |
                                            | verify dedicated AOP CA      |
                                            | canonical Host + headers     |
                                            | wg0: 10.77.0.1               |
                                            +---------------+--------------+
                                                            |
                                  TCP: 10.77.0.1 -> 10.77.0.2:5000
                    HTTP request inside encrypted, authenticated WireGuard
                Host: webmail.example.com
                X-Forwarded-Host: webmail.example.com
                X-Forwarded-Proto: https
                X-Forwarded-For: validated Cloudflare visitor IP (one hop)
                Cookie: __Host-webmail=opaque-session
                X-CSRF-TOKEN: antiforgery request token for unsafe methods
                                                            |
                          WireGuard outer transport      UDP 51820 at VPS
                     Pi periodically sends packets -------> VPS public IP
                    +---------------------------------------------+
                    | HOME ROUTER: outbound allowed / stateful NAT|
                    | NO inbound public ports or exposed IPv6     |
                    +----------------------+----------------------+
                                           |
                                           v
                              +---------------------------+
                              | Pi ARM64 Linux host       |
                              | eth0: 192.168.50.20        |
                              | wg0: 10.77.0.2             |
                              | host INPUT default drop   |
                              | forward guard before Docker
                              | DNAT 10.77.0.2:5000       |
                              +------------+--------------+
                                           | br-webmail (IPv4 bridge)
                                           | source remains 10.77.0.1
                                           | TCP 172.30.77.10:8080
                                           v
                              +---------------------------+
                              | .NET 10 LTS BFF / API     |
                              | Vue static SPA (same host)|
                              | non-root, read-only FS    |
                              | exact proxy trust         |
                              | local users + mailbox ACLs|
                              +----+-----------------+----+
                                   |                 |
                  IMAPS TCP 993    |                 | HTTPS TCP 443
                  SMTP TCP 587     |                 | OIDC discovery, JWKS,
                  required TLS     |                 | code exchange
                                   v                 v
                       +-----------------+   +--------------------+
                       | Dovecot/Postfix |   | Approved IdP       |
                       | 192.168.50.10   |   | TLS validation     |
                       +-----------------+   +--------------------+

* The browser never sends its application cookie to the identity provider.
  Separate short-lived OIDC correlation/nonce cookies are used for the callback.
```

A visitor's browser never connects directly to the VPS's private VPN IP or Pi, and never establishes IMAP/SMTP sessions. The Pi does not initiate application HTTP requests to the browser. Inbound SMTP delivery to the mail store is a separately managed dependency.

### 2.3 Allowed flows

| Source | Destination | Protocol / port | Control |
|---|---|---|---|
| Internet visitor | Cloudflare edge | TCP 443, TLS 1.3; optional HTTP/3 UDP 443 if enabled | Edge certificates, WAF, rate limiting. HTTP TCP 80 only redirects at edge. |
| Cloudflare published IPv4/IPv6 ranges | VPS public address | TCP 443 | Host firewall, Full (strict), dedicated mTLS, exact host. |
| Cloudflare ranges | VPS TCP 80 | HTTP | Optional fixed canonical redirect only; never proxy application or cookies. Can close entirely once edge redirect confirmed. |
| Pi outbound NAT endpoint | VPS public IPv4 | UDP 51820 | WireGuard public-key authentication, fixed allowed tunnel address. |
| VPS wg0 address 10.77.0.1 | Pi 10.77.0.2 | TCP 5000 within WireGuard | Pi forwarding policy, Docker DNAT, source restriction. |
| Pi forwarded traffic | Container 172.30.77.10 | TCP 8080 | DNAT only from approved WG source/address/port; no direct routed access. |
| Administrator fixed IP and/or dedicated admin peer | VPS | TCP 22 | Firewall + SSH keys; no password or root login. |
| App | Mail server 192.168.50.10 | TCP 993 IMAPS; TCP 587 submission with mandatory STARTTLS | Mail account authorisation, certificate validation, Send As policy; no cleartext fallback. |
| App | Approved DNS resolver 192.168.50.53 | UDP/TCP 53 | Isolated resolver, query limits and controlled forwarding. |
| App | Approved OIDC provider | TCP 443 | Fixed issuer, validated TLS, controlled outbound requests. |
| Hosts | Approved update/registry/DNS/NTP services | HTTPS/DNS/NTP as required | Host egress policy and package signature verification. |

All other new inbound and forwarded traffic is denied. Established/related traffic and necessary ICMP/ICMPv6 control traffic are allowed for legitimate flows. The home router must also filter IPv6 inbound separately from IPv4 NAT.

## 3. Layer 1 — Cloudflare

### 3.1 DNS and TLS

1. Create A `webmail.example.com -> 203.0.113.10`, proxied (orange cloud). Add AAAA pointing to the VPS IPv6 only if IPv6 is correctly firewalled and tested.
2. Configure the public application domain and canonical host. Do not create any DNS-only alias for the origin or publish a home address. Point MX records only to the existing mail-delivery service, not the web proxy. Review history/other DNS records for origin disclosure; origin secrecy is not the defence.
3. SSL/TLS encryption mode: **Full (strict)**. Disable Automatic/Flexible fallback. Use an origin server certificate covering the canonical hostname, signed by a CA Cloudflare trusts (Cloudflare Origin CA or appropriate public CA).
4. Edge certificates: enable TLS 1.3, set **minimum TLS version 1.3**, enable Always Use HTTPS, and disable 0-RTT where configurable. Merely toggling TLS 1.3 on does not set the minimum. Prefer disabling early data on authenticated application paths because replays are undesirable.
5. HSTS: enable after validating all HTTPS behavior. Begin with a short duration in staging, then a production target of `max-age=31536000`. Do not enable includeSubDomains or preload for the entire domain until every affected domain is verified and the permanence is understood.
6. Enforce both HTTPS and the canonical Host at the origin. The Cloudflare minimum TLS setting is a browser-to-edge policy; the separate edge-to-origin TLS leg is configured and tested independently. Nginx permits TLS 1.2/1.3 for the origin leg (modern ECDHE/AEAD only); require TLS 1.3 there as an additional policy only after verifying Cloudflare origin support.

Example settings API (run from an authorised administration workstation; use a narrowly scoped zone-settings token, never a Global API Key or token embedded in a repo). Replace the zone ID and provide `CF_API_TOKEN` securely through the administration shell or secret manager:

```bash
set -euo pipefail
: "${CF_ZONE_ID:?Provide your Cloudflare zone ID}"
: "${CF_API_TOKEN:?Inject a scoped zone settings token securely}"

cf_setting() {
  curl --fail-with-body --silent --show-error \
    --proto '=https' \
    -X PATCH "https://api.cloudflare.com/client/v4/zones/${CF_ZONE_ID}/settings/$1" \
    -H "Authorization: Bearer ${CF_API_TOKEN}" \
    -H 'Content-Type: application/json' \
    --data "$2" | jq -e '.success == true'
}
cf_setting ssl '{"value":"strict"}'
cf_setting tls_1_3 '{"value":"on"}'
cf_setting min_tls_version '{"value":"1.3"}'
cf_setting always_use_https '{"value":"on"}'
# Where the setting is available and editable:
cf_setting 0rtt '{"value":"off"}'
unset CF_API_TOKEN
```

Avoid leaking the token through interactive command history, process inspection and diagnostic logs; prefer the dashboard or a secret-aware API client for provisioning. Explicitly inspect the zone settings after API calls and check plan-specific editability. HSTS is configured in the Edge Certificates dashboard with the approved max-age and subdomain/preload settings. Ensure a single effective HSTS policy, not contradictory duplicate values from layers.

### 3.2 Authenticated Origin Pulls (AOP): dedicated certificate required

AOP provides mTLS from Cloudflare to Nginx. It complements Full (strict), which authenticates Nginx to Cloudflare.

| Certificate | Installed at | Purpose |
|---|---|---|
| Browser-facing TLS server certificate | Cloudflare edge | Browser validates webmail hostname. |
| Origin TLS server cert + private key | VPS Nginx | Cloudflare validates origin hostname/certificate, Full (strict). |
| Dedicated AOP client leaf cert + private key | Cloudflare zone/hostname AOP configuration | Nginx validates that the TLS client possesses this deployment's key. |
| Dedicated AOP issuing CA cert only | VPS Nginx | Trust anchor to validate AOP client cert; no CA private key on VPS. |

The default Cloudflare AOP client certificate is global and shared. **Do not configure Nginx to trust it or a general public client CA when the requirement is account-specific origin isolation.** Configure custom zone-level or, preferably, per-hostname AOP, subject to plan availability. Use an exclusive private CA that signs only this deployment's AOP client certificate; never use it for other zones or unrelated clients.

Illustrative offline certificate provisioning commands (on a trusted workstation, not the VPS). Store CA key encrypted/offline; generated lifetimes are examples and must comply with Cloudflare's current accepted certificate constraints:

```bash
umask 077
mkdir -p webmail-aop && cd webmail-aop

# Exclusive CA; the CA private key remains on this offline workstation.
openssl genpkey -algorithm RSA -aes-256-cbc \
  -pkeyopt rsa_keygen_bits:3072 -out aop-ca.key
openssl req -x509 -new -sha256 -key aop-ca.key -days 1825 \
  -subj '/CN=Webmail Dedicated AOP CA' \
  -addext 'basicConstraints=critical,CA:TRUE,pathlen:0' \
  -addext 'keyUsage=critical,keyCertSign,cRLSign' \
  -out aop-ca.crt

# Leaf key must be in the form accepted by Cloudflare's secure upload.
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:3072 \
  -out aop-client.key
openssl req -new -key aop-client.key \
  -subj '/CN=webmail.example.com AOP client' -out aop-client.csr
cat > aop-client.ext <<'EXT'
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature
extendedKeyUsage=clientAuth
subjectKeyIdentifier=hash
authorityKeyIdentifier=keyid,issuer
EXT
openssl x509 -req -in aop-client.csr -CA aop-ca.crt -CAkey aop-ca.key \
  -CAcreateserial -days 365 -sha256 -extfile aop-client.ext -out aop-client.crt
openssl verify -purpose sslclient -CAfile aop-ca.crt aop-client.crt
```

- In Cloudflare SSL/TLS → Origin Server → Authenticated Origin Pulls, upload the **client leaf** and its private key under zone-level or per-hostname AOP. For hostname-specific AOP associate the cert with `webmail.example.com`; confirm activation. Do not upload the CA's signing private key.
- Copy only `aop-ca.crt` to `/etc/nginx/tls/aop-ca.crt` on the VPS. Install the independent origin server certificate and its private key at `/etc/nginx/tls/origin.crt` and `/etc/nginx/tls/origin.key`.
- In Nginx configure `ssl_client_certificate` to the exclusive CA and `ssl_verify_client on`. Keep AOP trust separate from the operating system public trust bundle. Apply the hostname/default-server configuration in section 4.
- In a controlled maintenance window stage verification, activate custom AOP, test through the zone, then require the certificate; do not admit unauthenticated traffic as an ongoing fallback. For an existing production service use staging or an isolated change window.
- Disable unrelated global AOP configuration where appropriate; global, zone and hostname settings are independent. Verify the actual certificate presented, not merely that a toggle is enabled.
- Before expiration, generate a new client leaf and rotate safely. For compromise or retirement where old leaf acceptance is unacceptable, switch to a new exclusive CA/trust bundle with a controlled overlap then remove the old trust anchor, or implement enforced revocation checking. Signing a new leaf under the same CA does not revoke the previous leaf.
- If your Cloudflare plan cannot support a custom certificate, **the account-specific AOP requirement is not met**. Do not silently substitute global AOP. Evaluate plan change or a separately approved private Cloudflare Tunnel architecture; the latter would be a change to this topology.

### 3.3 WAF, cache and rate-limiting policy

Enable Cloudflare managed WAF rules (including relevant OWASP ruleset where available), DDoS controls and appropriate bot mitigations. Tune on representative JSON, MIME attachment uploads and legitimate OIDC callbacks. Any exclusion must be narrowly scoped to a specific verified false-positive rule/path/method; no blanket WAF bypass.

Example Cloudflare rule-editor expressions. These are deployable expressions subject to the plan's available features; create separate zone rules in the indicated phase/UI rather than replacing an existing zone ruleset indiscriminately.

| Rule | Expression / conditions | Action |
|---|---|---|
| Canonical hostname (dedicated webmail-only zone; adjust in multi-host zone) | `http.host ne "webmail.example.com"` | Block (only if zone dedicated). In multi-host zone restrict webmail-specific rules by host and enforce at Nginx. |
| Block TRACE and CONNECT on webmail | `(http.host eq "webmail.example.com" and http.request.method in {"TRACE" "CONNECT"})` | Block |
| High-risk auth/API initiation | `(http.host eq "webmail.example.com" and (http.request.uri.path eq "/api/auth" or starts_with(http.request.uri.path, "/api/auth/") or starts_with(http.request.uri.path, "/signin-") or starts_with(http.request.uri.path, "/signout-")))` | Rate limiting, block/429 rather than interactive challenge on callback/API |
| General API | `(http.host eq "webmail.example.com" and (http.request.uri.path eq "/api" or starts_with(http.request.uri.path, "/api/")))` | Separate rate limiting, block/429 |
| Block OPTIONS if no CORS/preflight features are permitted (optional) | `(http.host eq "webmail.example.com" and http.request.method eq "OPTIONS")` | Block after verification; not required for same-origin SPA |

Proposed starting rate limits:

- Authentication initiation/recovery: 20 requests per 60 seconds per source IP (or plan-supported equivalent), 60-second block. Separate callback limit, e.g. 60 per 60 seconds, to protect OIDC without unnecessarily blocking users behind shared NAT.
- General API: 300 requests per 60 seconds per IP, 30–60-second mitigation; adjust using observed activity. Add application limits on individual user, mailbox, identity, recipients, costly search, upload, send and administrative action.
- Count on source IP and Cloudflare-required counting characteristics (e.g. colo ID). Cloudflare rate limits are not guaranteed global exact counters. Plan-specific periods, responses and features vary; select supported settings and test actual behavior.
- Keep URL normalisation consistent with origin routing, reject suspicious/ambiguous encoded paths, and cover every route alias. Never exempt an entire `/signin-*` family from protection just to fix a false positive.
- Never challenge a valid OIDC POST callback with interstitial UI without testing the complete flow. If a rate limit is hit, fail safely and let the person start login again. Apply per-account abuse protections at the IdP/BFF; IP controls alone are insufficient and can affect users behind NAT.

**Cache rule:** bypass Cloudflare cache for the entire webmail hostname at launch, including `/api/*`, `/signin-*`, `/signout-*`, attachments, downloads, message HTML and account pages. No cache-everything, APO, Always Online, Workers that alter visitor IPs or third-party analytics for this application. Require `Cache-Control: no-store` on authenticated data and auth responses. Later optimisation MAY cache only explicitly public, content-hashed Vue asset paths with no personal data; never cache responses that depend on Cookie or Authorization.

Do not allow untrusted Workers/Transforms to set visitor IP or forwarded identity headers. Keep Pseudo IPv4 off (or Add Header, not Overwrite Headers) to retain native visitor IPv6; retain Cloudflare's `CF-Connecting-IP` header. No unapproved origin Host rewrites or alternate backend targets.

**Origin bypass cannot be blocked by a WAF rule evaluated only at the edge.** If an attacker connects directly to the VPS, no Cloudflare rule will run. The actual enforcement is the VPS public IP allowlist, dedicated AOP, deny-by-default Nginx vhost, and absence of any direct Pi exposure.

### 3.4 Cloudflare administration

Enforce MFA (security keys/passkeys preferred), limited roles, separate zone-scoped API credentials, registrar protection and monitored DNS/SSL/WAF changes. All configuration changes require versioned change review without storing tokens or private keys in source. Use DNSSEC where appropriate with a validated registrar chain. Monitor AOP and origin certificate expiry and changes to origin IP ranges. Review Cloudflare data handling and log retention; avoid request/response body capture, cookies, auth codes and unredacted query strings.

## 4. Layer 2 — Cloud VPS, WireGuard and Nginx

### 4.1 VPS host baseline

- Maintained Linux distribution (e.g. current supported Debian/Ubuntu LTS), hardened packages only, Nginx TLS/real-IP module support, WireGuard, nftables and monitoring agents.
- No application secrets, IMAP/SMTP credentials, mail store, Docker socket or permanent mail caches on the VPS. HTTP necessarily becomes plaintext in Nginx process memory; prevent swap/crash dump exposure, use minimal logging, restrict filesystem and access.
- SSH only from explicit admin sources; key-only, no root/password login, no agent forwarding, no unnecessary TCP forwarding, and MFA or a hardware-backed key where appropriate. Preserve an out-of-band console for break-glass.
- Enable cloud-provider network ACL/security group restrictions as a second firewall where feasible. It must not be less protective than the host firewall except where a documented update limitation makes the host firewall authoritative.
- Disable IP forwarding on dedicated VPS; Nginx initiates a new TCP connection to the Pi, no routing/NAT between Internet and home LAN.

```ini
# /etc/sysctl.d/90-webmail-vps.conf
net.ipv4.ip_forward=0
net.ipv6.conf.all.forwarding=0
net.ipv4.conf.all.accept_redirects=0
net.ipv4.conf.default.accept_redirects=0
net.ipv4.conf.all.send_redirects=0
net.ipv6.conf.all.accept_redirects=0
```

Use `sysctl --system` after assessing existing interface setup. Do not disable ICMP or all IPv6 control-plane functions. Avoid strict reverse-path filtering if routing asymmetry would break a deliberate design; use tested anti-spoof policy.

### 4.2 WireGuard: no home router port forward

Install WireGuard and generate independent host keys on the relevant host. Never transmit private keys between hosts; exchange only public keys securely. Optional per-peer pre-shared keys provide additional defence but must be managed with the same care.

```bash
sudo install -d -m 0700 /etc/wireguard
sudo sh -c 'umask 077; wg genkey > /etc/wireguard/private.key; wg pubkey < /etc/wireguard/private.key > /etc/wireguard/public.key'
```

Do not regenerate over an active identity without an approved rotation plan.

**VPS `/etc/wireguard/wg0.conf`:**

```ini
[Interface]
Address = 10.77.0.1/24
ListenPort = 51820
PrivateKey = <VPS_PRIVATE_KEY>

[Peer]
# Existing Raspberry Pi
PublicKey = <PI_PUBLIC_KEY>
AllowedIPs = 10.77.0.2/32

# Optional distinct admin peer; only for VPS administration.
# [Peer]
# PublicKey = <ADMIN_PUBLIC_KEY>
# AllowedIPs = 10.77.0.3/32
```

**Pi `/etc/wireguard/wg0.conf`:**

```ini
[Interface]
Address = 10.77.0.2/24
ListenPort = 51821
PrivateKey = <PI_PRIVATE_KEY>

[Peer]
PublicKey = <VPS_PUBLIC_KEY>
Endpoint = 203.0.113.10:51820
AllowedIPs = 10.77.0.1/32
PersistentKeepalive = 25
```

- Use actual keys and endpoint. Private key files and `wg0.conf` are root-owned mode 0600. Do not use `SaveConfig=true` if configuration management owns the file.
- The VPS does not need the Pi's changing residential public IP or a configured Pi endpoint; WireGuard learns the authenticated roaming endpoint. The Pi initiates the handshake and maintains NAT state with keepalive.
- Use the literal VPS IP or a trusted DNS-only endpoint for WireGuard, not the proxied web hostname; Cloudflare's ordinary HTTP proxy does not proxy this UDP service.
- `AllowedIPs` both routes the intended address and constrains the peer's permissible inner source IP. Do not set `0.0.0.0/0`, broad LAN routes or overlapping peer AllowedIPs; this is not a general site-to-site VPN.
- No NAT or forwarding to the Pi LAN, no SSH forwarding through VPS by default, no public home mapping. VPS public UDP 51820 may need to accept all source IPs because the Pi roams; the WireGuard cryptographic handshake authenticates peers. Restrict to an approved source range if stable and operationally feasible.

```bash
sudo chmod 0600 /etc/wireguard/wg0.conf
sudo systemctl enable --now wg-quick@wg0
sudo wg show wg0
ip -4 addr show dev wg0
ip route get 10.77.0.2  # VPS; on Pi use 10.77.0.1
```

Verify latest handshake and transfer counters on both hosts. Default host firewalls may block ping; use a targeted TCP connectivity test after deployment, not broad new ICMP allowances. For key rotation, use a maintenance plan or parallel interface/new peer addressing; do not simply reuse the same AllowedIPs with two live competing peers.

### 4.3 VPS firewall — nftables (authoritative, IPv4 and IPv6)

This example uses **nftables**, not UFW. Do not manage the same rules with UFW/firewalld concurrently. It applies to a dedicated VPS with no Docker or other ruleset owner. Cloud-provider firewall should mirror the intent. Retain out-of-band console; replace the example admin IP first.

Install `nftables`, `curl`, `python3`, `util-linux` (flock) and Nginx. Create a fail-closed empty Cloudflare set file before first activation:

```bash
sudo install -d -m 0755 /etc/nftables.d /etc/nginx/snippets
sudo tee /etc/nftables.d/cloudflare-sets.nft >/dev/null <<'NFT'
set cf4 { type ipv4_addr; flags interval; }
set cf6 { type ipv6_addr; flags interval; }
NFT
sudo touch /etc/nginx/snippets/cloudflare-realip.conf
sudo chmod 0644 /etc/nftables.d/cloudflare-sets.nft /etc/nginx/snippets/cloudflare-realip.conf
```

**`/etc/nftables.conf` on dedicated VPS only:**

```nft
#!/usr/sbin/nft -f
# This host has a single firewall owner. Never use this global flush on Pi/Docker.
flush ruleset

define PUB = "ens3"
define ADMIN4 = 198.51.100.20
define ADMIN_WG = 10.77.0.3

table inet webmail_vps {
    include "/etc/nftables.d/cloudflare-sets.nft"

    chain input {
        type filter hook input priority filter; policy drop;
        ct state invalid drop
        iifname "lo" accept
        ct state established,related accept

        # Required control plane: diagnostics/PMTU and IPv6 neighbour discovery.
        ip protocol icmp icmp type {
            destination-unreachable, time-exceeded, parameter-problem
        } accept
        meta l4proto ipv6-icmp icmpv6 type {
            destination-unreachable, packet-too-big, time-exceeded,
            parameter-problem, nd-neighbor-solicit, nd-neighbor-advert
        } accept
        iifname $PUB ip6 saddr fe80::/10 ip6 hoplimit 255 \
            icmpv6 type nd-router-advert accept

        # Public TCP web ports restricted to Cloudflare's current published ranges.
        iifname $PUB ip saddr @cf4 tcp dport { 80, 443 } counter accept
        iifname $PUB ip6 saddr @cf6 tcp dport { 80, 443 } counter accept

        # WireGuard outer endpoint. Cryptographic authentication is done by WG.
        iifname $PUB udp dport 51820 counter accept

        # SSH: change placeholder or remove this rule and use the admin WG peer.
        iifname $PUB ip saddr $ADMIN4 tcp dport 22 ct state new counter accept
        # Only effective if an independent admin peer is configured.
        iifname "wg0" ip saddr $ADMIN_WG tcp dport 22 counter accept

        limit rate 5/second burst 10 packets log prefix "vps-input-drop " level info
        counter drop
    }

    chain forward {
        type filter hook forward priority filter; policy drop;
        # Nginx is a local proxy; no L3 transit routing.
    }

    chain output {
        type filter hook output priority filter; policy accept;
        # Explicit network egress hardening is addressed below.
    }
}
```

If the public IP is obtained through DHCPv4/DHCPv6, add only the provider-required DHCP client reply rules before activation; static addresses assumed in this example. IPv6 RAs may be essential to VPS default routing; restrict RA to the trusted link-local interface. If using no public IPv6, remove the AAAA record and still leave default-deny IPv6 filtering enabled.

```bash
sudo nft -c -f /etc/nftables.conf           # syntax check only
sudo nft -f /etc/nftables.conf              # atomic load from console
sudo systemctl enable --now nftables
sudo nft list table inet webmail_vps
```

Cloudflare allowlists begin empty; the application remains unreachable until a verified refresh succeeds. Established TCP connections accepted before deployment may remain active: close old origin connections at security cutover, or selectively purge conntrack during a controlled window. Do not flush all state during normal operation.

### 4.4 Cloudflare IPv4/IPv6 refresh — atomic sets + Nginx trust

Source of truth: `https://www.cloudflare.com/ips-v4` and `https://www.cloudflare.com/ips-v6`. Do not hardcode the IP list in this design. The same validated list feeds nftables and Nginx's trusted real-IP ranges.

Install the following as root-owned mode 0750 `/usr/local/sbin/refresh-cloudflare-ips`. This script runs after the VPS nftables table exists and Nginx configuration is installed (initial trust include may be empty). It serialises runs, uses TLS-validated downloads, bounds inputs, validates CIDRs, checks Nginx configuration, applies the nftables update as one transaction, keeps a last-known-good boot file and never opens all sources on failure.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
umask 077

exec 9>/run/lock/webmail-cf-ips.lock
flock -n 9 || exit 0
tmp="$(mktemp -d)"
trap 'rm -rf "$tmp"' EXIT
trap 'logger -p daemon.err -t webmail-cf-ips "Refresh failed; investigate, do not open origin"' ERR

for family in 4 6; do
  curl --fail --silent --show-error --proto '=https' \
    --connect-timeout 10 --max-time 30 --retry 2 --max-filesize 65536 \
    "https://www.cloudflare.com/ips-v${family}" -o "$tmp/v${family}"
done

python3 - "$tmp" <<'PY'
from pathlib import Path
from ipaddress import ip_network
import sys

d = Path(sys.argv[1])

def load(version):
    data = (d / f"v{version}").read_bytes()
    if not 0 < len(data) <= 65536:
        raise ValueError("Cloudflare IP response size unexpected")
    lines = [x.strip() for x in data.decode("ascii", errors="strict").splitlines()
             if x.strip()]
    # Fail closed on empty, unreasonably small or unexpectedly large lists.
    minimum = 5 if version == 4 else 2
    if not minimum <= len(lines) <= 256:
        raise ValueError(f"Unexpected IPv{version} Cloudflare list length")
    nets = []
    for line in lines:
        net = ip_network(line, strict=True)
        # Conservative sanity checks: do not admit private/default/broad routes.
        if (net.version != version or not net.is_global or
                net.prefixlen < (8 if version == 4 else 16)):
            raise ValueError(f"Unexpected network: {line}")
        nets.append(net)
    if len(set(nets)) != len(nets):
        raise ValueError("Duplicate CIDRs")
    if any(a.overlaps(b) for i,a in enumerate(nets) for b in nets[i+1:]):
        raise ValueError("Overlapping ranges; require review")
    return sorted(nets, key=lambda n: (int(n.network_address), n.prefixlen))

v4, v6 = load(4), load(6)
a4, a6 = ", ".join(map(str,v4)), ", ".join(map(str,v6))
(d / "sets.nft").write_text(
    f"set cf4 {{ type ipv4_addr; flags interval; elements = {{ {a4} }}; }}\n"
    f"set cf6 {{ type ipv6_addr; flags interval; elements = {{ {a6} }}; }}\n")
(d / "update.nft").write_text(
    "flush set inet webmail_vps cf4\n"
    "flush set inet webmail_vps cf6\n"
    f"add element inet webmail_vps cf4 {{ {a4} }}\n"
    f"add element inet webmail_vps cf6 {{ {a6} }}\n")
(d / "realip.conf").write_text("".join(
    f"set_real_ip_from {x};\n" for x in [*v4, *v6]))
PY

NFT_FILE=/etc/nftables.d/cloudflare-sets.nft
NGINX_FILE=/etc/nginx/snippets/cloudflare-realip.conf

# Prepare same-filesystem temporary files; verify the running table exists.
nft -c -f "$tmp/update.nft"
cp -p "$NGINX_FILE" "$tmp/old-realip.conf"
install -m 0644 "$tmp/realip.conf" "${NGINX_FILE}.new"
install -m 0644 "$tmp/sets.nft" "${NFT_FILE}.new"

# Trust the newly published set before opening new public ranges.
mv -f "${NGINX_FILE}.new" "$NGINX_FILE"
if ! nginx -t || ! systemctl reload nginx; then
  install -m 0644 "$tmp/old-realip.conf" "${NGINX_FILE}.new"
  mv -f "${NGINX_FILE}.new" "$NGINX_FILE"
  nginx -t && systemctl reload nginx || true
  logger -p daemon.err -t webmail-cf-ips "Nginx trust refresh failed"
  exit 1
fi

# Update IPv4 + IPv6 atomically, with no open interval.
if ! nft -f "$tmp/update.nft"; then
  install -m 0644 "$tmp/old-realip.conf" "${NGINX_FILE}.new"
  mv -f "${NGINX_FILE}.new" "$NGINX_FILE"
  nginx -t && systemctl reload nginx || true
  logger -p daemon.err -t webmail-cf-ips "Firewall refresh failed; previous sets retained"
  exit 1
fi
# Persist exact sets for reboot; if persistence fails, alert immediately.
mv -f "${NFT_FILE}.new" "$NFT_FILE"
logger -t webmail-cf-ips "Cloudflare IPv4, IPv6 and Nginx real-IP trust updated"
```

The validated list is not a cryptographic identity proof; HTTPS fetch plus exclusive AOP is essential. The script rejects large/strange changes; if Cloudflare legitimately changes range structure, investigate and approve before relaxing checks. A failed download does not empty existing live sets. No concurrent manual `nftables` reload during refresh; change management must use the same lock. If power loss or persistence failure occurs between commits, boot may retain the previous firewall set while Nginx contains the newer set; the origin remains restricted and Nginx will reject unrecognised proxy source/headers. Alert and rerun/reconcile immediately. Do not indiscriminately flush conntrack for an ordinary update.

**Cron-safe schedule:** use a root systemd timer (preferred) or cron, not both. For cron:

```cron
# /etc/cron.d/webmail-cloudflare-ips (root-owned, mode 0644)
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
17 3 * * * root /usr/local/sbin/refresh-cloudflare-ips
```

Manual first run from console, with Nginx configured:

```bash
sudo chmod 0750 /usr/local/sbin/refresh-cloudflare-ips
sudo /usr/local/sbin/refresh-cloudflare-ips
sudo nft list set inet webmail_vps cf4
sudo nft list set inet webmail_vps cf6
sudo nginx -t
sudo journalctl -t webmail-cf-ips --since yesterday
```

Monitor last successful update and list age (alert after 48 hours, or earlier based on availability requirements). Apply provider security-group equivalents through separately reviewed automation if supported. Rate-limited firewall drop logs must not become a disk-exhaustion vector.

### 4.5 Nginx security block and forward header trust

Use one canonical HTTPS virtual host; no alternative default website, API listening on another public port, WebSocket forwarding unless deliberately added, wildcard server_name, or unverified origin routes.

Make sure Nginx includes the real-IP module (`nginx -V`), uses a current OpenSSL/Nginx, and the default distribution site is removed after review. Store private origin key in root-restricted files, not the app's Docker secrets directory. `aop-ca.crt` is public trust material but root-controlled.

**`/etc/nginx/nginx.conf`** (dedicated VPS; adjust worker user/path for distribution):

```nginx
user www-data;
worker_processes auto;
pid /run/nginx.pid;

events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    server_tokens off;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305;
    ssl_prefer_server_ciphers on;
    ssl_early_data off;
    ssl_session_tickets off;
    ssl_session_cache shared:TLS:10m;
    ssl_session_timeout 10m;

    # Source trust is generated from Cloudflare's official IP lists.
    include /etc/nginx/snippets/cloudflare-realip.conf;
    real_ip_header CF-Connecting-IP;
    real_ip_recursive off;

    # Never log query strings (OIDC code/state), cookies, Authorization,
    # email content, or Referer. Even URL paths may contain identifiers;
    # restrict these logs and use route templates rather than raw paths if possible.
    log_format webmail_safe '$time_iso8601 request_id=$request_id '
        'client=$remote_addr edge=$realip_remote_addr '
        'method=$request_method status=$status request_time=$request_time '
        'upstream_time=$upstream_response_time mtls=$ssl_client_verify';
    access_log /var/log/nginx/webmail-access.log webmail_safe;
    error_log /var/log/nginx/webmail-error.log warn;

    client_header_timeout 10s;
    client_body_timeout 30s;
    send_timeout 30s;
    keepalive_timeout 30s;
    client_max_body_size 25m; # example; align with Cloudflare/ASP.NET/Postfix
    limit_conn_zone $binary_remote_addr zone=webmail_conn:10m;
    limit_req_zone $binary_remote_addr zone=webmail_rate:10m rate=30r/s;

    upstream webmail_pi {
        server 10.77.0.2:5000;
        keepalive 16;
    }

    # Never accept TLS to unrecognised names. Requires supported Nginx version.
    server {
        listen 443 ssl default_server;
        listen [::]:443 ssl default_server;
        server_name _;
        ssl_reject_handshake on;
    }

    # Optional CF-only port 80: fixed redirect, no upstream, no user cookies needed.
    server {
        listen 80 default_server;
        listen [::]:80 default_server;
        server_name _;
        return 444;
    }
    server {
        listen 80;
        listen [::]:80;
        server_name webmail.example.com;
        return 308 https://webmail.example.com/;
    }

    server {
        listen 443 ssl;
        listen [::]:443 ssl;
        server_name webmail.example.com;

        ssl_certificate     /etc/nginx/tls/origin.crt;
        ssl_certificate_key /etc/nginx/tls/origin.key;

        # CUSTOM zone/hostname-specific AOP issuing CA ONLY.
        ssl_client_certificate /etc/nginx/tls/aop-ca.crt;
        ssl_verify_client on;
        ssl_verify_depth 2;

        # Exact canonical host even if TLS SNI selected this server.
        if ($host != webmail.example.com) { return 421; }
        if ($http_host = "") { return 400; }
        # Require successful real-IP restoration; absent/invalid header fails closed.
        if ($remote_addr = $realip_remote_addr) { return 400; }

        limit_conn webmail_conn 40;
        limit_req zone=webmail_rate burst=60 nodelay;
        limit_req_status 429;
        limit_conn_status 429;

        # Origin headers complement app policy. CSP is generated route-specifically
        # by the BFF (safe email iframe policy differs from main SPA policy).
        add_header Strict-Transport-Security "max-age=31536000" always;
        add_header X-Content-Type-Options "nosniff" always;
        add_header Referrer-Policy "no-referrer" always;
        add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;

        location / {
            proxy_pass http://webmail_pi;
            proxy_http_version 1.1;
            proxy_bind 10.77.0.1;
            proxy_connect_timeout 5s;
            proxy_send_timeout 30s;
            proxy_read_timeout 60s;
            proxy_next_upstream off;

            # Explicit allowlist: discard ALL incoming request headers,
            # including Forwarded, X-Forwarded-* and internal identity headers;
            # construct trusted headers from proxy state only.
            proxy_pass_request_headers off;
            proxy_set_header Host webmail.example.com;
            proxy_set_header X-Forwarded-Host webmail.example.com;
            proxy_set_header X-Forwarded-Proto https;
            proxy_set_header X-Forwarded-For $remote_addr;
            proxy_set_header X-Request-ID $request_id;
            proxy_set_header Connection "";

            # Pass only application-required browser headers.
            proxy_set_header Cookie $http_cookie;
            proxy_set_header Content-Type $http_content_type;
            proxy_set_header Accept $http_accept;
            proxy_set_header Accept-Language $http_accept_language;
            proxy_set_header Origin $http_origin;
            proxy_set_header Sec-Fetch-Site $http_sec_fetch_site;
            proxy_set_header Sec-Fetch-Mode $http_sec_fetch_mode;
            proxy_set_header X-CSRF-TOKEN $http_x_csrf_token;
            proxy_set_header User-Agent $http_user_agent;
            proxy_set_header If-Match $http_if_match;
            proxy_set_header If-None-Match $http_if_none_match;
            proxy_set_header If-Modified-Since $http_if_modified_since;
            proxy_set_header Range $http_range;

            # Nginx computes request framing. Do NOT blindly copy raw
            # Content-Length, Transfer-Encoding, Upgrade, or Authorization.
            # No caching of authenticated content or upload/body spool to disk.
            proxy_cache off;
            proxy_buffering off;
            proxy_request_buffering off;
            proxy_max_temp_file_size 0;
            proxy_redirect off;
        }
    }
}
```

Notes:

- Request-header allowlisting goes beyond clearing a few named headers. No user-supplied `X-Original-*`, `X-Forwarded-Prefix`, `Forwarded`, client-certificate forwarding or application identity header crosses the proxy. Do not use `$proxy_add_x_forwarded_for`, which includes attacker-controlled inbound history.
- `$remote_addr` is restored by the real-IP module only when the immediate source is in the trusted Cloudflare list. The origin requests a dedicated certificate and the firewall restricts the TCP source. `$realip_remote_addr` preserves Cloudflare source for restricted diagnostics.
- The equality check deliberately rejects an absent/malformed real-IP header and may reject unusual valid requests whose visitor IP equals the immediate edge IP; do not accommodate unapproved Workers or unusual proxy chains by trusting arbitrary headers. Verify legitimate IPv4/IPv6, including CORS-free OIDC redirects.
- Buffers are disabled for application/mail data; Nginx necessarily holds some data in process memory. Request streaming must be supported by upstream/framework; validate large uploads using the actual Nginx version. Prevent temporary body files where possible, encrypt/restrict any necessary temp directories, exclude them from backups, and never treat flags as a guarantee that data cannot reach memory/swap/core dumps.
- `proxy_next_upstream off` prevents reverse-proxy retries of sends. BFF submission deduplication is still mandatory (network failures and browser retries can occur).
- No generic cross-origin Authorization passthrough; this is a same-origin cookie BFF. WebSockets/SSE or other special headers require a reviewed design (default is HTTP JSON/polling).
- Nginx standard error logging can include a raw request context/query even though the access log format does not. Restrict access, short retention and sanitise/redact downstream; do not enable debug logs in production. OIDC `response_mode=form_post` may reduce codes in URLs where supported; this template uses query callbacks and mandates that app/edge telemetry not retain query strings.
- Port 80 only has a fixed redirect and rejects noncanonical hosts; it never proxies. Prefer closing it in nftables/provider ACL if edge Always Use HTTPS is verified. Any traffic accepted on 80 is not mTLS-authenticated, so it must never receive mail or session data.
- Configure Cloudflare/HSTS consistently; deploy final one-year HSTS only after staging and plan approval. Do not add a global `X-Frame-Options: DENY` if the app deliberately embeds a same-origin sandboxed message frame.

```bash
sudo nginx -t
sudo systemctl reload nginx
sudo /usr/local/sbin/refresh-cloudflare-ips
sudo journalctl -u nginx --since today
```

Ensure systemd orders the public Nginx service after the VPS firewall (and optionally wg0). An absent tunnel must yield an accurate 502/504/503 service-unavailable response, not redirect to the home IP. Enforce process hardening (NoNewPrivileges, syscall restrictions, restricted writable dirs) through tested systemd overrides appropriate to the packaged Nginx master and required privileged socket binding, without breaking certificate reloads. Use a dedicated log rotation policy.

## 5. Layer 3 — Raspberry Pi, Docker and network firewall

### 5.1 Pi and home network hardening

- Use supported 64-bit ARM Linux, secure boot/storage where available, reliable SSD, appropriate UPS and monitoring; do not use a 32-bit image for this build.
- On the router disable UPnP/NAT-PMP/PCP automatic port mapping, DMZ host, remote administration and public port forwards. Check both IPv4 and IPv6 WAN rules. DHCP reservation or static LAN address simplifies policy, but the app is reachable only via its WireGuard IP.
- Keep the Pi on a dedicated service VLAN where feasible. Deny unrestricted IoT, guest Wi-Fi, or other LAN access. No public Docker API, database, SSH or debugging ports.
- Baseline Pi administration is local console; this avoids opening any SSH service to web-proxy traffic. An approved additional admin route must be narrowly scoped and strongly authenticated (e.g. an independently authenticated admin VPN/peer with its own firewall rule). Do not enable broad routing between admin, VPS, Pi and LAN.
- Install Docker Engine/Compose from trusted signed package repositories; keep Docker's built-in packet filtering enabled. Use its normal iptables firewall backend for this example. For distros with iptables-nft, the `iptables` frontend must operate on the same rules used by Docker. Native nftables policy below independently protects forwarded traffic.
- Never put a normal user in the docker group merely to run the application; controlling a rootful Docker daemon is effectively privileged host access. Restrict Docker socket to approved operators and deployment automation. Do not mount it into any service.
- The service has no direct router dependency for incoming application access beyond established outbound VPN traffic; cloud outages fail closed without exposing another public path.

### 5.2 Docker daemon and forwarding policy

Check existing networks first. For a dedicated Pi, merge these settings into `/etc/docker/daemon.json`, validating with the installed Docker version before restarting:

```json
{
  "iptables": true,
  "ip6tables": true,
  "firewall-backend": "iptables",
  "userland-proxy": false,
  "allow-direct-routing": false,
  "log-driver": "local",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

Do not disable Docker's packet filtering; doing so can break NAT, port publishing and isolation. Do not set `ip-forward-no-drop` to weaken Docker's forwarding defaults. Docker Engine versions must support the selected options; for a version with iptables as its only/default backend, omit the unsupported explicit `firewall-backend` field rather than switching silently. Validate the exact config.

```bash
sudo dockerd --validate --config-file=/etc/docker/daemon.json
```

Unlike the dedicated VPS, Pi IPv4 forwarding is needed for Docker bridge DNAT/SNAT. It does not make the Pi a general router because the dedicated nftables FORWARD chain denies other transit.

```ini
# /etc/sysctl.d/90-webmail-pi.conf
net.ipv4.ip_forward=1
net.ipv6.conf.all.forwarding=0
net.ipv4.conf.all.accept_redirects=0
net.ipv4.conf.default.accept_redirects=0
net.ipv4.conf.all.send_redirects=0
net.ipv6.conf.all.accept_redirects=0
```

Enable IPv6 forwarding only after explicitly designing IPv6 container security. IPv6 remains enabled for normal host control plane where required; no IPv6 container port publishing or unrestricted forwarded flows.

### 5.3 Primary Pi nftables firewall — INPUT and FORWARD

**Docker bypass pitfall:** an ordinary published port typically DNATs in PREROUTING and goes through FORWARD, not INPUT. UFW's inbound deny by itself may not stop Docker. Publishing on a specific IP is necessary but not sufficient; verify source interface, source address, original destination and post-NAT destination. Maintain a pre-Docker forwarding guard.

The sample assumes one dedicated container bridge `br-webmail`; no unrelated Docker workloads. This independently owned nftables table runs before Docker's filter chains but after destination NAT, and uses drop policy on both input and forward. An nftables accept in one base chain does not necessarily override a later Docker chain drop; test the full path. Native nftables drops remain authoritative.

**`/etc/nftables.d/webmail-pi.nft`:**

```nft
# This file replaces only our own table in one transaction.
# The service pre-creates it if absent. Never use "flush ruleset" on Docker hosts.
delete table inet webmail_pi

define VPS_WG = 10.77.0.1
define PI_WG = 10.77.0.2
define APP_IP = 172.30.77.10
define MAIL_IP = 192.168.50.10
define DNS_IP = 192.168.50.53
define LAN = "eth0"
define APP_BRIDGE = "br-webmail"

table inet webmail_pi {
    # Non-public/special-use IPv4 destinations: not permitted via generic HTTPS egress.
    # The explicit mail/DNS rules below allow only necessary local services.
    set blocked_https4 {
        type ipv4_addr
        flags interval
        elements = {
            0.0.0.0/8, 10.0.0.0/8, 100.64.0.0/10, 127.0.0.0/8,
            169.254.0.0/16, 172.16.0.0/12, 192.0.0.0/24,
            192.0.2.0/24, 192.168.0.0/16, 198.18.0.0/15,
            198.51.100.0/24, 203.0.113.0/24, 224.0.0.0/4, 240.0.0.0/4
        }
    }

    chain input {
        type filter hook input priority -10; policy drop;
        ct state invalid drop
        iifname "lo" accept
        ct state established,related accept

        # Pi host control-plane traffic. No new application or SSH listener
        # reachable from eth0/wlan0. WG return UDP is covered by conntrack.
        ip protocol icmp icmp type {
            destination-unreachable, time-exceeded, parameter-problem
        } accept
        meta l4proto ipv6-icmp icmpv6 type {
            destination-unreachable, packet-too-big, time-exceeded,
            parameter-problem, nd-neighbor-solicit, nd-neighbor-advert
        } accept
        iifname $LAN ip6 saddr fe80::/10 ip6 hoplimit 255 \
            icmpv6 type nd-router-advert accept

        # If using DHCP, uncomment only as required on the known physical interface:
        # iifname $LAN udp sport 67 udp dport 68 accept
        # iifname $LAN ip6 saddr fe80::/10 udp sport 547 udp dport 546 accept

        # No INPUT allow for host port 5000: legitimate DNAT is FORWARDed.
        # If a local process starts listening on 5000, it is not exposed.
        # Likewise, no new physical-interface UDP 51821, SSH or Docker API.
        limit rate 5/second burst 10 packets log prefix "pi-input-drop " level info
        counter drop
    }

    chain forward {
        type filter hook forward priority -10; policy drop;
        ct state invalid drop
        ct state established,related accept

        # ONLY the VPS can reach the published container service.
        # Evaluate both the original pre-DNAT destination and actual destination.
        iifname "wg0" oifname $APP_BRIDGE ip saddr $VPS_WG \
            ip daddr $APP_IP tcp dport 8080 ct status dnat \
            ct original ip daddr $PI_WG ct original proto-dst 5000 \
            ct state new counter accept

        # Fixed authorised mail server and ports, no generic LAN access.
        iifname $APP_BRIDGE oifname $LAN ip saddr $APP_IP \
            ip daddr $MAIL_IP tcp dport { 993, 587 } counter accept

        # DNS. Docker's embedded DNS often forwards via host resolver;
        # this also covers direct authorised resolver traffic from the container.
        iifname $APP_BRIDGE oifname $LAN ip saddr $APP_IP ip daddr $DNS_IP \
            udp dport 53 counter accept
        iifname $APP_BRIDGE oifname $LAN ip saddr $APP_IP ip daddr $DNS_IP \
            tcp dport 53 counter accept

        # Approved OIDC HTTPS egress. See strict hostname egress requirements:
        # deny internal/special addresses; allow IPv4 public TLS only at L3/L4.
        # This is not a domain allowlist. An egress proxy is preferable if available.
        iifname $APP_BRIDGE oifname $LAN ip saddr $APP_IP \
            ip daddr != @blocked_https4 tcp dport 443 counter accept

        # Everything else: no direct routed container connections, no LAN->container,
        # no VPN->LAN transit, no other ports, no arbitrary IPv6 container routing.
        limit rate 5/second burst 10 packets log prefix "pi-forward-drop " level info
        counter drop
    }

    chain output {
        type filter hook output priority filter; policy accept;
        # Host is a separate privileged trust domain; apply controlled host egress
        # policy after inventorying update, DNS, NTP, registry and VPN dependencies.
    }
}
```

This permits the app only its limited LAN mail/DNS dependencies and public IPv4 HTTPS for IdP endpoints. Prevent SSRF in the application: do not accept untrusted URLs, do not auto-fetch email images, fix allowed IdP endpoints to configured HTTPS authorities, control redirects and DNS resolution, and restrict the egress proxy/destination policy as described in section 8. If using a LAN-hosted OIDC server, add a narrowly scoped explicit rule for its approved IP/443 instead of weakening the private-address deny list. Add separately reviewed rules for scanner, database or audit services only when their architecture is selected. The application's own trust in TLS and fixed DNS names remains mandatory.

**Load without touching Docker-managed tables.** Use a dedicated persistent systemd service rather than a distro `nftables.service` that globally flushes rules during stop/reload. Pi console only; inspect pre-existing firewall services first and migrate their necessary policy (do not stop an existing firewall with Docker live). The following wrapper ensures replacement of only `inet webmail_pi`.

```bash
# /usr/local/sbin/load-webmail-pi-firewall
#!/bin/sh
set -eu
/usr/sbin/nft add table inet webmail_pi
/usr/sbin/nft -c -f /etc/nftables.d/webmail-pi.nft
/usr/sbin/nft -f /etc/nftables.d/webmail-pi.nft
```

```ini
# /etc/systemd/system/webmail-pi-firewall.service
[Unit]
Description=Webmail Pi dedicated nftables firewall
DefaultDependencies=no
After=local-fs.target
Before=network-pre.target docker.service shutdown.target
Wants=network-pre.target
Conflicts=shutdown.target

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/load-webmail-pi-firewall
ExecReload=/usr/local/sbin/load-webmail-pi-firewall
RemainAfterExit=yes
# No ExecStop that flushes the firewall.

[Install]
WantedBy=multi-user.target
```

```ini
# /etc/systemd/system/docker.service.d/10-webmail-firewall.conf
[Unit]
Requires=webmail-pi-firewall.service wg-quick@wg0.service
After=webmail-pi-firewall.service wg-quick@wg0.service
```

```bash
sudo chmod 0750 /usr/local/sbin/load-webmail-pi-firewall
sudo systemctl daemon-reload
sudo systemctl enable --now webmail-pi-firewall.service
sudo nft list table inet webmail_pi
# Start/restart Docker from local console after confirming service ordering.
```

If an init system, nft version or Docker packaging differs, adapt and verify the actual hooks. This example creates a table before atomic replacement; on initial boot the service must succeed before Docker starts. Existing workloads are not supported by this dedicated policy. Close pre-existing exposed connections when introducing the firewall because established flow state may otherwise persist.

### 5.4 Secondary Docker-specific DOCKER-USER guard

With Docker's **iptables** backend, Docker jumps to `DOCKER-USER` before its application accept rules. It sees post-DNAT addresses, so verify the original destination using conntrack. Add the following additional ingress restriction. It intentionally returns legitimate traffic to Docker's own rules; it does not blindly accept all forwarded traffic. The native nftables guard remains active even while this chain is installed/refreshed.

**`/usr/local/sbin/install-webmail-docker-guard`:**

```bash
#!/bin/bash
set -euo pipefail
IPT=/usr/sbin/iptables

# Fail if expected Docker iptables integration is absent.
"$IPT" -w -S DOCKER-USER >/dev/null
if ! "$IPT" -w -S WEBMAIL-IN >/dev/null 2>&1; then
  "$IPT" -w -N WEBMAIL-IN
fi

# Primary nftables guard is already active; start before the app container.
"$IPT" -w -F WEBMAIL-IN

"$IPT" -w -A WEBMAIL-IN -m conntrack --ctstate INVALID -j DROP
"$IPT" -w -A WEBMAIL-IN -m conntrack --ctstate ESTABLISHED,RELATED -j RETURN

"$IPT" -w -A WEBMAIL-IN -i wg0 -o br-webmail \
  -s 10.77.0.1/32 -d 172.30.77.10/32 \
  -p tcp --dport 8080 \
  -m conntrack --ctstate NEW --ctorigdst 10.77.0.2 \
  --ctorigdstport 5000 -j RETURN

# Reject all other new inbound traffic destined to this dedicated bridge.
"$IPT" -w -A WEBMAIL-IN -o br-webmail -j DROP
"$IPT" -w -A WEBMAIL-IN -j RETURN

# Ensure conditional insertion before Docker's terminal RETURN.
# Dedicated host: reconcile if someone manually changes chain order.
if ! "$IPT" -w -C DOCKER-USER -j WEBMAIL-IN >/dev/null 2>&1; then
  "$IPT" -w -I DOCKER-USER 1 -j WEBMAIL-IN
fi
"$IPT" -w -S DOCKER-USER
```

```ini
# /etc/systemd/system/docker.service.d/20-webmail-docker-guard.conf
[Service]
ExecStartPost=/usr/local/sbin/install-webmail-docker-guard
```

```bash
sudo chmod 0750 /usr/local/sbin/install-webmail-docker-guard
sudo systemctl daemon-reload
# During controlled deployment; native nft guard is already active.
sudo systemctl restart docker
sudo iptables -S DOCKER-USER
sudo iptables -S WEBMAIL-IN
sudo nft list table inet webmail_pi
```

Verify there is a single jump and no earlier broad `ACCEPT` in DOCKER-USER. The primary nftables guard provides defence against accidental chain flush, Docker restart, early container start and IPv6 bypass. If the engine is explicitly migrated to Docker's native nftables backend, DOCKER-USER is not the integration point: retain an independently owned base chain with a suitable forward hook priority, remove the obsolete iptables unit override and retest all flows. Do not copy rules meant for one firewall backend into the other without reviewing hook semantics.

### 5.5 Docker Compose — unprivileged ARM64 container

**`/opt/webmail/docker-compose.yml`:**

```yaml
name: webmail

services:
  webmail:
    # Set WEBMAIL_IMAGE to a verified ARM64-capable immutable image digest.
    image: "${WEBMAIL_IMAGE:?Set the approved image including @sha256 digest}"
    platform: linux/arm64
    user: "1654:1654"
    init: true
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped

    # ONLY bind the Pi WireGuard address. Never 5000:8080 or 0.0.0.0.
    ports:
      - "10.77.0.2:5000:8080/tcp"

    environment:
      ASPNETCORE_ENVIRONMENT: Production
      ASPNETCORE_URLS: "http://0.0.0.0:8080"
      ASPNETCORE_HTTP_PORTS: "8080"
      AllowedHosts: "webmail.example.com"
      Webmail__PublicHost: "webmail.example.com"
      Oidc__Authority: "${OIDC_AUTHORITY:?Set exact approved HTTPS issuer/authority}"
      Oidc__ClientId: "${OIDC_CLIENT_ID:?Set approved confidential web client ID}"
      Mail__ImapHost: "mail.internal.example.com"
      Mail__ImapPort: "993"
      Mail__SmtpHost: "mail.internal.example.com"
      Mail__SmtpPort: "587"
      # Application reads secret file contents; no secret values in environment.
      Oidc__ClientSecretFile: "/run/secrets/oidc-client-secret"
      Mail__CredentialFile: "/run/secrets/mail-credential"
      Security__DataProtectionPfx: "/run/secrets/dataprotection-pfx"
      Security__DataProtectionPfxPasswordFile: "/run/secrets/dataprotection-pfx-password"

    dns:
      - 192.168.50.53
    networks:
      webmail:
        ipv4_address: 172.30.77.10

    tmpfs:
      - /tmp:rw,nosuid,nodev,noexec,size=128m,mode=1777

    volumes:
      - type: bind
        source: /var/lib/webmail/dpkeys
        target: /var/lib/webmail/dpkeys
        read_only: false
      # Add only explicitly necessary writable state/staging volumes;
      # each must be permission-restricted, size-limited, and encrypted as appropriate.

    secrets:
      - source: oidc-client-secret
        target: oidc-client-secret
      - source: mail-credential
        target: mail-credential
      - source: dataprotection-pfx
        target: dataprotection-pfx
      - source: dataprotection-pfx-password
        target: dataprotection-pfx-password

    # Proposed Pi resource limits; tune under representative mail/MIME load.
    mem_limit: 1g
    pids_limit: 256
    cpus: 1.5
    logging:
      driver: local
      options:
        max-size: "10m"
        max-file: "3"

networks:
  webmail:
    driver: bridge
    enable_ipv6: false
    driver_opts:
      com.docker.network.bridge.name: br-webmail
    ipam:
      config:
        - subnet: 172.30.77.0/24
          gateway: 172.30.77.1

secrets:
  oidc-client-secret:
    file: /etc/webmail/secrets/oidc-client-secret
  mail-credential:
    file: /etc/webmail/secrets/mail-credential
  dataprotection-pfx:
    file: /etc/webmail/secrets/dataprotection-pfx
  dataprotection-pfx-password:
    file: /etc/webmail/secrets/dataprotection-pfx-password
```

Configuration contract:

- Build for ARM64 with current supported .NET LTS ASP.NET runtime, Vue production build, and a named non-root user whose UID/GID actually matches 1654. The image must contain only runtime/application necessities, not compiler, shell/debug tools unnecessarily, or private registry credentials. Pin base and release image digests; update deliberately. `WEBMAIL_IMAGE` must be validated to actually contain `@sha256:<digest>`, not merely be nonempty.
- `ASPNETCORE_URLS=http://0.0.0.0:8080` listens on the isolated container IPv4 interfaces, **not** the Pi's public interfaces. Container publishes only `10.77.0.2:5000`. No `network_mode: host`, privileged container, additional device mounts, host PID/IPC, extra capabilities or Docker socket. Keep default seccomp and AppArmor/SELinux enforcement where supported.
- `userland-proxy: false` and ordinary bridge DNAT should preserve the VPS source IP. Before production, verify the actual socket peer in Kestrel is `10.77.0.1` (possibly IPv4-mapped IPv6). If it is the Docker gateway or another proxy, do not add a broad trusted subnet: correct the path or explicitly authorise an isolated gateway with equivalent network enforcement and new evidence.
- Compose local file secrets are read-only bind-mounted files; `uid`, `gid` and `mode` remapping may not be implemented for file sources. Set and verify permissions on real source files for the container UID using approved provisioning. Ordinary Compose is not an encrypted Docker Swarm secret store. Encrypt the host storage, restrict backups/access, and use a dedicated vault for stronger requirements.
- Persistent Data Protection key ring is needed across container replacement; encrypt persisted keys with a separate certificate (section 7). Actual session store and durable data need their own restricted storage. If using a local filesystem database, add a reviewed encrypted writable mount. Do not place durable state exclusively in tmpfs.
- Health/readiness monitoring should use a minimal internal health check/authorised path from the VPS with no mail content or secret details; do not add an unauthenticated public detailed health endpoint. Avoid assuming `curl` is installed in a minimal runtime image. Use a tested probe executable or endpoint from a restricted monitoring host.
- User-configured static DNS is an authorised resolver dependency. Verify Docker's embedded DNS behavior and enforce host DNS forwarding/egress; do not assume container forward rules constrain every dockerd-originated resolver request.
- The example mail secret is a provisioned service credential reference, not a recommendation for a read-all password. Prefer scoped backend identities or narrowly controlled delegation. The exact credential structure depends on Dovecot/Postfix account and ACL models.

Prepare directories and secrets securely:

```bash
sudo install -d -m 0700 -o root -g root /etc/webmail/secrets
sudo install -d -m 0700 -o 1654 -g 1654 /var/lib/webmail/dpkeys
# Populate each secret using the approved secret-management process, not echo
# or command-line arguments containing secrets.
sudo chown 1654:1654 /etc/webmail/secrets/oidc-client-secret \
  /etc/webmail/secrets/mail-credential \
  /etc/webmail/secrets/dataprotection-pfx \
  /etc/webmail/secrets/dataprotection-pfx-password
sudo chmod 0400 /etc/webmail/secrets/oidc-client-secret \
  /etc/webmail/secrets/mail-credential \
  /etc/webmail/secrets/dataprotection-pfx \
  /etc/webmail/secrets/dataprotection-pfx-password
```

Ensure the host's user namespace mapping (if userns-remap/rootless is introduced) correctly maps the container UID. File ownership examples assume rootful Docker without UID remapping. Root must still be an authorised operator. Do not broaden files to world-readable to fix UID problems.

Deployment from approved build artefacts, after firewall and WG:

```bash
cd /opt/webmail
sudo systemctl is-active webmail-pi-firewall.service wg-quick@wg0.service docker.service
sudo wg show wg0
ip -4 addr show dev wg0
# Non-secret variables in a root-controlled .env, no token/password values.
sudo docker compose config --quiet
sudo docker compose pull
sudo docker compose up -d --remove-orphans
sudo docker compose ps
sudo docker port "$(sudo docker compose ps -q webmail)"
sudo docker inspect "$(sudo docker compose ps -q webmail)" \
  --format '{{.HostConfig.ReadonlyRootfs}} {{.HostConfig.CapDrop}} {{.HostConfig.SecurityOpt}} {{.Config.User}}'
sudo nft list table inet webmail_pi
sudo iptables -S DOCKER-USER
```

Confirm the Pi's firewall remains installed during host boot and Docker restart. The Docker service depends on active WG and firewall; a WG startup failure must prevent exposure, not cause binding to `0.0.0.0`. Binding to the WG address may fail when the interface is unavailable; this is intentional. On an engine with an existing restart policy, check startup before allowing service traffic and ensure all services respect the security dependencies.

## 6. Authentication and session security

### 6.1 BFF flow

The backend is the OAuth 2.0 confidential client using OpenID Connect for user authentication. The SPA never acts as an OAuth public client, handles an access token or exchanges an authorisation code.

```text
 Browser / Vue SPA           .NET BFF                       OIDC Provider
        |                         |                               |
        | GET / (public shell)    |                               |
        |------------------------>|                               |
        | GET /api/auth/csrf      |                               |
        |------------------------>|                               |
        | antiforgery cookie +    |                               |
        | request token (memory)  |                               |
        |<------------------------|                               |
        | top-level POST login    |                               |
        | CSRF validation         |                               |
        |------------------------>|                               |
        | 302 OIDC authorize: PKCE challenge, state, nonce        |
        |<------------------------|                               |
        |-------------------------------------------------------->|
        |                       IdP authenticates user + MFA      |
        |<--------------------------------------------------------|
        | callback /signin-oidc (code + state, transient cookies) |
        |------------------------>|                               |
        |                         | HTTPS back-channel code      |
        |                         | exchange + PKCE + client auth |
        |                         |------------------------------>|
        |                         |<------------------------------|
        |                         | validate issuer, audience,    |
        |                         | signature, expiry, nonce,     |
        |                         | state + correlation           |
        |                         | lookup local (iss, sub) user  |
        |                         | active/allowlisted + MFA rule |
        |                         | create server-side session    |
        | Set-Cookie: opaque HttpOnly; Secure; Strict              |
        | 302 to local SPA shell |                               |
        |<------------------------|                               |
        | same-origin /api/auth/me, then new CSRF token            |
        |------------------------>|                               |
        | subsequent authorised GET/POST/PUT/PATCH/DELETE          |
        |------------------------>|  mailbox + sender ACL checks   |
```

1. Serve a public Vue shell without private mail content. Anonymous clients can acquire an antiforgery request token for login initiation.
2. Login initiation is a top-level form POST protected by antiforgery (not cross-origin AJAX to the IdP and not a GET that changes state). The BFF starts an OIDC challenge with a fixed local return URI. No user-supplied arbitrary redirects.
3. IdP registration is a confidential web application. Use exact callback `https://webmail.example.com/signin-oidc` (no wildcard callback), authorization code + PKCE S256, signed ID tokens, state/nonce/correlation, TLS-validated discovery/JWKS, secret or approved private-key client authentication. Disable implicit/hybrid flows and public SPA client registration for this application.
4. BFF completes the server-side code exchange and full token validation. Pin/validate issuer and client audience. For Microsoft use a specified allowed tenant or a deliberately validated tenant policy, not unconstrained `common` as if it were a single issuer. Google identity mapping uses its stable subject; never use raw email/domain string as the sole identifier. For self-hosted IdP pre-approve the exact issuer, signing keys and TLS.
5. Enforce local allowlist keyed by **(validated issuer, stable subject)** bound to a local immutable user ID. No auto-provisioning from a verified email, display name, email suffix or provider group alone. Admin enrolment securely binds the external identifier. Check active status and applicable MFA/assurance before creating a session. Require MFA by IdP policy; the exact provider claims/assurance evidence must be validated per provider and tenant. Do not assume all providers return reliable `amr` values.
6. Resolve local permissions from application data, not provider role claims automatically. Record a session with local ID, issue/expiry, revocation state and account security version. Use a durable/server-side `ITicketStore` (or equivalent) to keep the browser cookie opaque, encrypted/signed and revocable. Persist no external OAuth tokens if login is the sole need (`SaveTokens=false`); if a future API requires tokens, store only encrypted scoped tokens server-side and make refresh/revocation explicit.
7. The OIDC response sets the application cookie; return to an unprotected local SPA shell. Because browsers can withhold Strict cookies during cross-site redirect chains, the shell loads and then performs a same-origin session check/fetch. Do not redirect immediately from a protected landing route to a new OIDC challenge in a loop. Test actual browser behavior.
8. All protected endpoints require an active cookie session and per-operation mailbox/identity grants. CSRF, content and recipient checks are independent of login. The IdP authenticates the user; it does not grant Dovecot mailbox/Send As rights.

### 6.2 Cookie policy

| Cookie | HttpOnly | Secure | SameSite | Lifetime / scope |
|---|---|---|---|---|
| `__Host-webmail` application session | Yes | Always | Strict | Host-only (no Domain), Path=/, nonpersistent browser session; backend idle/absolute expiry |
| Antiforgery cookie `__Host-webmail-csrf` | Yes | Always | Strict | Host-only, Path=/; managed by ASP.NET Core |
| OIDC nonce/correlation | Yes | Always | None | Short-lived (5-minute auth window example), host-only, OIDC middleware scope |
| OAuth access/refresh/ID token | Not a browser cookie | N/A | N/A | Not stored client-side; discard or protect server-side if necessary |

`SameSite=Strict` on the main cookie is required. Do not globally force Strict onto OIDC nonce/correlation cookies: cross-site identity-provider callbacks must carry those temporary cookies, which use `None; Secure; HttpOnly`. This is a deliberately narrow exception, not a weaker session cookie.

Enforce server-side idle expiry (proposed 30 minutes) and absolute expiry (proposed 12 hours), rotate/renew session handles safely and ensure activity does not extend the absolute maximum. Implement active invalidation, user deprovisioning and independent per-session revoke. Re-evaluate security version, grants and relevant policies during use. On expiry/revocation return API 401 (not cross-site HTML login) or 403 for prohibited resource; the SPA clears protected state and offers deliberate login.

Logout is CSRF-protected POST. Destroy/revoke the server-side session and expire the cookie; clear local UI, caches and subscriptions, and optionally initiate approved IdP federated logout. Local logout must not depend on successful provider logout. Do not promise remote copies/downloaded files or already delivered mail can be recalled.

### 6.3 CSRF, CORS and API security

- Same-origin frontend/API; no permissive CORS and no wildcard credentials. Do not enable cross-origin requests solely for an IdP callback (top-level redirect is a browser navigation, not CORS).
- ASP.NET Core antiforgery cookie + request token. Return request token as a short-lived same-origin JSON response with no-store. Keep it in memory, not browser storage. For login form, submit the hidden form token; for unsafe JSON calls submit `X-CSRF-TOKEN`.
- Validate on **all state-changing application endpoints**, including login, logout, send, attachments, upload, delete, moves, grant changes and setting changes. Do not assume `UseAntiforgery()` automatically validates arbitrary JSON endpoints. Explicitly enforce validation middleware/filter for unsafe API methods.
- Reject cross-origin Origin headers for state-changing application requests and cross-site Fetch Metadata where supplied, in addition to valid token. Modern browsers send Origin on relevant POSTs; baseline example requires the exact origin for unsafe application methods; test all supported browsers and controlled local clients. OIDC callback paths are handled by OIDC middleware's state/nonce/correlation checks, not the main application antiforgery token.
- GET/HEAD operations must be read-only with respect to business state. In particular, opening a message sends a separate explicit CSRF-protected operation to change read state when authorised. No logout/send/delete via GET.
- API fallback policy requires authentication; anonymous endpoints are enumerated. Explicit per-object access policy applies to every request, including search counts, attachment download, query/export, background job handoffs and shared/catch-all identity.
- Use bounded request sizes, server-side validation, parameterised persistence operations, throttling (IP, actor, mailbox, send identity), safe error responses, deduplication of send attempts and security-event logging. The WAF is a complement, not a replacement.

## 7. ASP.NET Core and Vue.js security configuration

### 7.1 Program.cs baseline

This snippet targets .NET 10 LTS. Install the compatible `Microsoft.AspNetCore.Authentication.OpenIdConnect` package (supported patch level) and required application dependencies. It demonstrates security wiring; **it is not a complete runnable mail application**. The local account directory, durable ticket store, endpoints and MFA assurance policy are explicit mandatory application adapters (no permissive stubs).

```csharp
using System.Net;
using System.Security.Claims;
using System.Security.Cryptography.X509Certificates;
using Microsoft.AspNetCore.Antiforgery;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.OpenIdConnect;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.DataProtection;
using Microsoft.AspNetCore.HttpOverrides;
using Microsoft.IdentityModel.Protocols.OpenIdConnect;
using Microsoft.IdentityModel.Tokens;

const string CookieScheme = "WebmailSession";
const string OidcScheme = "WebmailOidc";

var builder = WebApplication.CreateBuilder(args);
var config = builder.Configuration;
var publicHost = config["Webmail:PublicHost"]
    ?? throw new InvalidOperationException("PublicHost required");
var publicOrigin = $"https://{publicHost}";

if (publicHost != "webmail.example.com")
    throw new InvalidOperationException("Change canonical host in all layers together");

static string ReadSecret(string? path)
{
    if (string.IsNullOrWhiteSpace(path))
        throw new InvalidOperationException("Secret file path missing");
    string value = File.ReadAllText(path).TrimEnd('\r', '\n');
    if (string.IsNullOrWhiteSpace(value))
        throw new InvalidOperationException("Required secret empty");
    return value;
}

var authority = config["Oidc:Authority"]
    ?? throw new InvalidOperationException("OIDC authority missing");
if (!Uri.TryCreate(authority, UriKind.Absolute, out var authorityUri)
    || authorityUri.Scheme != Uri.UriSchemeHttps
    || !string.IsNullOrEmpty(authorityUri.UserInfo))
    throw new InvalidOperationException("Approved HTTPS OIDC authority required");

// Resolve fixed authority/issuer in deployment configuration; validate exact
// provider issuer semantics including tenant. Do not accept an issuer supplied
// by a browser request or arbitrary email domain.
var idpFormOrigin = authorityUri.GetLeftPart(UriPartial.Authority);
var clientId = config["Oidc:ClientId"]
    ?? throw new InvalidOperationException("OIDC client ID missing");

var clientSecret = ReadSecret(config["Oidc:ClientSecretFile"]);

// Dedicated data-protection key encryption cert. Provision PFX + passphrase
// as secrets. Mount and persist the key ring across container replacement.
var pfxPath = config["Security:DataProtectionPfx"]
    ?? throw new InvalidOperationException("Data Protection cert required");
var pfxPassword = ReadSecret(config["Security:DataProtectionPfxPasswordFile"]);

var dpCertificate = X509CertificateLoader.LoadPkcs12FromFile(
    pfxPath, pfxPassword, X509KeyStorageFlags.EphemeralKeySet);
if (!dpCertificate.HasPrivateKey)
    throw new InvalidOperationException("Data Protection certificate requires private key");

builder.Services.AddDataProtection()
    .SetApplicationName("Webmail.Production")
    .PersistKeysToFileSystem(new DirectoryInfo("/var/lib/webmail/dpkeys"))
    .ProtectKeysWithCertificate(dpCertificate);

// APP-SPECIFIC REQUIRED REGISTRATIONS -- implement and test before deployment.
// ILocalAccountDirectory: local allowlist, account enabled/security version,
// identity bindings and provider-specific approved MFA/assurance.
// ITicketStore: durable server-side ticket storage with secure opaque handles,
// revocation, expiry, atomic renewal, absolute max and protected storage.
// Register both with appropriate DI lifetimes (ticket store singleton must be
// thread-safe and use scoped factory when accessing a scoped data context).
// builder.Services.AddScoped<ILocalAccountDirectory, LocalAccountDirectory>();
// builder.Services.AddSingleton<ITicketStore, DurableSecureTicketStore>();
// builder.Services.Add... (mailbox resource authorization, mail services, audit);

builder.Services.Configure<ForwardedHeadersOptions>(o =>
{
    o.ForwardedHeaders =
        ForwardedHeaders.XForwardedFor |
        ForwardedHeaders.XForwardedProto |
        ForwardedHeaders.XForwardedHost;
    o.ForwardLimit = 1;
    o.RequireHeaderSymmetry = true;
    // Remove framework loopback defaults ONLY to add a precise explicit peer.
    // Never leave both known-proxy and known-network lists empty.
    o.KnownProxies.Clear();
    o.KnownIPNetworks.Clear(); // .NET 10; KnownNetworks is obsolete.
    var vps = IPAddress.Parse("10.77.0.1");
    o.KnownProxies.Add(vps);
    o.KnownProxies.Add(vps.MapToIPv6()); // possible dual-mode representation
    o.AllowedHosts.Clear();
    o.AllowedHosts.Add(publicHost);
});

builder.Services.AddAntiforgery(o =>
{
    o.HeaderName = "X-CSRF-TOKEN";
    o.FormFieldName = "__RequestVerificationToken";
    o.Cookie.Name = "__Host-webmail-csrf";
    o.Cookie.HttpOnly = true;
    o.Cookie.SecurePolicy = CookieSecurePolicy.Always;
    o.Cookie.SameSite = SameSiteMode.Strict;
    o.Cookie.Path = "/";
    o.Cookie.IsEssential = true;
    // Domain unset, host-only.
});

builder.Services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme = CookieScheme;
    options.DefaultSignInScheme = CookieScheme;
    // API challenges must return 401; explicit login route challenges OIDC.
    options.DefaultChallengeScheme = CookieScheme;
    options.DefaultForbidScheme = CookieScheme;
})
.AddCookie(CookieScheme, options =>
{
    options.Cookie.Name = "__Host-webmail";
    options.Cookie.HttpOnly = true;
    options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
    options.Cookie.SameSite = SameSiteMode.Strict;
    options.Cookie.Path = "/";
    options.Cookie.IsEssential = true;
    // No Domain attribute, no persistent browser cookie.
    options.ExpireTimeSpan = TimeSpan.FromMinutes(30);
    options.SlidingExpiration = true; // absolute max also enforced server-side

    options.Events.OnRedirectToLogin = ctx =>
    {
        ctx.Response.StatusCode = StatusCodes.Status401Unauthorized;
        return Task.CompletedTask;
    };
    options.Events.OnRedirectToAccessDenied = ctx =>
    {
        ctx.Response.StatusCode = StatusCodes.Status403Forbidden;
        return Task.CompletedTask;
    };
    options.Events.OnValidatePrincipal = async ctx =>
    {
        var directory = ctx.HttpContext.RequestServices
            .GetRequiredService<ILocalAccountDirectory>();
        // Contract: check local ID/status/security version, enforce absolute
        // expiry/assurance, and deny if unavailable. Durable store checks session
        // expiry/revocation on retrieve; validate all relevant grants separately.
        if (ctx.Principal is null ||
            !await directory.IsCurrentSessionPrincipalAsync(
                ctx.Principal, ctx.HttpContext.RequestAborted))
        {
            ctx.RejectPrincipal();
            await ctx.HttpContext.SignOutAsync(CookieScheme);
        }
    };
})
.AddOpenIdConnect(OidcScheme, options =>
{
    options.SignInScheme = CookieScheme;
    options.Authority = authority;
    options.ClientId = clientId;
    options.ClientSecret = clientSecret;
    options.RequireHttpsMetadata = true;
    // No custom server certificate validation callback or insecure TLS.
    options.ResponseType = OpenIdConnectResponseType.Code;
    options.ResponseMode = OpenIdConnectResponseMode.Query;
    options.UsePkce = true;
    options.CallbackPath = "/signin-oidc";
    options.RemoteAuthenticationTimeout = TimeSpan.FromMinutes(5);
    options.SaveTokens = false;
    options.GetClaimsFromUserInfoEndpoint = false;
    options.MapInboundClaims = false;

    options.Scope.Clear();
    options.Scope.Add("openid");
    options.Scope.Add("profile");
    // Do not request offline_access or mail API scopes merely for login.

    options.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuer = true,
        ValidateAudience = true,
        ValidAudience = clientId,
        ValidateLifetime = true,
        RequireExpirationTime = true,
        RequireSignedTokens = true,
        ValidateIssuerSigningKey = true,
        ClockSkew = TimeSpan.FromMinutes(2),
        // Discovery-signing keys and protocol validator authenticate ID tokens;
        // explicitly constrain issuer to your provider's actual expected issuer
        // (e.g. a tenant-specific issuer) in provider configuration.
        NameClaimType = "name"
    };

    // Narrow exception to Strict: transient cookies on cross-site callback.
    options.CorrelationCookie.HttpOnly = true;
    options.CorrelationCookie.SecurePolicy = CookieSecurePolicy.Always;
    options.CorrelationCookie.SameSite = SameSiteMode.None;
    options.NonceCookie.HttpOnly = true;
    options.NonceCookie.SecurePolicy = CookieSecurePolicy.Always;
    options.NonceCookie.SameSite = SameSiteMode.None;

    options.Events.OnTokenValidated = async ctx =>
    {
        var issuer = ctx.SecurityToken.Issuer;
        var sub = ctx.Principal?.FindFirst("sub")?.Value;
        if (string.IsNullOrWhiteSpace(sub) || string.IsNullOrWhiteSpace(issuer))
        {
            ctx.Fail("Unapproved identity");
            return;
        }

        var directory = ctx.HttpContext.RequestServices
            .GetRequiredService<ILocalAccountDirectory>();

        // Lookup uses pre-provisioned (issuer, subject), NEVER email alone.
        // Contract: must verify issuer is explicitly approved, assurance
        // requirements, account enabled, current local permissions/security
        // version. It may reject a valid external IdP user.
        var local = await directory.ResolveAllowedIdentityAsync(
            issuer, sub, ctx.Principal!, ctx.HttpContext.RequestAborted);
        if (local is null)
        {
            ctx.Fail("Unapproved identity");
            return;
        }

        // Keep original validated OIDC principal until protocol validation
        // completes (e.g. nonce). Carry local binding in protected properties.
        ctx.Properties!.Items["local_user_id"] = local.Id;
        ctx.Properties.Items["security_version"] = local.SecurityVersion;
    };

    options.Events.OnTicketReceived = ctx =>
    {
        // Set only local claims after validated remote authentication.
        ctx.Properties!.Items.TryGetValue("local_user_id", out var localId);
        ctx.Properties.Items.TryGetValue("security_version", out var securityVersion);
        if (string.IsNullOrWhiteSpace(localId)
            || string.IsNullOrWhiteSpace(securityVersion))
        {
            ctx.Fail("Unapproved identity");
            return Task.CompletedTask;
        }
        var claims = new[]
        {
            new Claim(ClaimTypes.NameIdentifier, localId),
            new Claim("security_version", securityVersion),
            new Claim("session_started_utc",
                DateTimeOffset.UtcNow.ToUnixTimeSeconds().ToString())
        };
        ctx.Principal = new ClaimsPrincipal(
            new ClaimsIdentity(claims, CookieScheme));
        ctx.Properties.IsPersistent = false;
        ctx.Properties.AllowRefresh = true;
        ctx.Properties.Items.Remove("local_user_id");
        ctx.Properties.Items.Remove("security_version");
        return Task.CompletedTask;
    };

    options.Events.OnRemoteFailure = ctx =>
    {
        // Log sanitised reason + request correlation separately; never return
        // exception details, code, state, token, email address or issuer secrets.
        ctx.HandleResponse();
        ctx.Response.Redirect("/auth/error");
        return Task.CompletedTask;
    };
});

// Require a durable ticket store rather than falling back to a client-side
// ticket. The app-specific ITicketStore registration must be present.
builder.Services.AddOptions<CookieAuthenticationOptions>(CookieScheme)
    .Configure<ITicketStore>((options, store) => options.SessionStore = store);

builder.Services.AddAuthorization(o =>
{
    o.FallbackPolicy = new AuthorizationPolicyBuilder(CookieScheme)
        .RequireAuthenticatedUser()
        .Build();
});

var app = builder.Build();

// First middleware: before routing, redirects, cookies, authentication, URLs,
// rate limits, logging that uses visitor IP and scheme, or HSTS.
app.UseForwardedHeaders();

// Untrusted direct HTTP or malformed forwarding cannot be used. Nginx sends
// a fixed public Host and proto; trusted headers are accepted for exactly
// one known socket peer. No broad network or environment-based trust.
app.Use(async (ctx, next) =>
{
    if (!ctx.Request.IsHttps ||
        !string.Equals(ctx.Request.Host.Value, publicHost,
            StringComparison.OrdinalIgnoreCase))
    {
        ctx.Response.StatusCode = StatusCodes.Status400BadRequest;
        return;
    }
    await next();
});

app.UseExceptionHandler(errorApp => errorApp.Run(async ctx =>
{
    ctx.Response.StatusCode = StatusCodes.Status500InternalServerError;
    ctx.Response.Headers.CacheControl = "no-store";
    await ctx.Response.WriteAsJsonAsync(new { error = "Request failed" });
}));

// Canonical host filtering must also be configured in appsettings AllowedHosts.
// No HTTPS redirect to internal port: outer TLS is terminated at Nginx.

// Response security, before any endpoint including static SPA.
app.Use(async (ctx, next) =>
{
    ctx.Response.Headers.CacheControl = "no-store";
    ctx.Response.Headers["X-Content-Type-Options"] = "nosniff";
    ctx.Response.Headers["Referrer-Policy"] = "no-referrer";
    ctx.Response.Headers["Permissions-Policy"] =
        "camera=(), microphone=(), geolocation=()";

    // Main SPA/API policy. Child email frame must be served with a narrower
    // independent policy; an exact authorised endpoint replaces this value.
    ctx.Response.Headers["Content-Security-Policy"] =
        "default-src 'none'; " +
        "script-src 'self'; style-src 'self'; " +
        "img-src 'self' blob:; font-src 'self'; connect-src 'self'; " +
        "frame-src 'self'; worker-src 'none'; object-src 'none'; " +
         $"base-uri 'none'; form-action 'self' {idpFormOrigin}; frame-ancestors 'none'";
    ctx.Response.Headers["X-Frame-Options"] = "DENY";

    await next();
});

// Only public compiled SPA assets reside in wwwroot. No email files,
// upload staging, private downloads, config, source maps containing secrets.
app.UseStaticFiles();

app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();
app.UseAntiforgery();

// Explicit CSRF on every unsafe API request, including JSON endpoints,
// anonymous login initiation, and authorised file uploads.
// OIDC callback (exact dedicated middleware path) has its own protocol checks.
app.Use(async (ctx, next) =>
{
    bool safe = HttpMethods.IsGet(ctx.Request.Method)
             || HttpMethods.IsHead(ctx.Request.Method)
             || HttpMethods.IsOptions(ctx.Request.Method);

    if (!safe && ctx.Request.Path.StartsWithSegments("/api"))
    {
        // Only the canonical same origin may initiate state-changing actions.
        if (!string.Equals(ctx.Request.Headers.Origin.ToString(), publicOrigin,
                StringComparison.Ordinal) ||
            string.Equals(ctx.Request.Headers["Sec-Fetch-Site"].ToString(),
                "cross-site", StringComparison.OrdinalIgnoreCase))
        {
            ctx.Response.StatusCode = StatusCodes.Status403Forbidden;
            return;
        }

        try
        {
            var tokens = ctx.RequestServices.GetRequiredService<IAntiforgery>();
            await tokens.ValidateRequestAsync(ctx);
        }
        catch (AntiforgeryValidationException)
        {
            ctx.Response.StatusCode = StatusCodes.Status400BadRequest;
            return;
        }
    }

    // All state-changing application routes must be under /api, or get
    // equivalent explicit CSRF and Origin checks. No state-changing fallback.
    await next();
});

app.MapGet("/api/auth/csrf", (HttpContext ctx, IAntiforgery antiforgery) =>
{
    var token = antiforgery.GetAndStoreTokens(ctx);
    return Results.Json(new { requestToken = token.RequestToken });
}).AllowAnonymous();

app.MapPost("/api/auth/login", (HttpContext ctx) =>
{
    // Deliberate top-level POST form; no arbitrary redirect URL from client.
    var props = new AuthenticationProperties { RedirectUri = "/" };
    return Results.Challenge(props, [OidcScheme]);
}).AllowAnonymous();

app.MapGet("/api/auth/me", (ClaimsPrincipal user) =>
    Results.Json(new { authenticated = true,
        userId = user.FindFirstValue(ClaimTypes.NameIdentifier) }))
    .RequireAuthorization();

app.MapPost("/api/auth/logout", async (HttpContext ctx) =>
{
    // ITicketStore.RemoveAsync must revoke the server-side session.
    await ctx.SignOutAsync(CookieScheme);
    return Results.NoContent();
}).RequireAuthorization();

// Register actual protected /api mailbox, message, attachment, sender,
// admin and send endpoints here. Every one must enforce resource ACL.
// Put sanitised email frame route under /api with its restricted response CSP.
// No browser-to-IMAP/SMTP or token relay.

// Unrecognised API paths do not return SPA HTML.
app.MapFallback("/api/{**path}", () => Results.NotFound())
    .RequireAuthorization();

// Public shell only. SPA renders auth/error safely and checks auth via API.
// Scope fallback to appropriate navigation in the complete implementation;
// do not treat arbitrary signin callback aliases as application endpoints.
app.MapFallbackToFile("index.html").AllowAnonymous();

// Fail startup if the required local directory adapter is missing.
// Cookie options validation resolves required ticket store; do not ship
// an imaginary mock provider, in-memory token fallback or permissive allowlist.
using (var scope = app.Services.CreateScope())
{
    _ = scope.ServiceProvider.GetRequiredService<ILocalAccountDirectory>();
    _ = scope.ServiceProvider.GetRequiredService<ITicketStore>();
}

app.Run();
```

**Mandatory application contracts not implemented in the snippet:** `ILocalAccountDirectory` and its returned local-account object (stable Id/SecurityVersion), durable `ITicketStore`, provider-specific MFA/issuer/tenant checks, resource authorisation handlers, account/session administration, mail transport, persistence, audit, rate limiting, validated attachment/HTML endpoints and frontend. Implement these in the application architecture; the deployment must fail at startup or deny authentication if they are missing or unavailable. This is intentional—an allow-all demo adapter would be insecure.

Configuration notes:

- `KnownIPNetworks` is the .NET 10 API replacing obsolete `KnownNetworks`. Trust an exact observed proxy peer instead of the entire 10.77.0.0/24 and 172.30.77.0/24. Never set `ASPNETCORE_FORWARDEDHEADERS_ENABLED=true` as a shortcut that trusts unbounded proxies.
- Keep `AllowedHosts=webmail.example.com` in production, not `*`. Validate OIDC redirect URLs generated in live deployment use the canonical HTTPS host; no `http://172.30.77.10:8080/signin-oidc`.
- Validate callback issuer behavior against the selected provider's documented metadata and exact local allowlist. The snippet uses a generic OIDC flow; Microsoft/Google provider-specific registration, claim mapping, assurance and discovery are deployment prerequisites.
- Main CSP permits posting the login form to the BFF and allows only the configured IdP authority origin as the external form-action destination for browser redirect compatibility. Some providers use a separate authorisation endpoint origin: verify the approved exact origin and configure it explicitly rather than allowing a wildcard. Test actual OIDC navigation. Keep email frame form-action none.
- `UseAntiforgery` is not sufficient by itself for JSON. The explicit middleware covers unsafe `/api` methods. Never add unchecked state-changing routes outside that path. Ensure OIDC's callback paths remain handled exclusively by the OIDC handler. For form upload validate auth/CSRF before expensive parsing or use the token header and size limits.
- Generic app exception handling must not accidentally return stack traces via reverse proxy. Configure framework, hosting and OIDC diagnostics to suppress sensitive query strings, token contents and PII. Avoid request/response logging middleware in production.
- Data Protection key ring persistence explicitly disables automatic at-rest key protection by default; `ProtectKeysWithCertificate` supplies it. Secure the certificate/private key separately from persisted ring. Preserve old decryption certificates during rotation, protect backups, and assess effects before key revocation. An attacker who controls the Pi/runtime can still use its available material; encrypted storage does not defend against active full host compromise.
- Verify independently that the raw TCP peer is the VPS's WireGuard address. Only forwarded client IP—not sender email, authenticated user identity or mailbox membership—is derived from proxy headers. Never rely on forwarded address alone for application access.
- Prefer public hashed static assets only, no data-bearing service worker/offline cache. Main header policies are generated by app; Nginx duplicates only compatible protective headers (avoid multiple conflicting CSPs). Apply HSTS at edge/origin, not HTTP-only Kestrel redirects.

### 7.2 Vue.js client contract

Production build using supported Vue 3 and its maintained build toolchain. Serve assets from same host, use TypeScript/normal template escaping where practical, and avoid runtime template compilation, eval, unsafe inline scripts and CSS injection. Use external compiled styles; component libraries requiring runtime inline styles must be assessed against the CSP. Do not install third-party chat/analytics/tracking scripts or use third-party CDN JavaScript by default.

Example client API wrapper:

```typescript
let csrf: string | undefined;

export async function loadCsrf(): Promise<string> {
  const response = await fetch("/api/auth/csrf", {
    credentials: "same-origin",
    cache: "no-store",
    redirect: "error"
  });
  if (!response.ok) throw new Error("Cannot establish session protection");
  const result = await response.json();
  csrf = result.requestToken;
  if (!csrf) throw new Error("Invalid CSRF response");
  return csrf;
}

export async function protectedPost(path: string, payload: unknown) {
  if (!path.startsWith("/api/") || path.startsWith("//")) {
    throw new Error("Only same-origin API paths are permitted");
  }
  if (!csrf) await loadCsrf();

  const result = await fetch(path, {
    method: "POST",
    credentials: "same-origin",
    cache: "no-store",
    redirect: "error",
    headers: {
      "Content-Type": "application/json",
      "X-CSRF-TOKEN": csrf!
    },
    body: JSON.stringify(payload)
  });
  if (result.status === 401 || result.status === 403) {
    // Clear restricted state as appropriate and show a safe sign-in/denial UI.
    // Never silently replay a send or destructive request after reauthentication.
    csrf = undefined;
  }
  return result;
}

// Login: submit a same-origin top-level form, not AJAX cross-origin redirect.
// Use DOM property setters, no untrusted innerHTML.
export async function startLogin() {
  const token = await loadCsrf();
  const form = document.createElement("form");
  form.method = "POST";
  form.action = "/api/auth/login";
  const input = document.createElement("input");
  input.type = "hidden";
  input.name = "__RequestVerificationToken";
  input.value = token;
  form.append(input);
  document.body.append(form);
  form.submit();
}
```

The wrapper is an example, not a full state handler. Refresh antiforgery token after successful login (anonymous token is not valid for the newly authenticated principal). Do not automatically retry unsafe actions. Enforce safe API route construction in actual client; validated server controls, not frontend path checks, are authoritative. Use clear login/revocation/error states, no bearer Authorization header. Cross-tab logout/session revocation must remove mail state and prevent subsequent protected retrieval.

## 8. Webmail content security and mail transport

### 8.1 Secure HTML rendering

The main application CSP is not a substitute for HTML sanitisation. Email is deliberately user-readable hostile HTML. It may contain executable elements, links, nested CSS, SVG, base tags, forms, trackers or browser parser edge cases.

**Baseline rendering architecture:** use a maintained, rigorously configured sanitiser at the server, and render safe plain text by default or a dedicated authenticated HTML view in a sandboxed iframe. Do not directly use Vue `v-html`/DOM innerHTML on a message body, raw subject, attachment name or contact field.

- Parse MIME using maintained libraries with bounded input size, nesting, decompression, parsing time and memory. Preserve raw source only in access-controlled storage; display headers as text.
- Allowlist safe HTML tag/attribute/URL types. Remove scripts, event handlers, forms, SVG/MathML or active namespace content unless separately proven safe, iframe/object/embed, meta refresh, base, external styles/fonts, unsafe CSS and URL schemes. Do not allow message CSS to escape its visual boundary. Strip outgoing references to external remote resources by default.
- Never fetch remote images or links based on message content on the server. A future opt-in image proxy must use explicit policy, egress isolation, allowlisted destinations/protocols, DNS/rebinding/redirect checks, no credentials or internal destinations, content validation and resource limits. Tracking disclosure and privacy review required.
- Authenticated attachment and content endpoints check current object-level ACLs, download/preview policy and security verdict every time.
- Treat email links as untrusted destination data. Strip or neutralise navigation in the email frame; provide an explicitly user-initiated, validated external-link action in the parent (without mail content/referrer disclosure). Do not inject a permissive script bridge.

**Parent SPA:** section 7 CSP prevents arbitrary script loading/inline execution, restricts connections to same origin, prevents clickjacking and allows only a same-origin frame URL.

**Child view, exact route (e.g. `GET /api/messages/{id}/safe-html`):** authorised response containing only sanitised markup; no application secrets, active JavaScript or forms. Override the main response's CSP and framing header for this specific endpoint:

```http
Content-Security-Policy: default-src 'none'; script-src 'none'; style-src 'unsafe-inline'; img-src data:; font-src 'none'; connect-src 'none'; frame-src 'none'; object-src 'none'; form-action 'none'; base-uri 'none'; frame-ancestors 'self'; sandbox
X-Frame-Options: SAMEORIGIN
X-Content-Type-Options: nosniff
Referrer-Policy: no-referrer
Cache-Control: no-store
Content-Type: text/html; charset=utf-8
```

The isolated child permits inline style only for sanitised formatting and `data:` images only for size-bounded approved raster content (e.g. decoded and inspected embedded PNG/JPEG, no SVG or arbitrary data URLs). If not necessary remove both allowances. Sanitise CSS independently, do not merely delete scripts. The parent embeds it without granting any sandbox permissions:

```html
<iframe
  title="Email message content"
  sandbox=""
  referrerpolicy="no-referrer"
  src="/api/messages/REPLACE_WITH_AUTHORIZED_MESSAGE_ID/safe-html"
></iframe>
```

Do **not** add allow-scripts, allow-same-origin, allow-forms, allow-top-navigation or allow-popups. Avoid a global Nginx CSP or X-Frame-Options DENY that conflicts with this narrowly scoped policy. Sandbox alone does not stop all network resource loads or deceptive content; combine it with sanitisation, CSP and blocked external resources. Test the browser's same-site cookie behavior on child loads; a failure must result in an authorised error/plain-text fallback, never an unauthenticated preview.

Safe plain-text alternative and message source download require the same ACL. Render plain text as text nodes (no raw HTML). For original EML or arbitrary file use a safe attachment disposition, type enforcement, filename sanitisation and repeated auth checks. Block/scan high-risk and uninspectable attachments, avoid automatic execution, and prevent decompression bombs. If malware inspection fails, fail closed. Enforce consistent size limits at Cloudflare, Nginx, ASP.NET Core/form limits, scanner, storage and Postfix; the 25 MiB proxy limit is an example, not a promise about SMTP MIME-encoded size.

### 8.2 Postfix/Dovecot transport and mailbox security

- Pi speaks IMAPS TCP 993 with server certificate validation. For SMTP submission TCP 587 require STARTTLS, mail server identity verification, authenticated submission and secure credential handling. Some environments use implicit TLS submission TCP 465; implement only after explicitly updating port policy. Never downgrade to unauthenticated cleartext.
- Use the configured mail-service hostname matching its certificate; a private CA is acceptable if explicitly provisioned and rotated, not by disabling certificate validation. The mail server should restrict these ports to the relevant Pi source or independent approved mail clients.
- Prefer individual/scoped service credentials or carefully designed Dovecot delegation. A master credential, if unavoidable, is high-risk and must be restricted, rotated, inaccessible to browser/VPS and never used as proof of a user's rights. Never share catch-all credentials with users.
- Postfix independently enforces submission sender policy; no open relay, unauthorised envelope sender or Send As. Signed outgoing domain mail (SPF/DKIM/DMARC policy aligned as applicable), filtering and transport logs managed by mail operator. Mail submission acceptance is not delivery.
- Preserve trusted original local envelope recipients before catch-all or alias rewriting. Do not trust sender-provided To/X-Original-To/Delivered-To fields as proof, and do not derive unrestricted send rights from them. The mail integration design must establish authenticated delivery provenance, route validation, exclusions (reserved/existing private addresses), and association to actual stored delivery. If provenance is missing/ambiguous, no automatic derived identity.
- Each action requires application mailbox ACL and explicit identity policy, enforced server-side even if backend account has broader access. Separate mailbox storage, user principal, original recipient, visible From, Reply-To and outgoing envelope.
- Scope shared catch-all access to separately authenticated users. Default shared Sent, private drafts and individually attributable audit events per functional spec. Never expose private mailbox data through searches, counts, attachments, notifications, cached results or delegated access.
- Prevent duplicate and uncertain SMTP submissions. Use durable idempotent send attempt records, recheck access before handoff, distinguish definitive submission outcome from delivery, and reconcile Sent filing without resubmission.
- No application processing may execute or interpret inbound mail as privileged instructions or make arbitrary network requests based on email content. AI processing, external scanners or integrations require independent data-disclosure and threat review.
- Dovecot replacement is **not** included. It would require a separate architecture for durable local delivery, storage, access, protocol compatibility, migration, backup, original-recipient provenance and threat testing. Preserve the user-facing functional contract.

### 8.3 Egress and lateral movement

The Pi forward firewall intentionally permits only the app host's fixed mail/DNS destinations and public IPv4 TCP 443 to support changing public IdP addresses. This L3/L4 restriction alone **cannot** guarantee only approved IdP domains are reached (attacker controlling the backend could exfiltrate via another public HTTPS host). For stronger Zero Trust, deploy an authenticated outbound HTTPS CONNECT proxy or host-controlled domain-aware egress gateway with explicit IdP endpoints, including discovery/JWKS/token endpoints and approved redirects; remove the generic public TCP 443 rule and allow only that proxy address/port. Validate TLS end-to-end to the IdP and constrain CONNECT destinations. Pick and test the gateway under a separate architecture decision; it is not secretly assumed installed here.

- Block all other forwarding, internal metadata addresses, LAN scans, arbitrary IMAP/SMTP endpoints and external DNS except approved resolver. Inspect and govern Docker DNS via host process and host egress too.
- Host output policies in reference rules are permissive for safe bootstrap/operations. Before production, inventory host VPN peer, DNS, NTP, package repository, registry, certificate/API and monitoring destinations; add reviewed allowlist/proxy-based host egress or document a security-approved exception with monitoring. Do not claim complete exfiltration containment without these controls.
- Scan for exposed services inside Docker and on LAN/IPv6. Local root and docker administrators remain privileged; host firewall is not a sandbox against a fully compromised host.
- The VPS is the sole app ingress but can make arbitrary requests to its allowed BFF port if compromised. Require user authentication, antiforgery and ACLs irrespective of source. Protect/monitor VPS because a compromised reverse proxy can observe or hijack sessions; use fast session revocation and certificate/key rotation.

## 9. Deployment, secrets and operations

### 9.1 Deployment sequence and release gates

Implement infrastructure as reviewed, version-controlled configuration with secrets referenced, not committed. Use staging with synthetic mail and a separate IdP app/hostname, AOP certificate and session key ring. No production/QA cross-trust.

| Stage | Required checks before proceeding |
|---|---|
| 1. Inventory | Confirm canonical hostname, actual mail host and routing, address ranges, network/IPv6, router settings, admin IP, Cloudflare plan and identity provider, service capabilities. Record approved assumptions. |
| 2. Provision | Harden Linux, update packages, restrict SSH, establish console access, configure provider network ACLs, generate independent WG keys. Establish Pi router/no inbound rules. |
| 3. Network | Apply default-deny VPS and Pi firewalls, establish outbound Pi VPN, verify only exact peer routes, ensure Pi firewall precedes Docker, reject LAN/container and VPN/LAN transit. |
| 4. TLS and edge | Issue origin cert and dedicated AOP certificate, set Full (strict), WAF, cache bypass, TLS minimum, rate limits and DNS. Activate custom AOP, enforce mTLS, refresh ranges; verify another zone is rejected. |
| 5. App deployment | Build/scan signed immutable ARM64 artefact, prepare approved secret files, encrypted state/key ring, session and local account stores. Install Docker guard, run hardened Compose, inspect actual UID/caps/bindings and socket peer. |
| 6. Auth and mail | Register exact OIDC redirect, require MFA, provision local allowlist, validate good/bad issuer/subject, test anti-CSRF and logout. Confirm secure mail transport and trusted catch-all provenance. |
| 7. User workload | Test mail flows, concurrent shared state, original From and Send As checks against actual SMTP acceptance, hostile email/attachments and uncertain-send handling. |
| 8. Release | Complete security verification section 10, independent assessment, restore drill, monitoring and alert validation, approval of open policy decisions and exceptions. |

If not all prerequisites are met (custom AOP unavailable, no MFA assurance, durable ticket storage missing, scanner failure, recipient metadata not trustworthy, or unverified networks), affected features must remain disabled. Do not deploy a permissive substitute.

### 9.2 Secret management and rotation

| Secret / trust material | Owner/location | Controls and rotation |
|---|---|---|
| Cloudflare API token | Admin vault/CI secret, scoped zone/action | Short-lived where supported; revoke upon admin change or suspected disclosure; do not place on Pi/VPS. |
| Origin TLS key/cert | VPS root-restricted /etc/nginx/tls | Distinct from AOP client key; renew before expiry; verify Full (strict) after rotation. |
| AOP CA signing key | Offline/encrypted workstation or approved PKI | Exclusive CA, not on VPS/Pi; record certificate issuance; rotate trust anchor on compromise. |
| AOP client leaf key | Cloudflare custom zone/host config; protected provisioning | Never deploy to Pi; rotate before expiry, remove obsolete trust, check mTLS after reload. |
| WireGuard private keys / optional PSK | Each peer's root-owned local configuration | Distinct peer keys, never commit; rotate on compromise immediately and periodically with maintenance/parallel peer plan. |
| OIDC confidential client secret | Pi Docker secret files or vault | No browser/VPS exposure; least scopes; coordinate rotation with IdP and service restart, expire old secret. |
| Mail access/submission credentials | Pi Docker secrets/vault | Scope to required mail permissions, rotate and revoke, backend enforcement; do not distribute to users. |
| Data Protection certificate+password and key ring | Pi encrypted storage; separately protected secrets | Backup securely; retain required older private certificates until protected keys can be recovered; revoke when compromise warrants session invalidation. |
| Durable session/account store credentials | Pi vault/secrets | Separate DB role least privilege; rotate without corrupting session records; validate expiry/revocation. |
| Backup keys and admin SSH keys | Separate operator vault/offline copies | Independent recovery/access, MFA and audit, no shared keys; revoke removed operators. |

Example baseline rotation schedule is a **policy decision**, not a protocol necessity: review peer keys at least quarterly, rotate WireGuard peers annually or on compromise, rotate short-lived app/API credentials per issuer/vault policy and renew AOP/origin certs sufficiently before expiry (alerts at 60/30/14/7 days or approved equivalent). Record expiry and ownership in asset inventory. Test rotations on both sides; do not destroy keys needed to decrypt current state or restore backups until approved retention ends.

Never put production secrets into `.env`, Docker image layers/build args, logs, JS frontend, screenshots, Git or backups without separate encryption/authorisation. Debian/Ubuntu root-only files are not a substitute for endpoint security. Use a central vault/HSM where appropriate, environment-isolated credentials and independently protected recovery materials. Secret rotation should not silently expand mailbox/identity permission.

### 9.3 Security updates and maintenance

On Debian/Ubuntu VPS and ARM64 Pi:

```bash
sudo apt-get update
sudo apt-get install unattended-upgrades apt-listchanges
sudoedit /etc/apt/apt.conf.d/20auto-upgrades
```

```ini
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

Configure `/etc/apt/apt.conf.d/50unattended-upgrades` to match the actual distro security origin patterns. Do not blindly copy release codenames. Enable automatic security updates from approved signed repositories, test with `sudo unattended-upgrade --dry-run --debug` in a controlled environment (avoid sharing raw debug logs publicly), monitor failures and reboot-required indicators.

- Maintain supported kernel, WireGuard, Nginx, OpenSSL, Docker and OS. For Docker packages from external vendor repos, review/update these explicitly; distro unattended upgrades may not include them.
- Plan security reboots (particularly a Pi hosting app) with safe drain/status procedures. Do not resend pending uncertain mail on restart. Ensure firewall loads first, WireGuard reconnects, and Docker starts only after dependencies.
- Track current .NET LTS patches, Vue/toolchain dependencies and base image updates. Rebuild, sign/attest, scan and deliberately deploy new immutable images rather than hoping container OS auto-updates work on a read-only filesystem.
- SBOM for each release, dependency/SCA scanning, secret scanning, source review, infrastructure policy lint, container vulnerability/image scanning and DAST/security tests in CI. Do not expose CI runner or registry credentials to the web application. Require signed commit/build provenance where available. Deploy only approved artefacts; production secrets injected at runtime.
- Verify image architecture, digest, provenance and resources on Pi. Maintain recoverable rollback of *compatible* image and application data/schema versions; never restore a known vulnerable version without a time-limited emergency risk approval.

### 9.4 Observability and restricted audit

Collect useful, minimised operational metrics and security audit separately:

| Layer | Signals |
|---|---|
| Cloudflare | WAF/rate-limit events, unusual origin traffic, config changes, TLS/edge certificate and AOP health; redact/minimise paths, queries and sensitive bodies. |
| VPS | nginx HTTPS/mTLS failures, request counts/status and upstream latency, firewall drops (rate-limited), IP refresh status, WG last handshake, SSH/auth events and package/reboot state. |
| Pi | nftables and DOCKER-USER counters, unexpected listeners/published ports, Docker health/restarts/OOM, CPU/RAM/temp/storage/SSD wear, filesystem/volume permissions, patch and backup status. |
| BFF/IdP | Authentication successes/denials, MFA/recovery, session issue/revoke, local user allowlist changes, mailbox grant changes, Send As policy changes, denied accesses, outbound submissions and outcomes, malware blocks, unknown send/Sent filing failures. |
| Postfix/Dovecot | Connection attempts, transport queue/errors, sender refusal, delivery provenance integrity, quota and relevant security events. Correlate without copying secrets into app logs. |

- No raw OAuth codes, state, session IDs, cookie headers, auth tokens, passwords, email bodies/attachments, complete query strings or secret paths/values in ordinary telemetry.
- Audit must preserve actor, action, resource scope, intended From where justified, result, timestamp and opaque correlation ID. Limit subject/recipient/email address logging to approved security needs. Separate restricted audit viewer from ordinary admins and operational logs; protect from tampering and unapproved deletion.
- Restrict access to logs at every layer. Bound log storage, rotate and monitor dropped events. Log injection prevention, accurate time via authenticated/safe time synchronisation, protected central forwarding if approved, minimal retention. IP addresses and sender identity data may be personal information; apply the approved privacy policy.
- Alerts must be actionable: stale Cloudflare IP refresh, cert expiry, unexpected public listener, WG loss, Pi firewall/service inactive, elevated failed auth/denial, unusual catch-all Send As use/SMTP volume, tampering, repeated malware, storage/backup failure and patch deadline.
- Do not unconditionally send sensitive alert details through email/chat/monitoring third parties; restrict data and channels per policy.

### 9.5 Backup, recovery and rollback

- Inventory data ownership: Postfix/Dovecot messages and trusted delivery metadata, mailbox/identity grants, local account directory, session and submission state, private drafts, Data Protection ring, necessary certificate recovery material, audited settings and required audit records.
- Protect encrypted backups offline/immutable at appropriate intervals; separate production and backup credentials. Prefer tested RPO/RTO per functional spec rather than arbitrary guarantees. Test full restore to isolated staging, integrity of mailbox provenance, access rules, draft/Sent visibility and recoverability.
- Never revive revoked users/identity grants, pre-compromise sessions or queued ambiguous sends by restoring old records. Reapply current revocation/security state, rotate secrets when compromise is suspected, clear obsolete sessions and reconcile outstanding submission statuses before enabling send.
- Document recovery from lost VPS, lost Pi, WireGuard disruption, incorrect DNS/cert, failed IP update, IdP outage and storage loss. Provider console and local console are independent of webmail credentials.
- Do not restore public origin fallbacks, broad firewall rules, global AOP or Flexible TLS to recover availability. Recover with correct restricted configuration and controlled maintenance.

### 9.6 Operational checklist

**Daily / automated**

- [ ] Last successful Cloudflare IPv4/IPv6 refresh, Nginx trust consistency, nftables sets and provider ACLs checked.
- [ ] AOP/ origin certificates valid and expiry alerts healthy; edge Full (strict), min TLS 1.3, WAF/rate limits and cache bypass unchanged.
- [ ] Both WireGuard peers healthy; no home router forwards or public IPv6 application ingress; monitor route and allowed-peer changes.
- [ ] VPS/Pi firewall and Docker guards active; container port bound only to 10.77.0.2:5000; no unintended wildcard bindings or admin ports.
- [ ] Login/MFA policy, session revocation and mailbox/send abuse alerts evaluated.
- [ ] Automated signed OS security updates checked; container dependency scans and security release alerts reviewed.
- [ ] Backups, queue/submission reconciliation, malware scanner and storage status checked.

**Weekly / monthly**

- [ ] Review account, mailbox, identity grants and reserved catch-all address exclusions.
- [ ] Review Cloudflare dashboard/API users, provider console access, SSH keys, Docker administrator rights and secrets access.
- [ ] Confirm current app image security patch level, immutable provenance, resource limits, non-root/readonly settings and host security configuration.
- [ ] Run representative negative access and malicious-rendering tests, including direct origin, other-zone AOP, forged delivery provenance, mailbox isolation and stale sessions.
- [ ] Review WAF false positives and rate thresholds narrowly; no broad exceptions.
- [ ] Inspect logs/alerts, minimise retention, verify time and audit integrity.
- [ ] Restore test sample data and audit state; exercise disconnect/recovery without duplicate sends.

**On every relevant change**

- [ ] Review threat model and impacted functional/security requirements.
- [ ] Validate syntax before applying; access console and rollback plan ready.
- [ ] Test both IP families, normal and adverse OIDC callbacks, real forwarded source, firewall counters, actual From and SMTP outcomes.
- [ ] Rotate/revoke keys/certificates and sessions when required; no stale peer routes or trust bundle.
- [ ] Do not allow maintenance exceptions to persist, revalidate entire trust chain and evidence.

## 10. Security verification and incident response

### 10.1 Configuration validation commands

Run from the relevant trusted console and from a separate authorised external/LAN test machine. These commands are diagnostic, not a claim of verification performed on the user's infrastructure. Replace all example addresses.

```bash
# VPS
sudo nginx -t
sudo nft -c -f /etc/nftables.conf
sudo nft list table inet webmail_vps
sudo ss -lntup
sudo wg show wg0
ip route get 10.77.0.2

# Pi
sudo systemctl is-active webmail-pi-firewall.service wg-quick@wg0.service docker.service
sudo nft list table inet webmail_pi
sudo iptables -S DOCKER-USER
sudo iptables -S WEBMAIL-IN
sudo ss -lntup
sudo wg show wg0
sudo docker network inspect webmail_webmail
sudo docker compose -f /opt/webmail/docker-compose.yml ps
sudo docker compose -f /opt/webmail/docker-compose.yml config --quiet
```

Docker userland proxy is disabled, so `ss` might show no listening userspace socket for the published address even while DNAT works. Verify actual `docker port`, rule table, conntrack and connection tests. Don't infer "unexposed" only from listener output. Check Docker bridge subnet/name matches the policy and actual app IP; verify reboots and daemon restarts preserve filters.

**Edge TLS and origin bypass (use your real hostname/IP):**

```bash
# From an approved external test network: normal edge access, TLS 1.3 success.
curl -sSI --tlsv1.3 --tls-max 1.3 https://webmail.example.com/

# TLS 1.2 must be rejected at the public Cloudflare edge.
curl -vI --tlsv1.2 --tls-max 1.2 https://webmail.example.com/

# Direct public origin connection from non-CF source must fail at firewall.
# --resolve preserves SNI/hostname to test canonical vhost, not wrong-host failure.
curl --connect-timeout 5 --max-time 10 -I \
  --resolve webmail.example.com:443:203.0.113.10 \
  https://webmail.example.com/

# On VPS, only approved private path is usable; this intentionally lacks headers
# so the app should return 400 if reached, demonstrating protocol reachability.
curl --interface 10.77.0.1 --connect-timeout 3 --max-time 5 \
  -I http://10.77.0.2:5000/
```

Do not use `-k`, disable trust verification or create permissive public firewall rules to make a security test succeed. Direct-origin test failure from non-Cloudflare IP only proves host filtering, not custom AOP. Independently test AOP in an isolated staging configuration with proper server certificate trust and authorised temporary test path, covering missing, wrong/shared-global, other zone's, expired and valid dedicated client certificate. Restore strict settings and verify no alternate virtual host. Never expose production insecurely for a test.

Test LAN/wrong-interface paths from a permitted separate test host: Pi LAN IP:5000 and direct container address must fail, IPv6 must not reach the app, a different VPN peer must be denied, and the VPS retains only its intended app connection. Test source spoofing on LAN with controlled fixtures to confirm that `iifname "wg0"` plus source and DNAT checks, not IP alone, determine access.

### 10.2 Acceptance matrix

| ID | Security validation | Expected result |
|---|---|---|
| NET-01 | Internet TCP to VPS 443 from non-Cloudflare IPv4 and IPv6 | Filtered/denied; edge still works. |
| NET-02 | Direct origin via unrelated Cloudflare zone using global or other client cert, with same Host/SNI | Nginx rejects certificate; no backend application response. |
| NET-03 | Browser TLS 1.2 to edge, then TLS 1.3 | 1.2 rejected, 1.3 accepted; Full (strict) verifies origin server certificate; HSTS effective. |
| NET-04 | VPS WG connection to 10.77.0.2:5000, with correct originating IP | DNAT to expected app port; app validates scheme/Host and later user. |
| NET-05 | Pi physical-interface connection to LAN IP:5000, wg IP:5000 routed from LAN, container IP:8080, other VPN peer | All denied; no app response. |
| NET-06 | Home public IPv4/IPv6 scan and router inspection | No inbound webmail, IMAP, SSH or forwarding exposed by this architecture. |
| NET-07 | Malformed Cloudflare IP list/failed download, concurrent refresh, restart | Last known good retained, no public all-source fallback, alert generated, consistency checked. |
| NET-08 | Docker restart/recreate and Pi reboot; stop WG | Primary guard persists; secondary chain installed; binding never wildcard; outage fails closed. |
| NET-09 | Attacker-supplied X-Forwarded-*, Forwarded, X-Original-*, Host variants | Discarded/rejected; actual visitor IP and https canonical host retained only through trusted hop. |
| NET-10 | Container attempts unauthorised LAN/Docker/metadata destination, disallowed ports/IPv6 | Denied; legitimate TLS mail/DNS/IdP operations unaffected. |
| AUTH-01 | Valid allowlisted IdP identity with required MFA | Secure cookie, local principal; /api/auth/me succeeds; no OAuth token in browser storage. |
| AUTH-02 | Valid IdP user not in allowlist, changed email, wrong issuer/tenant, altered state/nonce, invalid audience | Denied; no local session; generic safe error. |
| AUTH-03 | Cross-site OIDC callback, Strict session cookie, first redirect and same-origin fetch | Only transient correlation/nonce cookies permit callback; valid local session established; no redirect loop. |
| AUTH-04 | Login CSRF, logout CSRF, arbitrary cross-origin POST, missing/invalid token for JSON/send/delete | Denied before state mutation; legitimate top-level login and same-origin API work. |
| AUTH-05 | Revoked session, disabled account, expired idle/absolute lifetime, stale tab | Protected requests deny; draft/submission behavior safe; user can reauthenticate independently. |
| AUTH-06 | No local directory or durable ticket store, unavailable required policy store | Startup fails or affected auth/access fails closed; no fall back to allow-all. |
| MAIL-01 | Guess message/attachment/search resource ID across user/mailbox boundaries | No content/metadata/availability info disclosed; audit denial. |
| MAIL-02 | Catch-all message with valid delivery provenance and grant, forged recipient header, reserved address, no provenance | Exact allowed From only; forged/excluded/unresolved identity never gains rights; actual SMTP submission verified. |
| MAIL-03 | Double submit, revoked grant before send, timeout after possible acceptance, Sent filing failure | No unauthorised or automatic duplicate send, accurate uncertainty/result, reconcile filing separately. |
| MAIL-04 | Hostile HTML, CSS, SVG, form, tracker, link, iframe, attachment, malicious MIME nesting | No active execution or automatic external request; safe rendering and scan/limit behavior; cross-user data inaccessible. |
| MAIL-05 | Backend TLS certificate mismatch / scanner unavailable | Relevant operations fail closed, no insecure fallback. |
| CON-01 | Inspect running UID, privileges, caps, mounts, seccomp, network and Docker socket | Non-root, cap drop ALL, no new privileges, read-only FS, minimal writable dirs, no exposed Docker socket or unexpected port. |
| CON-02 | Attempt writes to root filesystem/privileged execution in controlled test image | Denied; permitted key ring/staging remain functional. |
| OPS-01 | Restore data after simulated loss/incident | Current security state retained/re-established, no revived access or replayed sends; correct provenance. |
| OPS-02 | Logs and telemetry inspection using synthetic auth/code/cookie/mail fixtures | No sensitive content/token/secret exposure; appropriate correlation/audit and alert. |

Run tests periodically, not just at launch. Record commands, environment, actual results and remediation evidence. Perform review against OWASP ASVS at least Level 2 plus higher-assurance controls applicable to privileged mail and identity. Conduct independent penetration testing, dependency review and operational recovery exercises. A successful syntax check or WAF dashboard toggle is not proof of security.

### 10.3 Incident containment playbook

| Suspected event | Immediate containment, subject to incident plan |
|---|---|
| User account compromise | Suspend local account, revoke sessions, suspend sender grants/pending unsubmitted mail, IdP credential/MFA recovery, assess shared mailbox access and evidence. |
| Cloudflare account/API credential compromise | Revoke API tokens/sessions, inspect DNS/WAF/TLS/AOP changes, use trusted provider access, rotate dedicated AOP trust (including rejecting previous trusted CA/client as appropriate), revalidate edge and origin. |
| VPS compromise | Isolate or power off reverse proxy via provider, remove its WG peer from Pi configuration, block affected traffic, revoke application sessions, rotate WG/origin/AOP trust as needed, rebuild from known-good image. Treat plaintext traffic and cookies observable to VPS during compromise as potentially exposed. |
| Pi or Docker administrator compromise | Isolate Pi, remove WG peer, revoke mail/IdP secrets and sessions, pause send, assess mail/identity/audit exposure, rebuild/recover using approved backups and current grants. Do not trust a previously compromised live container or restored queued mail. |
| Malware/HTML incident | Block affected rendering/download feature or message/quarantine, preserve restricted evidence, investigate sanitizer/preview bypass, patch and retest; assess credentials/sessions if application origin was affected. |
| IP refresh/firewall drift | Freeze unauthorised configuration changes, restore reviewed last-known-good scoped rules from console, check both IP families/custom AOP, validate no wildcard exposure; investigate root cause. |
| Ambiguous SMTP or abuse burst | Stop affected submission capability, preserve durable attempt logs, reconcile with Postfix without replaying, re-enable after policy/identity validation. |

Recovery never relies on temporarily disabling AOP, opening home forwards, sharing credentials or turning the app into an unprotected origin.

## 11. Decisions, limitations and references

### 11.1 Review decisions and residual risk

The following decisions supplement the supplied topology and must be accepted or revised before production.

| Topic | Adopted reference decision / required approval |
|---|---|
| Traffic topology | Proxy all SPA/API/auth traffic to Pi from VPS, one canonical web origin. |
| VPN addressing | Example 10.77.0.0/24 with peer-specific /32 AllowedIPs; local app port 5000 -> 8080, dedicated 172.30.77.0/24 bridge. Replace if overlapping. |
| AOP | Custom exclusive CA + zone/hostname client certificate. Global/shared AOP does not meet account-specific requirement; confirm plan. |
| Port 80 | Cloudflare-only optional fixed redirect, prefer close at origin after edge enforcement test; no application proxy. |
| VPS/Pi firewall | nftables on both hosts; Pi independent forward guard plus Docker's iptables/DOCKER-USER secondary control. No global ruleset flush on Pi. |
| TLS separation | Browser TLS min 1.3; separate strict origin TLS + mTLS; HTTP inside authenticated encrypted WG. VPS plaintext termination and Cloudflare visibility are explicitly residual trust. |
| IdP | Generic confidential OIDC flow with provider-specific issuer/tenant/MFA checks mandatory; select actual provider/client and callback policy. Strict application cookie plus None transient OIDC cookies. |
| Session/data | Persistent encrypted Data Protection key ring plus required server-side durable ticket store, local directory and authorisation adapters. Their concrete implementation is not supplied. |
| Mail services | Example separate LAN mail host and DNS resolver; confirm actual addresses, mail ingestion and credential/ACL/provenance design. No public SMTP via Cloudflare HTTP proxy or new home router forwards. |
| Egress | Native container forwarding guard restricts private access and ports; generic public outbound TCP 443 remains to accommodate IdP. Approve or implement strict domain-aware egress proxy before production. Host output is permissive for bootstrap; approve explicit operational egress plan. |
| Resource policies | Example limits, session times, cert validity and maintenance periods. Measure/tune and document approved policy. |
| Safe mail | Sanitised sandbox frame or plain text; scanner, MIME library configuration and full mail access/send logic need separate implementation and validation. |
| Availability | Single VPS, Pi, Cloudflare and home ISP/power dependencies; no automatic failover path bypassing security. Recovery and availability targets require operational planning. |
| Scope | Retain Postfix/Dovecot; potential replacement explicitly deferred. No claim that existing infrastructure already satisfies the design. |
| Validation | This document contains copy-pasteable configuration templates and security application wiring, not an executed deployment or certified penetration test. Validate syntax/versions, actual packet flow, app adapters, policy availability and full matrix in staging. |

### 11.2 Common pitfalls summary

- Using Flexible/Full (without strict), trusting Cloudflare Origin CA as a client certificate CA, or assuming global AOP authenticates a single account.
- Treating orange-cloud DNS as an access control. Origin IP leakage must not defeat the firewall or mTLS.
- Promising HTTP/IMAP/SMTP exposure through the same Cloudflare HTTP proxy, or forwarding home router ports to fix a tunnel problem.
- Trusting `X-Forwarded-For` from the public client, appending untrusted hops, using blanket `KnownProxies.Clear()`/empty network lists, or accepting an entire Docker subnet as trusted without evidence.
- Putting Docker behind UFW INPUT rules only, publishing 0.0.0.0, disabling Docker netfilter, globally flushing nftables while Docker runs, or matching only post-NAT source/destination without the actual interface and original host port.
- Enabling no-new-privileges but running privileged/root or mounting host/Docker socket; persisting secrets in image/env/JS; assuming local Compose secrets are encrypted storage.
- Forcing Strict on OIDC correlation/nonce cookies, allowing arbitrary login redirects, auto-provisioning from email, saving OAuth tokens into browser storage, using a stateless cookie without session revocation, or trusting membership/IdP claims as mailbox grants.
- Assuming SameSite, CSP, WAF or Vue template escaping alone makes untrusted email safe, or rendering mail with unrestricted `v-html`; adding allow-scripts and allow-same-origin to message frames.
- Treating SMTP acceptance as delivery, blindly retrying after uncertain submission, or using a forged To/Delivered-To header to authorise catch-all sender identity.
- Ignoring IPv6, DNS/SSRF or outbound data exfiltration, and overclaiming security from an L3/L4 firewall alone.

### 11.3 Primary references

Consult current official versions when implementing; product settings, package versions and plan features change.

- Microsoft .NET support policy: <https://dotnet.microsoft.com/en-us/platform/support/policy>
- Cloudflare AOP overview and trust distinctions: <https://developers.cloudflare.com/ssl/origin-configuration/authenticated-origin-pull/>
- Cloudflare global AOP shared certificate warning: <https://developers.cloudflare.com/ssl/origin-configuration/authenticated-origin-pull/set-up/global/>
- Cloudflare zone custom AOP: <https://developers.cloudflare.com/ssl/origin-configuration/authenticated-origin-pull/set-up/zone-level/>
- Cloudflare per-hostname custom AOP: <https://developers.cloudflare.com/ssl/origin-configuration/authenticated-origin-pull/set-up/per-hostname/>
- Cloudflare origin protection: <https://developers.cloudflare.com/fundamentals/security/protect-your-origin-server/>
- Cloudflare IP range sources: <https://www.cloudflare.com/ips/>; <https://www.cloudflare.com/ips-v4>; <https://www.cloudflare.com/ips-v6>
- Cloudflare minimum TLS setting: <https://developers.cloudflare.com/ssl/edge-certificates/additional-options/minimum-tls/>
- Cloudflare TLS 1.3 enablement: <https://developers.cloudflare.com/ssl/edge-certificates/additional-options/tls-13/>
- Cloudflare zone setting API: <https://developers.cloudflare.com/api/zones/settings/methods/edit/>
- Cloudflare HTTP headers: <https://developers.cloudflare.com/fundamentals/reference/http-headers/>
- Cloudflare rate limiting: <https://developers.cloudflare.com/waf/rate-limiting-rules/>
- WireGuard quick start: <https://www.wireguard.com/quickstart/>
- Nginx real-IP: <https://nginx.org/en/docs/http/ngx_http_realip_module.html>
- Nginx SSL and proxy modules: <https://nginx.org/en/docs/http/ngx_http_ssl_module.html>; <https://nginx.org/en/docs/http/ngx_http_proxy_module.html>
- Docker firewall behavior: <https://docs.docker.com/engine/network/packet-filtering-firewalls/>
- Docker iptables and DOCKER-USER: <https://docs.docker.com/engine/network/firewall-iptables/>
- Docker native nftables backend: <https://docs.docker.com/engine/network/firewall-nftables/>
- Docker Compose specification / secrets: <https://docs.docker.com/reference/compose-file/services/>; <https://docs.docker.com/compose/how-tos/use-secrets/>
- ASP.NET Core 10 forwarded headers: <https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/proxy-load-balancer?view=aspnetcore-10.0>
- ASP.NET Core forwarded header security change: <https://learn.microsoft.com/en-us/aspnet/core/breaking-changes/8/forwarded-headers-unknown-proxies?view=aspnetcore-10.0>
- ASP.NET Core OIDC web authentication: <https://learn.microsoft.com/en-us/aspnet/core/security/authentication/configure-oidc-web-authentication?view=aspnetcore-10.0>
- ASP.NET Core SameSite cookies: <https://learn.microsoft.com/en-us/aspnet/core/security/samesite?view=aspnetcore-10.0>
- ASP.NET Core anti-request-forgery: <https://learn.microsoft.com/en-us/aspnet/core/security/anti-request-forgery?view=aspnetcore-10.0>
- ASP.NET Core Data Protection key storage and key-encryption at rest: <https://learn.microsoft.com/en-us/aspnet/core/security/data-protection/configuration/default-settings?view=aspnetcore-10.0>; <https://learn.microsoft.com/en-us/aspnet/core/security/data-protection/implementation/key-encryption-at-rest>
- OWASP ASVS: <https://owasp.org/projects/ASVS/>
- OWASP Authorization, XSS and SSRF guidance: <https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html>; <https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html>; <https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html>
- SMTP and mail message format: <https://www.rfc-editor.org/rfc/rfc5321.html>; <https://www.rfc-editor.org/rfc/rfc5322.html>
- IMAP4rev2 and ACL: <https://www.rfc-editor.org/rfc/rfc9051.html>; <https://www.rfc-editor.org/rfc/rfc4314.html>

---

**End of architecture specification.**
