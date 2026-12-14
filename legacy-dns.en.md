# Legacy snapshot — DNS

Source: https://protocolexplorer.vercel.app/dns/
Retrieved through the URL-reading channel on 2026-12-13 after Playwright returned ERR_CONNECTION_CLOSED.
Formatting below preserves the returned readable text, not the DOM.

How DNS Resolution Works | Protocol Explorer

DNS — ACTIVE
Domain Name System

Resolve a domain through recursive and authoritative servers. Read query IDs, question names, record types, referrals and cache lifetimes.

Layer Application (Layer 7)
Default port 53
Transport UDP / TCP
Data format Queries, records and referrals
Defined in RFC 1034, RFC 1035

PACKET FLOW

| No. | Time | Source | Destination | Protocol | Info | Size |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 0.000s | 192.168.1.10 | 8.8.8.8 | DNS | Recursive A query | 75 B |
| 2 | 0.024s | 8.8.8.8 | 198.41.0.4 | DNS | Query root · iterative lookup | 75 B |
| 3 | 0.048s | 198.41.0.4 | 8.8.8.8 | DNS | Referral · com NS ns.com + glue | 120 B |
| 4 | 0.072s | 8.8.8.8 | 192.5.6.30 | DNS | Query .com server | 75 B |
| 5 | 0.096s | 192.5.6.30 | 8.8.8.8 | DNS | Referral · example.com NS ns.example.com + glue | 144 B |
| 6 | 0.120s | 8.8.8.8 | 198.51.100.53 | DNS | Query authoritative server | 75 B |
| 7 | 0.144s | 198.51.100.53 | 8.8.8.8 | DNS | Authoritative A answer | 91 B |
| 8 | 0.168s | 8.8.8.8 | 192.168.1.10 | DNS | Cached A answer · TTL 60 | 91 B |

Understanding DNS

1. Ask the recursive resolver: the client sends an A question for IPv4. AAAA asks for IPv6; MX and TXT request other record types.
2. Follow the root referral: on a cache miss, the resolver asks a root server. The root returns a referral toward the responsible top-level domain, not the final website address.
3. Ask the TLD servers: the top-level domain points to the domain’s authoritative name servers. Glue addresses can help reach those servers.
4. Receive the authoritative answer: the authoritative server returns the requested record or a negative answer. The resolver caches according to DNS TTL rules.
5. Reuse the cache: a later lookup may be answered locally until the TTL expires. TCP is supported too; DNS is not restricted to UDP.

The lesson uses synthetic documentation addresses and a scripted teaching sequence.
