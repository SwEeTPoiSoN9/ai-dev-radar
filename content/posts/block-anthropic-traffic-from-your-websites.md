---
title: "Block Anthropic Traffic: Inside the Robotic Open Source Firewall"
date: 2026-12-20T16:27:11Z
slug: "block-anthropic-traffic-from-your-websites"
description: "Stop aggressive ClaudeBot scrapers. Learn how LEXUGE/robotic blocks Anthropic crawler traffic using automated L4 and L7 firewall configurations."
tags: ["AI", "Open Source", "Developer Tools", "Web Performance", "Sysadmin"]
draft: false
---

AI companies routinely scrape the open web to refresh foundation models, but the operational cost disproportionately lands on independent site owners and infrastructure teams. Over the past year, Anthropic’s crawler—primarily identified via the `ClaudeBot` and `anthropic-ai` user-agents—has faced criticism across developer forums for aggressive request frequencies, unthrottled concurrency, and sporadic disregard for standard `robots.txt` crawl delays.

The open-source project **robotic** (maintained by LEXUGE on GitHub) hit community radars with hundreds of stars and passionate debate. Rather than relying on the honor-system model of `robots.txt`, `robotic` provides automated, infrastructure-level defenses. It aggregates Anthropic’s published and discovered IP prefixes, ASN registrations, and user-agent signatures into production-ready firewall rules, reverse-proxy definitions, and edge scripts. 

For site operators experiencing degraded server response times or spikes in bandwidth billing due to Claude's crawling infrastructure, this tool represents a shift toward hard-line traffic mitigation at Layer 4 and Layer 7.

---

## Key Technical Features & Architecture

`robotic` treats AI scrapers as unauthorized vulnerability scanners or unmetered scrapers rather than courteous web spiders. The engine focuses on determinism, zero runtime overhead, and low maintenance.

```
       [Anthropic Crawler / ClaudeBot]
                      │
                      ▼
   ┌─────────────────────────────────────┐
   │       Layer 4: Network Filter       │
   │   (ipset / nftables / BGP Nullroute)│──► Match IP in CIDR? ──► DROP
   └─────────────────────────────────────┘
                      │ Pass
                      ▼
   ┌─────────────────────────────────────┐
   │     Layer 7: Edge / Reverse Proxy   │
   │     (Cloudflare WAF / Nginx / Caddy)│──► Match User-Agent? ──► 403 Forbidden
   └─────────────────────────────────────┘
                      │ Pass
                      ▼
   ┌─────────────────────────────────────┐
   │          Origin Web Server          │
   └─────────────────────────────────────┘
```

### 1. Dual-Stack Crawler Discovery
Anthropic operations run primarily through rented cloud IP space (largely Amazon Web Services and Google Cloud Platform) alongside dedicated Autonomous System Numbers (ASNs). `robotic` collects and normalizes these ranges through two distinct pipelines:
* **Declared CIDRs:** Pulls structured IP data feeds directly published by Anthropic’s engineering endpoints.
* **Empirical Observation:** Cross-references access log telemetries and BGP announcements matching ASNs tied directly to Anthropic-controlled infrastructure.

### 2. Multi-Target Rule Generation
Rather than shipping as a standalone daemon that consumes server memory, `robotic` is a compiler. It parses upstream source data and emits platform-native rule sets for:
* **Edge Providers:** Cloudflare Firewall Rules / WAF Expression Language.
* **Web Servers & Reverse Proxies:** Nginx configuration snippets, Caddy matchers, HAProxy ACLs, and Apache `.htaccess` directives.
* **Kernel Firewalls:** Linux `iptables`, `ipset`, and `nftables` configurations for packet-level dropping before the TCP handshake completes.

### 3. Layer 4 vs. Layer 7 Enforcement
The architecture allows operators to pick their enforcement layer:
* **L7 Filtering (User-Agent & Header Inspection):** Blocks requests carrying `User-Agent: ClaudeBot`, `anthropic-ai`, or `Claude-Web`. This catches scrapers running from dynamic or non-declared residential/commercial proxy pools.
* **L4 Filtering (Network Dropping):** Discards packets from Anthropic’s verified CIDR blocks. This prevents CPU exhaustion from TLS handshakes and cuts bandwidth utilization to zero when scrapers attempt to spoof standard browser User-Agents.

---

## Comparison: Mitigating AI Crawlers

Site administrators have several options for preventing unauthenticated model training on their content. Here is how `robotic` compares to standard solutions.

| Approach / Tool | Ease of Use | Performance Overhead | Pricing / License | Best Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **`LEXUGE/robotic`** | Moderate; requires compiling or pulling daily rules into configs. | **Near zero.** Drops at L4 kernel level or L7 edge before origin hits. | Free (Open Source, MIT) | Independent operators and sysadmins wanting total control without SaaS lock-in. |
| **Standard `robots.txt`** | Trivial; drop a text file in web root. | **Negative impact.** Consumes server resources parsing and serving the file. | Free (Web standard) | Well-behaved search engines (Google, Bing) that consistently respect rate limits. |
| **Cloudflare Bot Management** | High; single toggle in enterprise dashboard. | **Zero on origin.** Filtered entirely inside Cloudflare’s CDN fabric. | Free tier basic / Paid ($$$) for Enterprise behavioral analysis | Large enterprises already routed through Cloudflare wanting hands-off protection. |

---

## Practical Implementation: Blocking Anthropic

Integrating `robotic` into your deployment pipeline can be achieved directly at the reverse proxy or at the system firewall. Below are the two most common integration patterns.

### Option A: Kernel-Level Drop with `nftables` (Layer 4)

Dropping traffic at Layer 4 prevents your web server from ever allocating memory or CPU to negotiate TLS handshakes with Anthropic's IP blocks.

1. Fetch the compiled Anthropic IPv4 list from the project repository:
   ```bash
   curl -sSL https://raw.githubusercontent.com/LEXUGE/robotic/main/dist/anthropic_ipv4.txt -o /etc/nftables.d/anthropic_ips.txt
   ```

2. Add a set and drop rule to your `/etc/nftables.conf`:
   ```nftables
   table inet filter {
       set anthropic_blocked {
           type ipv4_addr
           flags interval
           elements = {
               # Include the compiled file output here
               160.79.104.0/23,
               // ... other prefixes
           }
       }

       chain input {
           type filter hook input priority 0; policy accept;
           ip saddr @anthropic_blocked counter drop
       }
   }
   ```

3. Reload your firewall:
   ```bash
   sudo nft -f /etc/nftables.conf
   ```

### Option B: Reverse Proxy Enforcement via Nginx (Layer 7)

If your application sits behind Nginx and you cannot alter host-level firewall tables (e.g., inside shared Docker containers), use an Nginx map to evaluate both User-Agents and IP subnets.

1. In the `http` block of `nginx.conf`, define your match criteria:
   ```nginx
   # Check User-Agent
   map $http_user_agent $anthropic_agent {
       default 0;
       ~*ClaudeBot        1;
       ~*anthropic-ai     1;
       ~*Claude-Web       1;
   }

   # Check IP against Anthropic ranges
   geo $anthropic_ip {
       default 0;
       160.79.104.0/23 1;
       # Add additional CIDRs generated by robotic
   }
   ```

2. Inside your `server` block, evaluate the flags:
   ```nginx
   server {
       listen 443 ssl http2;
       server_name example.com;

       if ($anthropic_agent) {
           return 403 "Forbidden: Scraping blocked.";
       }

       if ($anthropic_ip) {
           return 403 "Forbidden: Anthropic network prefix blocked.";
       }

       location / {
           try_files $uri $uri/ /index.php?$args;
       }
   }
   ```

### Option C: Cloudflare WAF Expression

If you use Cloudflare, paste the compiled expression into a custom WAF rule set to **Block**:

```text
(http.user_agent contains "ClaudeBot") or 
(http.user_agent contains "anthropic-ai") or 
(ip.geoip.asnum eq 394536)
```

---

## Limitations and Trade-offs

While `robotic` provides immediate relief from automated crawl storms, implementing it introduces several trade-offs that system architects must consider.

### 1. The Proxy Evasion Vector
Anthropic, like other large AI labs, can outsource retrieval-augmented generation (RAG) fetching or training set scrapes to third-party distributed proxy networks (e.g., Bright Data, Oxylabs). If an Anthropic worker routes through residential IPs while stripping `ClaudeBot` from the headers, static IP lists and User-Agent filters will fail to detect them. Mitigating this vector requires behavioral analysis or cryptographic client puzzles (e.g., Cloudflare Turnstile, CAPTCHA).

### 2. Upstream IP Churn and Maintenance
AI infrastructure shifts rapidly. As Anthropic spins up new clusters on AWS, GCP, or Oracle Cloud Infrastructure, blocking rules will drift. If you hardcode CIDR lists without setting up an automated cron task or CI/CD pipeline to refresh your rules weekly, new scraping ranges will bypass your defenses.

### 3. Shared Cloud Collateral Damage
Anthropic often deploys egress nodes within multi-tenant public cloud networks. If a blocking rule is too wide (such as naively blocking whole AWS `/16` blocks instead of specific `/23` or `/24` subnets belonging strictly to Anthropic's assigned prefix), you risk dropping valid user traffic, third-party webhooks, or API requests originating from legitimate apps hosted on the same cloud platform.

---

## Frequently Asked Questions

### Does robots.txt prevent Anthropic from crawling my site?
In theory, yes. Anthropic states that ClaudeBot respects standard `robots.txt` disallow directives. In practice, webmasters frequently report that `robots.txt` updates take days or weeks to propagate across Anthropic’s distributed caches. Furthermore, user-directed features—such as Claude retrieving URLs dynamically entered into chat prompts—may ignore standard crawling exclusions entirely.

### Will blocking Anthropic IPs impact my site's search engine rankings?
No. Anthropic is an artificial intelligence research company; it does not operate a consumer search engine index like Google or Bing. Blocking `ClaudeBot` or Anthropic IP ranges stops training-data ingestion and real-time retrieval actions, but it has zero impact on your PageRank, Google Search Console indexing, or general web search visibility.

### How often do the IP addresses and rules need to be updated?
Anthropic modifies its public egress points occasionally, but major subnet additions happen monthly or quarterly as infrastructure expands. Running an automated daily or weekly cron job to pull the latest rules generated by `robotic` ensures your L4 and L7 protections match their active fleet without causing administrative overhead.

## Related Technical Guides
- [Muse Glimmer 1.5](/posts/muse-glimmer-1-5/)
- [UWS Woman Still Lives with 2 Turtles She Saved from Soup in 1975](/posts/uws-woman-still-lives-with-2-turtles-she-saved-from-soup-in-1975/)
- [What code looks like when you're blind](/posts/what-code-looks-like-when-you-re-blind/)
- [TypeScript's new Content Mapper API is a big deal](/posts/typescript-s-new-content-mapper-api-is-a-big-deal/)
