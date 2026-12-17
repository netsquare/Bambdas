# IP 2 Domain Lookup - Burp Suite Custom Action (Bambda Script)
![Version](https://img.shields.io/badge/version-1.0-blue) ![Burp Suite](https://img.shields.io/badge/Burp_Suite-Bambda-FF6633)

## 📌 Overview
**IP 2 Domain Lookup** is a Burp Suite Repeater custom action that discovers hostnames and co-hosted domains associated with a target IP address. When testing raw IP targets in Repeater, it combines passive response inspection, active TLS certificate extraction, Reverse DNS (PTR), and Reverse IP lookups(HackerTarget) to quickly map an IP to its underlying domains.

This is highly useful for penetration testers conducting reconnaissance, discovering virtual hosts (vHosts), or identifying canonical domain names behind raw IP endpoints.

## 📖 Table of Contents
- [Features](#-features)
- [Lookup Sources](#-lookup-sources)
- [Notes](#-notes)
- [Configuration (Optional)](#-configuration-optional)
- [Troubleshooting](#-troubleshooting)
- [Usage](#-usage)
- [Example](#-example)

## ⚙️ Features
- 🔍 **Multi-Source Domain Discovery:** Queries 4 distinct sources in sequence and reports results per source so you can immediately see which technique returned which domains.
- 🎯 **Strict IP Target Validation:** Validates IPv4 and IPv6 addresses before running lookups and safely aborts if the Repeater target is already a hostname. Also, IPv4-mapped IPv6 addresses (e.g., `::ffff:1.1.1.1`) are automatically normalized to IPv4.
- ⚡ **Passive Response Header Inspection:** Inspects in-memory HTTP response headers (`Location`, `Set-Cookie` `Domain=`, and `Access-Control-Allow-Origin`) for associated domains while filtering out wildcards, relative paths, same-IP redirects, and IP-to-IP redirects.
- 🔐 **SSL/TLS Certificate Inspection:** Connects directly to HTTPS targets to extract both the **Common Name (CN)** and all **DNS Subject Alternative Names (SANs)**, using a trust-all context to handle self-signed or expired certificates seamlessly. Certificate inspection is for hostname discovery only; certificate trust and hostname validity are not verified.
- 🌐 **IPv4 & IPv6 Reverse DNS:** Automatically constructs `.in-addr.arpa` and `.ip6.arpa` queries for both IPv4 and IPv6 targets.
- 🛡️ **Private, Internal & Special-Use IP Protection:** Automatically detects non-public IPv4 and IPv6 ranges (RFC 1918, Loopback, Link-Local, Multicast, CGNAT `100.64.0.0/10`, `0.0.0.0/8`, TEST-NETs, Benchmarking, Reserved/Broadcast, all non-Global-Unicast IPv6 addresses outside `2000::/3`, IPv6 Documentation `2001:db8::/32` & `3fff::/20`, and IPv6 Benchmarking `2001:2::/48`) and aborts external API lookups (Sources 3 & 4) so internal or reserved IPs are never leaked to third-party services. Response inspection and direct TLS certificate inspection are still performed.
- 📊 **HackerTarget Quota & Rate-Limit Handling:** Supports both Free Tier (subject to daily quota and per-response result caps) and Paid API keys (higher quotas and expanded result access, depending on the subscription), parsing `x-api-quota`, `x-api-count`, and `x-api-boost` headers to track remaining daily usage while gracefully handling quota exhaustion and HTTP `429` responses when HackerTarget's rate limit is exceeded (documented limit: 2 requests/second).
- ⏱️ **Fail-Safe Timeouts & Error Handling:** Enforces **10-second** connection and read timeouts for network operations and isolates CN parsing errors so a malformed Subject DN never prevents SAN extraction.
- 🧾 **Structured Console Output:** Prints clean, numbered, status-prefixed (`[+]`, `[-]`, `[i]`, `[!]`, `[X]`) logs directly to the Repeater Custom Action output pane.

## 🧩 Lookup Sources
| # | Source | Method | IPv4 | IPv6 | Private IP | Notes |
|---|---|---|---|---|---|---|
| **[1/4]** | **Passive Response Headers** | Passive (In-Memory) | ✅ | ✅ | ✅ | Requires an existing response containing a `Location`, `Set-Cookie` (`Domain=`), or `Access-Control-Allow-Origin` header pointing to a domain. |
| **[2/4]** | **SSL/TLS Certificate (CN / SAN)** | Active (TLS Handshake Only) | ✅ | ✅ | ✅ | Runs only on HTTPS targets; performs the TLS handshake without sending an HTTP request. Skipped for plain HTTP. |
| **[3/4]** | **Reverse DNS (PTR)** | External (Google / Cloudflare DoH) | ✅ | ✅ | ❌ | Queries `https://dns.google/resolve` for PTR records, with automatic fallback to `https://cloudflare-dns.com/dns-query` on network/HTTP errors, `SERVFAIL`, or `REFUSED`. Skipped for private IPs. |
| **[4/4]** | **Reverse IP Lookup** | External (HackerTarget) | ✅ | ❌ | ❌ | Queries `https://api.hackertarget.com/reverseiplookup/`. IPv4 only; skipped for private IPs. |

## 📝 Notes
- **Third-Party Services:** External lookups (Sources 3 & 4) send public target IPs to Google Public DNS, Cloudflare Public DNS, and HackerTarget, and are subject to their respective privacy policies and terms of service.
- **Network & Proxy Behavior:** Sources 2, 3, and 4 use Java HTTPS connections (`HttpsURLConnection` / `HttpURLConnection`), which honor OS/JVM proxy settings but bypass Burp Suite's internal Upstream Proxy and SOCKS Proxy settings.
- **TLS Inspection Scope:** Source 2 completes only the TCP + TLS handshake to read the peer certificate without transmitting an HTTP request; certificate trust and hostname verification are disabled strictly for domain discovery.

## 🔑 Configuration (Optional)
HackerTarget lookup works without an API key. The script uses the Free Tier when no key is configured. If you have a HackerTarget API key, configure it using either method below:

### 1. Environment Variable (Recommended)
Set the `HACKERTARGET_API_KEY` environment variable before launching Burp Suite. Restart Burp Suite after setting the variable so the process can read the updated environment.

### 2. Inline Script Variable
Alternatively, add your API key directly to the `apiKey` fallback value in the Bambda script. Find this existing line:
   ```java
   String apiKey = java.util.Objects.requireNonNullElse(System.getenv("HACKERTARGET_API_KEY"), "").trim();
   ```
Replace the empty string (`""`) with your key:
   ```java
   String apiKey = java.util.Objects.requireNonNullElse(System.getenv("HACKERTARGET_API_KEY"), "YOUR_API_KEY_HERE").trim();
   ```
*(Note: The inline fallback is only used when the `HACKERTARGET_API_KEY` environment variable is unset; if it is explicitly set to an empty string, unset it before using an inline key.)*

**Security note:** An inline key is stored in the Bambda script. Do not share or publish the script while it contains your key. The API key affects HackerTarget authentication and quota; it does not change the behavior of the other lookup sources.

## 🐛 Troubleshooting
| Issue | Solution |
|---|---|
| `Target is a hostname (<host>), not an IP address. Aborting.` | The Repeater target must be an IP address. Verify the Target host/IP in the Repeater target editor. |
| `TLS Timeout (<reason>): Target did not respond within 10s.` | The target port may be firewalled, slow, or not speaking TLS. Transient `Connect timed out` errors can also occur when a WAF throttles a new connection immediately after clicking **Send** in Repeater—wait a few seconds and retry. |
| `Skipped: No response received yet.` | Send the request in Repeater first so Burp has an HTTP response in memory for Source 1 to inspect. |
| `Network Error: Cannot reach Google DoH / Cloudflare DoH / api.hackertarget.com` | Check your internet connection or verify that outbound HTTPS to `dns.google`, `cloudflare-dns.com`, and `api.hackertarget.com` is not blocked. Retry. |
| `Daily API quota exceeded` | Wait for HackerTarget's daily quota reset or configure a paid `HACKERTARGET_API_KEY`. |
| `Rate limit hit (HTTP 429)` | Wait a second and retry (HackerTarget allows max 2 requests/second). |
| `TLS Handshake Failed: ... handshake_failure` | Common on CDNs/reverse proxies that require Server Name Indication (SNI) and reject raw-IP TLS handshakes. Rely on Sources 1, 3, and 4 for these targets. |

## 🚀 Usage
1. Clone or download this repository.
2. Open **Burp Suite**.
3. Navigate to **Extensions → Bambda Library**.
4. Click **Import** and select the Bambda script file: **IP2DomainLookup.bambda**.
5. Open the **Repeater** tab with a request targeting an IP address (e.g., `1.1.1.1:443`).
6. Open **Custom Actions**.
7. Click **Load** and select: **IP 2 Domain Lookup**.
8. **Run** the custom action.
9. View the discovered domains per source in the Custom Action output console.

## 🧪 Example
> Output is illustrative; actual results and result counts depend on the target and HackerTarget's service limits.
### Console Output
- All sources returning results (HTTPS IPv4 target).
```text
----- IP 2 Domain Lookup Started -----
[i] Target: 1.1.1.1:443 (HTTPS)

[1/4] Passive Response Headers
[+] Found 1 domain(s):
  - one.one.one.one (Location)

[2/4] SSL/TLS Certificate (CN / SAN)
[+] Found 3 domain(s):
  - cloudflare-dns.com
  - *.cloudflare-dns.com
  - one.one.one.one

[3/4] Reverse DNS (PTR)
[i] Resolver: Google DoH
[+] Found 1 domain(s):
  - one.one.one.one

[4/4] Reverse IP (HackerTarget)
[i] Auth: Free Tier (No API Key) | Quota: 1/21 used (20 remaining today)
[+] Found 500 domain(s):
  - 0.000000000000000.invox.ipv64.de
  - 0.00000000000000000000000000000000.invox.ipv64.de
  - 0.00000000000000000000000000000000000.invox.ipv64.de
  - 0.000000000000000000000000000000000000000000.1.invox.ipv64.de
  ...
  ...
  - 1000.invox.ipv64.de
  - 1000.obitrani.ipv64.net
  - 10000.invox.ipv64.de
  - 100000.invox.ipv64.de

----- IP 2 Domain Lookup Finished -----
```
- No HTTP service or target is available on the selected request.
```text
----- IP 2 Domain Lookup Started -----
[X] No HTTP service/target found on this request.
----- IP 2 Domain Lookup Finished -----
```
- An HTTP target where TLS is skipped.
```text
----- IP 2 Domain Lookup Started -----
[i] Target: 1.1.1.1:80 (HTTP)

[1/4] Passive Response Headers
[-] No domains found in response headers (Location, Set-Cookie, ACAO).

[2/4] SSL/TLS Certificate (CN / SAN)
[-] Skipped: Request is HTTP, not HTTPS.

[3/4] Reverse DNS (PTR)
[i] Resolver: Google DoH
[+] Found 1 domain(s):
  - one.one.one.one

[4/4] Reverse IP (HackerTarget)
[i] Auth: Free Tier (No API Key) | Quota: 2/21 used (19 remaining today)
[+] Found 500 domain(s):
  - 0.000000000000000.invox.ipv64.de
  - 0.00000000000000000000000000000000.invox.ipv64.de
  - 0.00000000000000000000000000000000000.invox.ipv64.de
  - 0.000000000000000000000000000000000000000000.1.invox.ipv64.de
  ...
  ...
  - 1000.invox.ipv64.de
  - 1000.obitrani.ipv64.net
  - 10000.invox.ipv64.de
  - 100000.invox.ipv64.de

----- IP 2 Domain Lookup Finished -----
```
- A private IP where external lookups are skipped.
```text
----- IP 2 Domain Lookup Started -----
[i] Target: 127.0.0.1:443 (HTTPS)

[1/4] Passive Response Headers
[-] No domains found in response headers (Location, Set-Cookie, ACAO).

[2/4] SSL/TLS Certificate (CN / SAN)
[X] TLS connection refused/unreachable: Connection refused (connect failed)

[!] Private/Internal IP detected (127.0.0.1). Aborting external lookups.
----- IP 2 Domain Lookup Finished -----
```
- An IPv6 target where TLS handshake fails, PTR returns NXDOMAIN, and HackerTarget lookup is skipped.
```text
----- IP 2 Domain Lookup Started -----
[i] Target: [2606:4700:10::ac42:93f3]:443 (HTTPS)

[1/4] Passive Response Headers
[-] No domains found in response headers (Location, Set-Cookie, ACAO).

[2/4] SSL/TLS Certificate (CN / SAN)
[X] TLS Handshake Failed: (handshake_failure) Received fatal alert: handshake_failure

[3/4] Reverse DNS (PTR)
[i] Resolver: Google DoH
[-] No PTR record found (NXDOMAIN).

[4/4] Reverse IP (HackerTarget)
[-] Skipped: HackerTarget reverse-IP lookup requires an IPv4 address.
----- IP 2 Domain Lookup Finished -----
```

## 🤝 Contributing
Suggestions for improvements or bug fixes are welcome. Please submit pull requests or open issues on the GitHub repository.

## ⚖️ Disclaimer
This script is designed strictly for educational purposes and authorized penetration testing. The author(s) are not responsible for any misuse, damage, or unauthorized access caused by utilizing this script against systems you do not have explicit permission to test.

## 👤 Author
Nikunj Sapara — [github.com/nikunjsapara](https://github.com/nikunjsapara/)
