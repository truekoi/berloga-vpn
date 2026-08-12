# Xray REALITY Deployment (Ansible)

Ansible automation for a private VPN gateway on **AWS Lightsail**. One command
creates the instance, points DNS at it and deploys the stack:

- **Xray** - VLESS + REALITY, traffic indistinguishable from ordinary TLS
- **AmneziaWG** - WireGuard with obfuscation; plain WG has a fixed packet signature
- **unbound** - resolver forwarding upstream over DNS-over-TLS
- **dnsmasq** - DNS inside the tunnel for WireGuard clients
- **Caddy** - optional fallback site (off by default)
- **Route53** - keeps the domain's A record pointed at the instance
- **SSM Parameter Store** - every key and UUID, so rebuilding the server does
  not invalidate configs already handed out

---

## Requirements

**On the control node:**

- Ansible (`pip install ansible`)
- `boto3` for the AWS modules (`pip install boto3`)
- AWS CLI configured for an account with access to Lightsail and Route53:
  ```bash
  aws configure    # Access Key, Secret Key, region (eu-west-1)
  ```
- An SSH key **created in Lightsail beforehand** and downloaded locally:
  ```bash
  mv ~/Downloads/vpn-key.pem ~/.ssh/vpn-key
  chmod 400 ~/.ssh/vpn-key
  ```

**AWS resources to create first:**

- A key pair in Lightsail (its name goes into `99-local.yml`)
- A Route53 hosted zone for your domain (zone name goes into `99-local.yml`)

---

## Quick start

**1. Create the local config:**

```bash
cp inventory/group_vars/all/99-local.yml.example inventory/group_vars/all/99-local.yml
```

**2. Fill in your values** - this is the only file you need to edit:

```yaml
route53_zone_name: example.com     # your Route53 hosted zone
subdomain: vpn                     # gives vpn.example.com; "" = zone apex

aws_profile: "default"             # profile from ~/.aws/credentials
ssm_namespace: "vpn"               # parameter prefix: /vpn/prod/...

lightsail_instance_name: vpn-gw
lightsail_key_pair_name: vpn-key   # name of the key pair created in Lightsail
lightsail_ssh_key_path: "~/.ssh/vpn-key"

users:                             # one name per person or device
  - alice
  - bob
```

Set `ssm_namespace` **once, before the first run**: keys and UUIDs live under
this prefix, and changing it later orphans them - every config already issued
stops working.

**3. Deploy:**

```bash
ansible-playbook playbook/playbook.yml
```

The first run takes 5-10 minutes: it creates the instance, builds the AmneziaWG
kernel module, and generates and stores every key in SSM.

Re-running is safe and touches nothing. With an unchanged configuration the run
finishes at `changed=0`: keys are not regenerated, the kernel module is not
rebuilt, services are not restarted. Run it any time, including just to confirm
the server still matches the config.

**4. Hand out the configs** - see [Where to get client configs](#where-to-get-client-configs).

The inventory (`inventory/inventory.yml`) and roles path come from
`ansible.cfg`, so no `-i` flag is needed.

One caveat: **do not run the playbook with your own VPN connected**. If the run
restarts Xray or WireGuard it will cut the SSH session that goes through that
same tunnel, and fail with `unreachable` half way through.

### Adding or revoking a user

Edit `users` in `99-local.yml` and run:

```bash
ansible-playbook playbook/playbook.yml --tags users
```

Existing credentials are left alone; a removed name loses access everywhere -
in the configs, in SSM and on the server. See
[Managing clients](#managing-clients) for details.

### How the config is organised

Variables live in `inventory/group_vars/all/`. Ansible reads **every** file in
that directory in alphabetical order and merges them, so the order is encoded in
the names:

| File | Contents | In git |
|---|---|---|
| `00-defaults.yml` | the whole configuration, with placeholders instead of real values | yes |
| `99-local.yml` | your domain, AWS profile, instance and key names, roster of users | **no** |

The local file is read last and overrides the placeholders, so nothing has to be
passed via `-e`. The split keeps the repository from being tied to one domain,
one account and one set of people - and makes it shareable without cleaning
anything out first.

Running a single role by tag:

```bash
ansible-playbook playbook/playbook.yml --tags xray
ansible-playbook playbook/playbook.yml --tags wireguard
ansible-playbook playbook/playbook.yml --tags lightsail
```

---

## What a run does

1. **lightsail** (on `localhost`): finds or creates the instance named by
   `lightsail_instance_name` (Debian 12, bundle `nano_3_0`), opens
   `xray_port`/tcp and `wg_port`/udp, reads the public IP and adds the host to
   the in-memory `vps` group.
2. **route53**: points the domain's A record at that IP.
3. Ansible connects over SSH (user `admin`) and applies the roles:
   `ssm`, `cloudflared`, `dnsmasq`, `wireguard`, `xray`, `caddy`.
4. The **xray** role validates the REALITY dest (`xray tls ping`), takes the
   x25519 key pair, shortId and client UUIDs from SSM (generating them **only on
   the first run**) and deploys the config.
5. Finished client configs are published to SSM, one parameter per person and
   protocol.

### Where to get client configs

They are deliberately **not** printed by the run: a `vless://` link embeds the
UUID, which is the entire credential, and credentials do not belong in logs.
Only client names are shown.

One person's link:

```bash
aws ssm get-parameter --name /<namespace>/prod/clients/<name>/vless \
  --with-decryption --query Parameter.Value --output text
```

All of them:

```bash
aws ssm get-parameters-by-path --path /<namespace>/prod/clients --recursive \
  --with-decryption --query "Parameters[].[Name,Value]" --output text
```

A `vless://` link goes into v2rayNG / v2rayN / Streisand / Hiddify / Happ; the
`.conf` from `<name>/amneziawg` is imported into an AmneziaWG-capable client.

---

## Configuration

All the knobs live in **`inventory/group_vars/all/`**.

### Install toggles

```yaml
install_lightsail:   true
install_route53:     true
install_cloudflared: true
install_dnsmasq:     true
install_wireguard:   true
install_xray:        true
install_caddy:       false   # fallback site; when true Xray falls back to caddy_port
```

### Xray / REALITY

| Variable | Default | Purpose |
|---|---|---|
| `xray_reality` | `true` | REALITY mode (mutually exclusive with `xray_tls`) |
| `xray_tls` | `false` | Classic TLS + Certbot (alternative to REALITY) |
| `xray_reality_server_name` | `swcdn.apple.com` | SNI used as camouflage |
| `xray_reality_dest` | `swcdn.apple.com:443` | Where the TLS handshake is proxied |
| `xray_port` | `443` | Inbound port |
| `xray_dns_query_strategy` | `UseIPv4` | Resolution strategy (no IPv6 leaks on Lightsail) |
| `xray_enable_bbr` | `true` | Enable TCP BBR |
| `users` | list | Client names (in `99-local.yml`); UUIDs are generated and kept in SSM |
| `xray_version` | `""` | Pin the Xray release; empty means latest (not advised) |
| `xray_access_log` | `none` | Access log is off on purpose, see below |
| `mss_clamp_value` | `1400` | MSS clamping, required on Lightsail (see its own section) |
| `xray_transport` | `tcp` | `tcp` (REALITY + Vision) or `xhttp` (REALITY + XMUX) |
| `xray_xhttp_path` | `/assets/media` | XHTTP endpoint path (only with `xhttp`) |

> **When to switch the transport to `xhttp`.** If the first transfer through the
> tunnel runs at full speed and everything after it collapses to a few KB/s,
> that is per-flow shaping: one long TLS session moving a large continuous
> volume is easy to single out. XHTTP splits the tunnel into short HTTP requests
> and the shape disappears. Measured on a real line: `tcp` gave 11 MB/s and then
> 950 B/s; `xhttp` gives a steady 9-16 MB/s.
>
> Rotating the address does not help in this case - that is exactly what
> distinguishes flow shaping from a blocked IP.
>
> The cost: slightly lower efficiency, and the client must speak XHTTP (recent
> v2rayN / Streisand / Happ). `flow=xtls-rprx-vision` is not used with `xhttp` -
> it operates on the TLS records of one long connection - and is dropped from
> the config and the links automatically. Every client must re-import.

> **Why the access log is off.** It records which client went where and when - a
> map of everyone's activity, in plaintext, on a machine whose whole purpose is
> privacy. Seizure or compromise would hand over all of it at once; rotation
> does not fix that, it only bounds how far back the record goes. The error log
> stays, since it records failures without destinations.
>
> To debug a problem, turn it on temporarily with
> `-e xray_access_log=/var/log/xray/access.log`, then set it back to `none`.
>
> For the same reason the playbook does not print `vless://` links: a link
> contains the UUID, i.e. the whole credential. Only names are shown; the links
> are fetched from SSM on demand.

> **On choosing `xray_reality_server_name`:** the Apple software-update CDN is
> stable, speaks TLS 1.3 and HTTP/2, is reachable everywhere and is not one of
> the overused google/microsoft SNIs. `serverNames` must be a valid SAN of the
> dest certificate. Verify on the server:
> ```bash
> xray tls ping swcdn.apple.com
> ```
> In the `Pinging with SNI` section expect `TLS 1.3`, `Handshake succeeded`, and
> the domain itself listed under `Cert's allowed domains`. Alternatives if it
> stops working: `www.samsung.com`, `www.nvidia.com`, `www.icloud.com`.

The playbook checks exactly this on every run and fails if the dest stops
serving TLS 1.3 or its certificate no longer covers the SNI - which is what
protects against silently losing the camouflage.

`xray tls ping` does not report HTTP/2 support, so it is not checked
automatically; verify it once when picking a domain
(`curl -sI --http2 https://<domain> | head -1`).

### Routing rules (built into `xray.reality.j2`)

- private IPs blocked (`geoip:private`)
- BitTorrent blocked
- QUIC leak blocked (`udp/443`), so clients cannot bypass the tunnel over HTTP/3
- ad domains blocked (`geosite:category-ads-all`)
- sniffing with `routeOnly` for correct routing

---

## Secrets: AWS SSM Parameter Store

Every long-lived secret is stored in **SSM Parameter Store** as an encrypted
`SecureString` - not in the repository, and not only on the instance.

### Why

The routine operation here is *the instance address becomes unusable and the
instance is rebuilt*. Anything that lived only on the machine dies with it, and
**every link handed out stops working**. With the identity in SSM, a rebuild
moves **only the A record**:

| Secret | SSM parameter |
|---|---|
| REALITY private key | `/<namespace>/prod/xray/reality_private_key` |
| REALITY public key (`pbk`) | `/<namespace>/prod/xray/reality_public_key` |
| REALITY shortId (`sid`) | `/<namespace>/prod/xray/reality_short_id` |
| Client UUIDs (JSON roster) | `/<namespace>/prod/xray/clients` |
| WireGuard server private key | `/<namespace>/prod/wireguard/server_private_key` |

Parameters are created on the first run and **never regenerated**. The prefix is
`/<ssm_namespace>/<deploy_env>` - change `deploy_env` to bring up a second,
fully isolated stack.

Encryption uses `alias/aws/ssm`, the free AWS-managed key. Switch
`ssm_kms_key_id` to a CMK for per-key IAM policy and CloudTrail visibility into
who decrypted what.

All AWS calls are made **from the control node**; the VPS never receives
credentials.

### Inspecting

List parameters without values:

```bash
aws ssm get-parameters-by-path --path /<namespace>/prod --recursive --query 'Parameters[].Name' --output table
```

One decrypted secret:

```bash
aws ssm get-parameter --name /<namespace>/prod/xray/reality_public_key --with-decryption --query Parameter.Value --output text
```

The whole namespace decrypted, for disaster recovery:

```bash
aws ssm get-parameters-by-path --path /<namespace>/prod --recursive --with-decryption --query 'Parameters[].[Name,Value]' --output text
```

The client roster as readable JSON:

```bash
aws ssm get-parameter --name /<namespace>/prod/xray/clients --with-decryption --query Parameter.Value --output text | jq .
```

### Ready-to-paste client configs

Besides the identity, the playbook stores **assembled configs** in SSM, one
parameter per user and protocol. Granting access is open the parameter, copy,
send:

```
/<namespace>/prod/clients/<name>/vless        a ready vless:// link
/<namespace>/prod/clients/<name>/amneziawg    a complete .conf file
```

Commands to fetch them are in
[Where to get client configs](#where-to-get-client-configs).

A parameter is rewritten only when its contents actually change:
`put-parameter --overwrite` creates a new version even for an identical value,
and SSM keeps a bounded number of versions. Configs of revoked users are
deleted - otherwise a working link would sit there in the clear after access was
withdrawn.

**What each client understands.** The `.conf` from `amneziawg` is AmneziaWG
format, accepted by applications with direct awg support. The main **AmneziaVPN
application imports only its own format** (a `vpn://` link or its `.vpn` file)
and answers a bare `.conf` with
`ErrorCode: 900 - config does not contain any containers`. That is not a sign of
a corrupted file.

### AmneziaWG protocol generation

`wg_awg_version` in `roles/wireguard/defaults/main.yml`:

| | obfuscation parameters | who needs it |
|---|---|---|
| `2` (default) | `S1..S4`, `H1..H4` | AmneziaVPN 4.8.12.9+ defaults to AmneziaWG 2.0 and will not connect with a 1.0 profile |
| `1` | `S1/S2`, `H1..H4` | only for clients that do not understand `S3/S4` |

The server side handles both: the installed `amneziawg-tools` v3.x parses the
full set (`Jc/Jmin/Jmax`, `S1..S4`, `H1..H4`, `I1..I5`).

The two parameters added in 2.0 behave differently:

- **`S3`** pads cookie-reply packets, a rare packet type, and costs nothing in
  steady state.
- **`S4`** pads **every** transport packet, so it comes straight out of the
  usable MTU. It is generated small, and the advertised MTU is set low enough to
  absorb it. Otherwise packets exceed the path MTU, and the symptom is not an
  error but slow or stalled transfers.

Changing `wg_awg_version` changes the parameter set, so the obfuscation profile
is regenerated and **every config must be re-issued** - old ones will not
complete a handshake. The playbook notices on its own: if SSM holds a 1.0
profile while version 2 is requested, it warns and generates a new one.

### Managing clients

The roster is `users` in `99-local.yml`. It drives both protocols: each name
gets a VLESS UUID *and* a WireGuard peer. Everything else is generated:

- **add** - append a name and run `--tags users`; existing UUIDs, keys and
  addresses are untouched;
- **revoke** - remove the name; the UUID, the peer, the SSM entries, the
  published config and the file on the server all disappear;
- **rename** = revoke plus create: the name is the identifier, so a renamed user
  gets fresh credentials and the old ones stop working;
- **no change** - nothing is written to SSM, the run is idempotent.

Before the roster is written to SSM the playbook asserts that the number of
entries matches the number of users and that UUIDs and addresses are unique. An
incomplete roster is not saved: it would become the source of truth for every
later run, and would surface only as one user whose link never appeared.

### Rotation: `ssm_regenerate`

Defaults to `false` - only missing items are created, anything already stored is
reused.

```bash
# one-off forced regeneration, e.g. on suspected compromise
ansible-playbook playbook/playbook.yml -e ssm_regenerate=true
```

With `true` the REALITY keys, shortId, all client UUIDs and the WireGuard server
key are regenerated. **This invalidates every link and every peer** - the
playbook says so in its output. Keep the flag `false` in group_vars so an
ordinary run can never wipe the identity; pass it only via `-e`.

### Manual rotation via AWS CLI

Rotation is a deliberate act: it invalidates client links.

Revoke a single device by editing the JSON roster and putting it back:

```bash
aws ssm put-parameter --name /<namespace>/prod/xray/clients --type SecureString --key-id alias/aws/ssm --overwrite --value '<new JSON>'
```

Replace the REALITY identity entirely (all links change, everyone re-imports):

```bash
aws ssm delete-parameters --names /<namespace>/prod/xray/reality_private_key /<namespace>/prod/xray/reality_public_key /<namespace>/prod/xray/reality_short_id
```

Then just re-run the playbook - it sees the parameters missing and creates a new
identity.

### IAM for the control node

Grant by prefix, not on `*`:

- `ssm:GetParameter`, `ssm:GetParameters`, `ssm:GetParametersByPath`,
  `ssm:PutParameter` on `arn:aws:ssm:<region>:<account>:parameter/<namespace>/*`
- `kms:Encrypt`, `kms:Decrypt` on the key behind `alias/aws/ssm`

---

## Rotating the IP address

Intermediate equipment may throttle a specific address: the tunnel still
connects but delivers a few KB/s over an otherwise healthy link. Fixed by
changing the address:

```bash
ansible-playbook playbook/rotate-ip.yml
```

About two minutes. A stop/start assigns a fresh dynamic IP while the disk and
the entire setup stay in place - only the A record moves. **Clients need no
changes**: their configs point at the domain, not the address. That is precisely
why the domain is there.

The playbook waits for the instance to stop completely before starting it (AWS
returns the same address otherwise), verifies the address actually changed,
updates DNS and brings the services back up - including rebuilding the AmneziaWG
module if the reboot landed on a newer kernel. It ends by asserting that Xray
and WireGuard are genuinely `active`.

Rebuilding the instance to change the address is unnecessary: that is 15 minutes
instead of two, and reinstalls everything. Rebuild only when the machine itself
is broken.

### Diagnosing throughput

Three different problems produce similar complaints. Measurements tell them
apart.

**Use one test, three times in a row** - the point is often the degradation
after the first transfer:

```bash
for i in 1 2 3; do curl -sL -o /dev/null -w "$i: %{speed_download} B/s\n" \
  --max-time 20 "https://speed.cloudflare.com/__down?bytes=10000000"; done
```

Run it with the VPN off, then on. And confirm you are actually leaving through
your own server: if several VPN clients are running they compete for the default
route and the measurement goes into someone else's tunnel.

```bash
curl -s https://api.ipify.org
```

| What you see | Diagnosis | Fix |
|---|---|---|
| First transfer fast, then a plateau of a few KB/s | **flow** shaping | `xray_transport: xhttp` |
| Everything slow, but SSH (port 22) to the same server is fast | **address** shaping | `rotate-ip.yml` |
| Small responses instant, full-size pages hang until timeout | MTU mismatch | MSS clamping (below) |
| Slow without the VPN as well | the ISP link | nothing to do with the server |

The signature of flow shaping is a **plateau**: the slow figures agree almost
byte for byte (`7852 B/s` kept repeating here), whereas ordinary congestion
scatters. And it does not respond to changing the address: if the picture is
unchanged after a rotation, it is the traffic shape being targeted, not the IP.

**Always test against several sources** (Hetzner, OVH, CacheFly, Cloudflare),
otherwise the two are easy to confuse:

- fails **everywhere** - it is your flow;
- fails **on one** - it is that endpoint's limit, not your problem.

Public speedtest endpoints rate-limit frequent requests from one address, and
during a long debugging session you hit that limit quickly. Here
`speed.cloudflare.com` ended up returning 6 B/s while Hetzner over the same
tunnel served 11 MB/s. The tell is flat, near-identical figures while ordinary
browsing stays responsive.

---

## MSS clamping (required on Lightsail)

Lightsail gives the instance an MTU of 9001 (jumbo frames) while the path to the
internet is a normal 1500. The ICMP "fragmentation needed" replies are filtered
along the way, so Path MTU Discovery never converges and the host advertises
segments that cannot arrive.

The failure is quiet and misleading: connections open in milliseconds, TLS
completes, short responses arrive instantly - and full-size pages hang until
they time out. It looks like a slow server. It affects both VLESS and WireGuard,
because it is a property of the host's egress rather than of a protocol.

Fixed by a rule installed automatically (`roles/xray/tasks/mss_clamp.yml`):

```yaml
mss_clamp_value: 1400   # 0 disables clamping
```

The rule lives in a systemd unit named `mss-clamp` and survives reboots. To
check:

```bash
sudo iptables -t mangle -L POSTROUTING -n -v
```

---

## WireGuard / AmneziaWG

Peers are not described by hand - they come from the shared `users` roster, with
keys and addresses generated automatically and stored in SSM.

```yaml
wg_port: 43812                     # NOT 51820, see below
wg_server_address: 10.77.13.1/27   # .1 is the server, peers get .2 upward
wg_obfuscation: true               # AmneziaWG rather than plain WireGuard
```

### Three conditions without which data does not flow

Established experimentally. Each one on its own breaks data transfer completely,
and the symptom is identical in all three cases and leads away from the cause:
the handshake completes, the client reports "connected", counters on the server
grow - and not one byte of payload gets through.

**The port must not be 51820.** That is WireGuard's default and the most obvious
marker of the protocol. Client-to-server packets to it may be dropped by
intermediate equipment while the return direction passes freely. Obfuscation
does not help here: it disguises packet contents and sizes, not the port number
in the UDP header.

**The subnet must not be `10.10.x`.** Home routers frequently route all of
`10.0.0.0/8` to the LAN, so queries to the tunnel's DNS go to the router instead
of through the tunnel. Name resolution breaks while everything else works.

**`I1` is required** (AmneziaWG 2.0) - a decoy DNS query sent before the
handshake. Without it the start of the session reads as a tunnel being opened.
Generated automatically in `roles/ssm/tasks/wg_obfuscation.yml`.

The reference to compare against is any known-working AmneziaWG config: check
`Port`, `MTU`, `S1..S4`, `Jc/Jmin/Jmax`, `I1`. Diagnose by capturing on the
server (`tcpdump -ni awg0` and `-ni ens5 udp port <port>`), **not** by pinging
the tunnel gateway: that ping may go to the local network and give a false
positive.

**Why AmneziaWG.** Plain WireGuard has a fixed handshake signature that DPI
equipment identifies reliably. AmneziaWG adds junk packets and randomises the
message type headers, so the traffic no longer reads as WireGuard.

The parameters fall into two groups, and the distinction matters:

| Parameters | Requirement | Where they live |
|---|---|---|
| `S1`, `S2`, `H1`-`H4` | **must match** on the server and every client | SSM (identity) |
| `Jc`, `Jmin`, `Jmax` | may differ per peer | `roles/wireguard/defaults` |

So `S1/S2/H1-H4` are generated once and reused: otherwise every playbook run
would silently break every client. The generator honours the protocol
constraints: `S1,S2` in 15..150 with `S1+56 != S2` and `S2+56 != S1` (otherwise
the padded init and response packets end up the same size, which is itself a
signature), and `H1..H4` in 5..2147483647, all four distinct.

**Note:** AmneziaWG is needed on both ends - the client needs an application
with awg support. If some client cannot, set `wg_obfuscation: false` and the
stack falls back to plain WireGuard (`wg-quick@wg0`, `/etc/wireguard`).

Client configs are generated on the server under `{{ wg_config_dir }}`
(`/etc/amnezia/amneziawg/<name>.conf` when obfuscation is on).

### Kernel module

AmneziaWG is built through DKMS against a specific kernel version. The role
checks whether a module exists for the **running** kernel and rebuilds only when
it does not - that is, after a kernel upgrade, not on every run.

For the same reason it installs both the headers for the current kernel and the
flavour metapackage (`linux-headers-cloud-amd64` or similar). Without the
metapackage a kernel upgrade arrives without headers, DKMS cannot rebuild the
module, and the breakage surfaces only at the next reboot, with `awg-quick`
failing on `Unknown device type`.

---

## Project layout

```
berloga-vpn/
├── ansible.cfg              # inventory, roles_path, SSH settings
├── inventory/
│   ├── inventory.yml        # static groups (vps)
│   └── group_vars/all/      # 00-defaults.yml (in git) + 99-local.yml (not)
├── playbook/
│   ├── playbook.yml         # entry point
│   ├── rotate-ip.yml        # address rotation (stop/start + DNS)
│   └── prepare.yml          # (optional) variable preparation
└── roles/
    ├── ssm/                 # identity in AWS SSM (UUIDs, REALITY keys, WG key)
    ├── lightsail/           # instance creation and ports
    ├── route53/             # DNS A record
    ├── cloudflared/         # unbound with DNS-over-TLS upstream
    ├── dnsmasq/             # DNS inside the tunnel
    ├── wireguard/           # WG server and peer generation
    ├── xray/                # VLESS + REALITY / TLS + MSS clamping
    └── caddy/               # fallback site
```

---

## REALITY vs TLS

`xray_reality` and `xray_tls` are **mutually exclusive** - the playbook fails if
both are true.

- **REALITY** (default) needs no domain or certificate of its own; it borrows
  another site's TLS handshake.
- **TLS** is classic VLESS-over-TLS with a Let's Encrypt certificate (Certbot,
  standalone). It requires a domain pointing at the server and port 80 open for
  ACME.

---

## Notes

- The instance blueprint is **Debian 12**, SSH user `admin`.
- BBR may require a reboot; the role performs it when needed.
- Do not commit secrets: their source of truth is SSM (see above).
