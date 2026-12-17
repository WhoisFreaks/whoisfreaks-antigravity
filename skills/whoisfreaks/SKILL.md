---
name: whoisfreaks
description: >-
  Picks the right WhoisFreaks tool for a domain, DNS, IP, ASN or SSL question
  and keeps credit use low. Use when the user asks who owns a domain or IP,
  about WHOIS or DNS history, subdomains, certificates, lookalike domains,
  domain or IP reputation, domain availability, or signup fraud.
---

The `whoisfreaks` MCP server in this plugin has 28 read-only tools. Most calls
use credits from the user's WhoisFreaks API key, so pick the one tool that
answers the question and fetch only the pages you need.

## Pick the right tool

- Who owns a domain now, its registrar or expiry: `liveWhoisLookup`. Past owners: `whoisHistory`.
- Every domain of an email, owner name, company or keyword: `reverseWhoisLookup`.
- Who an IP address belongs to: `ipWhoisLookup`. The network behind an AS number: `asnWhoisLookup`.
- Current DNS records: `dnsLookup`. Past records: `dnsHistory`. Domains that point to an IP, mail server or nameserver: `reverseDnsLookup`.
- Where an IP is and its ISP: `ipGeolocation`. VPN, proxy, Tor, bot or attacker signals: `ipSecurity`.
- Can a name be registered: `domainAvailability`; many names or extensions: `bulkDomainAvailability`.
- Known subdomains of a domain: `subdomainLookup`. Lookalike domains of a brand: `domainDiscovery`. Lookalike subdomains on other domains: `subdomainTyposquatting`.
- Is a domain risky: `domainReputation`. Its certificate: `sslLookup`.
- Emails and phone numbers a website publishes: `contactDetails`. Is a signup likely fake: `signupFraudCheck`.
- A day's newly registered or dropped domains: `newlyRegisteredDomains`, `droppedDomains`. These need a data subscription; check available dates with `databaseFileStatus` or `snapshotStatus`.
- For two or more domains or IPs, use the `bulk...` tool (up to 100 items per call) instead of repeated single calls.

Pass bare domains (`example.com`), not URLs.

## Credits

- `apiKeyUsage`, `databaseFileStatus` and `snapshotStatus` cost nothing.
- Other tools cost the same credits as the WhoisFreaks API; bulk tools cost credits for each item. Exact prices: https://whoisfreaks.com/documentation/credit-usage
- Before a large job, such as a bulk list or many result pages, run `apiKeyUsage` and tell the user what is left. Ask before fetching more than a few pages.

## When a call fails

- Not signed in, or the sign-in expired: ask the user to turn the plugin off and on again under Customizations > Installed in the Antigravity App, or with `/plugin` in the Antigravity CLI, and sign in in the browser. Never ask for a password or API key in chat.
- "Your WhoisFreaks account has no active API key" or "can't run lookups right now": ask the user to check the account at https://billing.whoisfreaks.com.
- Key refused, or plan or credits used up: run `apiKeyUsage` and show the user what is left.
- "No data found" or "Not supported": the domain, IP or extension has no data; check the input before retrying.
