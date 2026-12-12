# Tracking a Candidate 13-Domain Sneaky 2FA Infrastructure Grouping Using Free-Tier OSINT and Microsoft 365 DNS Pivots

*A candidate infrastructure grouping of Sneaky 2FA-consistent domains, mapped from a published kit fingerprint with urlscan.io, RDAP, DNS and crt.sh, with confidence ratings and stated limits.*

*Itamar Hällström · Tracepoint 2026-12-12*

## BLUF

Public scans identify 12 domains with entry pages consistent with Sneaky 2FA. A thirteenth domain, `hiexercadiafl[.]com`, is associated through a shared IP and an identical `mscid=` TXT value. Registry and DNS checks confirm common registration and DNS characteristics and three shared-token pairs. These findings support a candidate infrastructure grouping; they do not establish a single operator, a distinct kit fork, persistent shared tenants or confirmed BEC targeting.

I started from the kit's published fingerprint and used free-tier, passive sources: urlscan.io, RDAP, public DNS and crt.sh. I read existing public scan records and public registry, DNS and certificate data. I did not submit new scans or connect to any of the suspected phishing hosts.

| Judgment | Confidence | Basis |
|---|---|---|
| Entry pages are consistent with Sneaky 2FA; the precise variant is undetermined | Moderate-high | `/WExOGNhYS0/?submission_uuid=` entry path, Cloudflare Turnstile gate and rotating "Verify/Confirm" titles. ANY.RUN's Sneaky 2FA page has listed several of these domains. The successful urlscan landing-page records reviewed stopped at a Cloudflare Turnstile gate; the downstream credential-relay stage was not inspected. |
| The 13 domains share registration and DNS characteristics, and include three shared-token pairs | High (observed) | RDAP and DNS data: registrar Wild West Domains, Microsoft `bdm.microsoftonline.com` nameservers, 2026 registrations, no DMARC record across the 12 domains that resolve, three pairs with an identical `mscid=` TXT value. |
| The 13 domains are a candidate infrastructure grouping | Moderate | The three shared-token pairs are stronger links than the set as a whole. A shared registrar, DNS provider, PhaaS path and missing DMARC are not independent proof of common control. |
| A single operator, a distinct kit fork, persistent shared tenants, or confirmed BEC targeting | Not established | Each is a hypothesis that needs lure emails, victim telemetry, historical DNS or tenant evidence. Sneaky 2FA is sold as a service, so multiple customers could produce similar infrastructure. |
| A named threat actor | None found | I found no public attribution as of 2026-12-12. |

Limits: I did not inspect the downstream credential-relay stage, so I have not seen the backend. I have no lure emails, no sign-in logs, and no commercial or historical passive DNS.

## Methodology: Flipping the Hunt

My first seed, a Microsoft-themed login page I picked by hand from urlscan, turned out to be unattributed commodity infrastructure with no link to a named kit. A published kit fingerprint gives a way to tie hosts to a named family, so I switched direction: start from the fingerprint and hunt forward for matching hosts.

Three public sources define the fingerprint. Sekoia (published 2025-01-16) documents the kit, its Turnstile gate and the rotating "Confirm your identity/credentials/information" titles, and describes a short entry stage before long `/index` and `/verify` paths: https://www.sekoia.com/blog/sneaky-2fa-exposing-a-new-aitm-phishing-as-a-service. Push Security (first published 2026-08-27, updated 2026-11-30) says the family has evolved and forked since late 2024 and that its URL paths keep changing: https://pushsecurity.com/threat-intelligence/sneaky-2fa. ANY.RUN's tracker lists domains, IPs and URLs for the kit, including the short `wexognhys0?submission_uuid=` entry path: https://any.run/malware-trends/sneaky2fa/.

Two urlscan.io queries find matches (the first is also at https://urlscan.io/search/#page.url%3A%22WExOGNhYS0%22):

```text
page.url:"WExOGNhYS0" AND date:>now-120d
page.url:"submission_uuid" AND date:>now-30d
```

Observed behavior in my unauthenticated session: urlscan's public search returned a 30-day window. The page showed a "Limited search history" banner inviting a sign-in or free account to search beyond 30 days, and the unauthenticated API response returned `search_date_limit_days: 30`. That is the limit I observed in my session, not a universal free-account limit (urlscan documents the field at https://docs.urlscan.io/apis/urlscan-openapi/search). Results below are as of 2026-12-12 08:04 UTC and will drift.

![urlscan.io search results for page.url WExOGNhYS0, cropped to the top 25 of 42 results and annotated with the query, the 30-day banner, the result count and three rows sharing the kit path](assets/01-urlscan-cluster-search-annotated.png)

*Screenshot 1 (annotated; cropped to the top 25 of 42 results). urlscan.io search page.url:"WExOGNhYS0" AND date:>now-120d returned 42 scans across 25 hostnames (2026-11-12 to 2026-12-12) in an unauthenticated session limited to a 30-day window. Marked: (1) the query, (2) the 30-day search-history banner, (3) the result count, (4) the olsongruopltds, intalycare and tradelelectric rows sharing the /WExOGNhYS0/ path, and (5) amber shading on other grouped-domain rows. 12 of the 13 grouped domains appear in the full 42-result set; the other hosts were not assessed. Captured 2026-12-12 08:04 UTC (urlscan footer: page generated 08:04:06 UTC).*

Most successful landing-page scans in the grouping share one shape: a redirect from `/WExOGNhYS0` to `/WExOGNhYS0/`, a Cloudflare Turnstile iframe, a rotating title, and an aggregate page weight of about 2.24 MB (about 960 KB transferred). The exceptions are `rfccrop[.]com` (about 323 KB), `hiexercadiafl[.]com` (a 403 at its root, no landing page) and the two scans that arrived through a redirect chain (about 2.16 MB). urlscan labelled the pages as targeting Microsoft (Consumer).

![urlscan.io summary of tradelelectric.com on 45.61.178.243, AS14956, annotated with the kit path, scan-time IP/ASN row, certificate, Cloudflare Turnstile inset and page title](assets/02-urlscan-tradelelectric-summary-annotated.png)

*Screenshot 2 (annotated). tradelelectric[.]com, scanned 2026-12-09 21:47 UTC. Marked: (1) submitted and effective URLs with the /WExOGNhYS0/?submission_uuid= path, (2) the scan-time IP/ASN row from urlscan's IP/ASNs table (45[.]61[.]178[.]243, AS14956 ROUTERHOSTING), (3) the Let's Encrypt YE1 certificate issued 2026-11-24, (4) a zoomed inset of the Cloudflare Turnstile widget from urlscan's full-resolution scan screenshot, showing a German-language "Überprüfung fehlgeschlagen" (verification failed) state, and (5) the page title "Verify your credentials". The "Current DNS A record" line under Live information reflects the page at capture time, not the scan. Captured 2026-12-12 08:04 UTC (urlscan footer: page generated 08:04:25 UTC).*

## The Candidate 13-Domain Grouping and a Revised First Hypothesis

My first read was that the operator was abusing compromised older sites. Current RDAP records date all 13 registrations to 2026, which does not fit long-held legitimate sites. A registration date does not identify the registrant's intent, though, and a lapsed domain that was re-registered would also show a new date. I therefore assess attacker registration as likely, based on the combined evidence: lookalike names, the kit path, and shared DNS and hosting patterns. It is not proven by RDAP alone. The registrations fall into three waves: five domains within 12 days (2026-06-18 to 06-29), four between 2026-08-19 and 09-22, and four between 2026-11-01 and 11-22.

| Domain | Registered (RDAP) | Successful kit-path scans, 2026 UTC (count) | Scan IP · ASN | Cert at scan (issued) |
|---|---|---|---|---|
| `aspoolco[.]com` | 2026-06-18 | 11-20 12:09 (1) | 144.172.93.187 · AS14956 | YE1 · 11-11 |
| `olsongruopltds[.]com` | 2026-06-21 | 12-08 21:44 (1, via Azure Blob lure) | 172.86.85.144 · AS14956 | YE2 · 12-07 |
| `spectrummxray[.]com` | 2026-06-21 | 12-03 11:56-11:57 (2) | 45.61.170.109 · AS14956 | YE2 · 11-23 |
| `tradelelectric[.]com` | 2026-06-22 | 12-08 15:10 (via redirector) and 12-09 21:47 (2 successful; plus 1 failed attempt 12-12 05:28) | 45.61.178.243 · AS14956 | YE1 · 11-24 |
| `rfccrop[.]com` | 2026-06-29 | 11-29 11:42 - 11-30 08:42 (2) | 144.172.111.172 · AS14956 | YR1 · 11-11 |
| `welterstorages[.]com` | 2026-08-19 | 11-30 21:04 (1) | 167.88.174.74 · AS14956 | YE2 · 11-11 |
| `blairparkerdesigns[.]com` | 2026-09-08 | 12-07 17:53 - 12-12 05:16 (4) | 162.35.16.58 · AS26666 | YE2 · 12-02 |
| `hiexercadiafl[.]com` | 2026-09-10 | none: root scan returned 403 on 12-01 18:54 (not a landing-page load) | 172.86.85.144 · AS14956 | YE2 · 12-01 |
| `sevicechannel[.]com` | 2026-09-22 | 12-01 20:56 - 12-02 06:15 (3) | 172.86.85.144 · AS14956 | YE2 · 11-30 |
| `grfllip[.]com` | 2026-11-01 | 12-07 15:15 (1) | 104.194.139.53 · AS14956 | YE2 · 11-16 |
| `iwnmweb[.]com` | 2026-11-02 | 12-07 17:52 (1) | 162.35.106.88 · AS19318 | YE2 · 11-11 |
| `mvlegacycconstruction[.]com` | 2026-11-16 | 12-02 18:00 - 12-03 07:50 (4) | 77.216.176.57 · AS51167 | YE2 · 12-02 |
| `intalycare[.]com` | 2026-11-22 | 12-08 19:06 (1) | 153.75.82.125 · AS14956 | YE1 · 11-24 |

Registration dates are RDAP registration events (registrar Wild West Domains, LLC for all 13). Scan times are MM-DD and come from urlscan result pages; full scan, RDAP and DNS links are in the evidence list in the last section. The 13 certificates observed at scan time are Let's Encrypt (YE1, YE2 or YR1) and were issued between 2026-11-11 and 2026-12-07, a 26-day interval. That says nothing about first activation, because renewals and reissuance also happen on long-running infrastructure. I retrieved full certificate history for only a few domains because crt.sh was intermittently returning errors.

Notes on the table. `hiexercadiafl[.]com` is the weakest member: its root scan returned 403 and I never saw the kit path on it. Its root scan did expose a YE2 certificate issued 2026-12-01. It is associated through a shared IP (with `sevicechannel[.]com` and `olsongruopltds[.]com`) and an identical `mscid=` value. `spectrummxray[.]com` was scanned on 45[.]61[.]170[.]109 but resolved to 153[.]75[.]84[.]4 on 2026-12-12. `sevicechannel[.]com` had no A record on 2026-12-12.

![crt.sh identity search for sevicechannel.com, annotated with the query, the Not Before column and brand-name subdomains](assets/05-crtsh-sevicechannel-annotated.png)

*Screenshot 5 (annotated; right-hand columns trimmed). crt.sh identity search for sevicechannel.com. Marked: (1) the query, (2) the Not Before column (visible rows 2025-02-26 to 2025-03-15), and the brand-name subdomains (3) ralphlauren, (4) apple and (5) homedepot, with (6) webmail shaded amber. The full query returned 480 crt.sh certificate records covering 120 distinct matching names, with Not Before dates from 2020-12-17 to 2025-03-15, all before the 2026-09-22 registration. These are certificate records, not 480 distinct issuance events. Only part of the result set is visible here. Captured 2026-12-12 at about 08:05 UTC (screenshot file time; crt.sh shows no capture footer).*

`sevicechannel[.]com` shows why I keep history and current activity apart. RDAP gives a registration date of 2026-09-22, yet crt.sh returned 480 certificate records covering 120 distinct matching names, with Not Before dates from 2020-12-17 to 2025-03-15, for subdomains named after large brands and generic services (`homedepot`, `apple`, `cvs`, `ralphlauren`, `login`, `portal`). Older certificates plus a new registration date suggest a previous registration lifecycle for the name, with a drop and re-registration. I found nothing connecting the earlier holder to the current activity, so the old history is a prior-use signal only. The 2026 activity (Microsoft mail DNS, the kit path on 2026-12-01 and 12-02) stands on its own evidence.

Excluded from this candidate grouping: `proindustra[.]com`. It serves the same kit path, but it was registered through Dynadot on 2026-11-30, uses Cloudflare nameservers, returns no MX, and sits behind Cloudflare (a 2026-12-12 rescan by someone else returned a Cloudflare "Suspected Phishing" interstitial). Different provisioning supports leaving it out of this grouping, but it does not prove a different person operates it. Also set aside: `bouviernow[.]com` (a suspected compromised redirector, see below) and `allcityelevetor[.]com` (the Firebase lure destination, on Interserver AS26666; I did not collect RDAP or DNS for it).

Two separate observations on `aspoolco[.]com`. First, its RDAP record currently carries the `clientHold` status and the name returned NXDOMAIN on 2026-12-12. Second, RDAP shows a `last changed` event at 2026-12-07 17:06:39 UTC. That timestamp is not necessarily when the hold was applied. Its only scan I have is 2026-11-20, so I cannot say whether the hold followed a takedown report.

## Shared `mscid` Values and Provisioning Characteristics

All 13 domains are registered with Wild West Domains. RDAP lists Microsoft nameservers for all 13 domains: `ns1`/`ns2` under `bdm.microsoftonline.com` for most, and `ns1`-`ns4` for `aspoolco` and `spectrummxray`. `aspoolco` carries `clientHold` and currently returns `NXDOMAIN`. That is consistent with purchase through the Microsoft 365 admin portal, but it is not unique proof: Microsoft nameservers show Microsoft DNS delegation, and they can also be configured for domains registered elsewhere, without any reseller evidence. Legitimate small businesses show the same footprint, so on its own it proves little. `bouviernow[.]com` and `proindustra[.]com` do not match it.

The more specific signal is the `mscid=` DNS TXT token. Three pairs of domains share an identical value. I call them shared-token pairs, potentially indicating shared tenants. Two limits apply. (a) Microsoft has not documented what the token means. The only source I found that maps it to tenants is limited independent research, https://github.com/yankywilson/m365-bec-estate-2026, which reports a match across ten domains and three tenants but names twelve domains in its verification table; that internal inconsistency is another reason to hold the claim loosely (https://github.com/yankywilson/m365-bec-estate-2026/blob/main/docs/02-techniques/02-mscid-tenant-fingerprint.md). (b) Registration dates do not date tenant assignment or when the TXT record was added, so persistence over time would need historical DNS or tenant telemetry.

| Group | Domains | DNS configured for | Other observations |
|---|---|---|---|
| A | `tradelelectric[.]com`, `blairparkerdesigns[.]com` | M365 email on both (Microsoft MX and SPF), plus a Zoho verification TXT on both | Registered 2026-06-22 and 2026-09-08; different hosting ASNs (AS14956, AS26666) |
| B | `grfllip[.]com`, `welterstorages[.]com` | Zoho email on both (Zoho MX and SPF) | Registered 2026-11-01 and 2026-08-19; both on AS14956 |
| C | `sevicechannel[.]com`, `hiexercadiafl[.]com` | M365 email on both (Microsoft MX and SPF) | Both on 172[.]86[.]85[.]144; registered 2026-09-22 and 2026-09-10 |

| Domain | MX | SPF | mscid= token |
|---|---|---|---|
| `aspoolco[.]com` | NXDOMAIN (no DNS) | n/a | n/a (NXDOMAIN) |
| `olsongruopltds[.]com` | Microsoft mail MX | EOP include, -all | unique token |
| `spectrummxray[.]com` | Zoho MX | Zoho include, ~all | unique token |
| `tradelelectric[.]com` | Microsoft mail MX | EOP include, -all | Group A |
| `rfccrop[.]com` | none returned | none returned | unique token |
| `welterstorages[.]com` | Zoho MX | Zoho include, ~all | Group B |
| `blairparkerdesigns[.]com` | Microsoft mail MX | EOP include, -all | Group A |
| `hiexercadiafl[.]com` | Microsoft mail MX | EOP include, -all | Group C |
| `sevicechannel[.]com` | Microsoft mail MX | EOP include, -all | Group C |
| `grfllip[.]com` | Zoho MX | Zoho include, ~all | Group B |
| `iwnmweb[.]com` | Microsoft mail MX | EOP include, -all | unique token |
| `mvlegacycconstruction[.]com` | Zoho MX | Zoho include, ~all | unique token |
| `intalycare[.]com` | Zoho MX | Zoho include, ~all | unique token |

DNS is configured for M365 or Zoho email on 11 of the 12 resolving domains. MX and SPF show mail configuration only: they do not show that a mailbox exists, that mail was delivered, or that any lure was sent. None of the 12 resolving domains returns a DMARC record (`aspoolco[.]com` is NXDOMAIN). That absence is a verified observation, but it says little about provisioning speed or who is behind the domains.

What the tokens do not show. Six of the 12 resolving domains carry unique tokens, so nine distinct values cover 12 domains. If the token does map to tenants, either many tenants are involved or the set is not one group. `olsongruopltds[.]com` shares an IP with Group C but carries its own token. A shared registrar, DNS provider, PhaaS path and missing DMARC are not independent proof of common control, so the three pairs are the strongest links and the 13-domain set remains a candidate grouping. The full tokens are in the IOC section for passive-DNS pivots.

## Delivery Layer and Response-Size and Server-Banner Differences

Three kinds of upstream lure sit in front of the landing pages, each seen in a urlscan redirect chain.

- Suspected compromised redirector: `bouviernow[.]com/document04l/` redirected to `tradelelectric[.]com/WExOGNhYS0/` on 2026-12-08 15:10 UTC. RDAP shows a 2017 registration and JustHost nameservers. Separate DNS queries returned Zoho SPF and a DMARC `p=none` record. That is consistent with an older site, but age and ordinary mail and DNS records do not establish compromise and do not rule out an ownership change, so I call it a suspected compromised redirector pending historical content or other evidence.
- Azure Blob lure: `loading333[.]blob[.]core[.]windows[.]net/new/newfilw[.]html` redirected to `olsongruopltds[.]com/WExOGNhYS0//` on 2026-12-08 21:44 UTC (urlscan saw the blob host on a Microsoft AS8075 IP). Block the URL, not Azure Blob.
- Firebase Hosting lures: `teamsmeetingrsvp[.]web[.]app` and `remittance-26ea3[.]web[.]app` redirected to `allcityelevetor[.]com/WExOGNhYS0/` (162[.]35[.]22[.]117, AS26666) in four scans between 2026-12-03 and 2026-12-09.

![urlscan.io summary of bouviernow.com/document04l/ redirecting to tradelelectric.com, annotated](assets/03-urlscan-bouviernow-redirect-annotated.png)

*Screenshot 3 (annotated). The submitted URL bouviernow[.]com/document04l/ (top line) and the effective URL tradelelectric[.]com/WExOGNhYS0/ (bottom line) are boxed, and the Page URL History (C) ends at the kit path (scan 2026-12-08 15:10 UTC). I treat the redirector as suspected compromised, not confirmed. Captured 2026-12-12 08:04 UTC (urlscan footer: page generated 08:04:37 UTC).*

![urlscan.io summary of the loading333.blob.core.windows.net lure redirecting to olsongruopltds.com, annotated](assets/04-urlscan-azure-blob-lure-annotated.png)

*Screenshot 4 (annotated). The submitted Azure Blob URL loading333[.]blob[.]core[.]windows[.]net/new/newfilw[.]html (top line) and the effective URL olsongruopltds[.]com/WExOGNhYS0// (bottom line, note the double slash) are boxed. In the Page URL History, entry 1 (C, amber) is the Azure Blob URL and entries 2-3 (D) are the kit path with the double slash (scan 2026-12-08 21:44 UTC, host 172[.]86[.]85[.]144). Captured 2026-12-12 08:05 UTC (urlscan footer: page generated 08:05:02 UTC).*

Response-size and server-banner differences. Most landing pages load a small first stage (about 4 KB) and then a roughly 1 MB document with a Turnstile iframe. The banners and aggregate page weights fall into three observed banner-and-size groups:

| Hosts | Server banner | Aggregate page weight in urlscan |
|---|---|---|
| `rfccrop[.]com` (AS14956) | Apache/2.4.52 (Ubuntu) | ~323 KB loaded / ~130 KB transferred (127 KB in the search list) |
| 9 hosts: `aspoolco`, `olsongruopltds`, `spectrummxray`, `tradelelectric`, `welterstorages`, `sevicechannel`, `grfllip`, `intalycare` (all AS14956) and `mvlegacycconstruction` (AS51167, Contabo) | Apache/2.4.58 (Ubuntu) | ~2.24 MB loaded / ~960 KB transferred (938 KB in the search list); ~2.16 MB / ~933 KB for the two scans that came through a redirect chain |
| `blairparkerdesigns[.]com` (AS26666), `iwnmweb[.]com` (AS19318); also non-grouped `allcityelevetor[.]com` (AS26666) | Apache/2.4.66 (Ubuntu) | ~2.24 MB loaded / ~960 KB transferred |

What this does and does not show. Web-server versions are not kit versions, so the banners say nothing about which build of the kit is running. The aggregate page weights include third-party resources (the Turnstile load from `challenges.cloudflare.com` is about 28 KB) and depend on loading behavior. The `rfccrop[.]com` size gap is real, but confirming a kit-build difference, or per-request obfuscation, would need a content comparison. Byte counts for most full loads sit between 2,242,588 and 2,242,777; that near-identical but not exact size is a lead, and I did not diff the documents.

## Victimology (With Estimative Language)

Several domains resemble real organisations. Name similarity supports lookalike hypotheses only. It is not evidence that those companies or their customers were targeted or breached. I verified only that each real organisation's public site exists.

| Domain | Possible lookalike of | Name similarity |
|---|---|---|
| `sevicechannel[.]com` | ServiceChannel (facilities-management software) | High: one letter missing from the vendor's name |
| `blairparkerdesigns[.]com` | Blair Parker Design | High: pluralised name |
| `welterstorages[.]com` | Welter Storage | Moderate-high: pluralised name |
| `olsongruopltds[.]com` | The Olson Group LTD | Moderate-high: transposed letters plus "ltds" |
| `spectrummxray[.]com` | Spectrum Medical Imaging (SpectrumXray) | Moderate-high: one extra letter |
| `rfccrop[.]com` | "RFC Corp" (unresolved) | Unresolved: short acronym, and I could not re-verify rfccorp.com |

The other seven domains (`tradelelectric`, `grfllip`, `aspoolco`, `iwnmweb`, `intalycare`, `mvlegacycconstruction`, `hiexercadiafl`) did not map to an organisation I could verify, and I did not guess.

Hypothesis, to be tested: vendor impersonation or BEC. Lookalikes of small businesses and one SaaS vendor, plus lure hosts named for a Teams RSVP, a remittance and a document link, would fit that pattern. But DNS configured for M365 or Zoho email does not show mailbox existence or lure sending, and I observed no lure email and no victim. This stays a hypothesis until email and victim telemetry say otherwise.

## Telemetry Needed to Confirm Targeting

The public data supports a candidate grouping, not confirmed targeting. Confirming targeting would take telemetry I do not have:

- Lure email logs and headers: sending infrastructure and sender domains, to test the vendor-impersonation hypothesis, and any of the 13 domains in reply-to or body links.
- Victim sign-in logs (for example Entra): successful sign-ins shortly after a click on a kit URL, and device or session shifts afterwards. The kit's hosting IPs may not be the egress used to replay stolen sessions.
- Historical passive DNS: when each `mscid=` TXT record appeared and how many domains sit behind each value, to test the shared-tenant idea.

## Defanged IOC Table and References

IOCs are defanged. Do not block `challenges.cloudflare.com`, Azure Blob as a whole, or `bouviernow[.]com` as a whole. Alert on the kit path and on the specific blob URL instead.

```text
# Candidate infrastructure grouping (13 domains) - defanged
aspoolco[.]com
olsongruopltds[.]com
spectrummxray[.]com
tradelelectric[.]com
rfccrop[.]com
welterstorages[.]com
blairparkerdesigns[.]com
hiexercadiafl[.]com
sevicechannel[.]com
grfllip[.]com
iwnmweb[.]com
mvlegacycconstruction[.]com
intalycare[.]com

# IP addresses observed in public scans - defanged
45[.]61[.]178[.]243 (tradelelectric)
104[.]194[.]139[.]53 (grfllip)
172[.]86[.]85[.]144 (olsongruopltds, sevicechannel, hiexercadiafl)
167[.]88[.]174[.]74 (welterstorages)
144[.]172[.]111[.]172 (rfccrop)
144[.]172[.]93[.]187 (aspoolco)
153[.]75[.]82[.]125 (intalycare)
45[.]61[.]170[.]109 (spectrummxray, scanned 12-03; DNS A on 12-12 was 153[.]75[.]84[.]4)
162[.]35[.]16[.]58 (blairparkerdesigns)
162[.]35[.]106[.]88 (iwnmweb)
77[.]216[.]176[.]57 (mvlegacycconstruction)

# Related, NOT part of the candidate grouping (kit path observed; provisioning differs or was not collected)
allcityelevetor[.]com   162[.]35[.]22[.]117 (AS26666)  - Firebase lure destination; RDAP/DNS not collected
proindustra[.]com       172[.]67[.]218[.]165 (Cloudflare) - Dynadot registrar, Cloudflare NS; excluded from this grouping (different provisioning, not proof of a different operator)

# Delivery layer
hxxps://loading333[.]blob[.]core[.]windows[.]net/new/newfilw[.]html   (block the URL, not Azure Blob)
hxxps://teamsmeetingrsvp[.]web[.]app/                                 (Firebase Hosting lure)
hxxps://remittance-26ea3[.]web[.]app/                                 (Firebase Hosting lure)
hxxps://bouviernow[.]com/document04l/                                 (suspected compromised redirector: alert, do not blanket-block the domain)

# Kit fingerprints (not blockable on their own)
URL path:    /WExOGNhYS0/  and  /WExOGNhYS0/?submission_uuid=<UUIDv4>  (also seen as /WExOGNhYS0//)
Page flow:   Cloudflare Turnstile iframe (challenges.cloudflare.com), rotating titles
             ("Confirm your identity/credentials/information/email", "Verify your ...", "Sign-in verification", "Authenticate your account")
Page weight: ~2.24 MB total / ~960 KB transferred in most successful landing-page scans (exceptions in the text)

# DNS TXT tokens (mscid=) - for passive-DNS pivots
A  tradelelectric[.]com, blairparkerdesigns[.]com:
   mscid=e+CroZLNf6UFW+t04QNT7DBiOKYMCoYB3qZgyLXabArE3L4yOrZ75QOLFx9aGNCWfHNm0LepQkwRj8BXCyqOYA==
B  grfllip[.]com, welterstorages[.]com:
   mscid=u4JhKZ29gW0+nsEubUdi207qG1wwfjdB7XwkuLBdcEAfln4FsnWhIW+XkUB+fihn3d0uT07Y2JeWFKUlq13t4w==
C  sevicechannel[.]com, hiexercadiafl[.]com:
   mscid=LnFt8sHZED50glR3vT0XKucXqCj7R7GqUNOSfyHEysz2fuSd8PnEM0iTUqhHOTqmwT94GxOpYuRxk3zFPEWf+w==
Unique tokens:
   rfccrop[.]com        mscid=I/943f3gQw4qtUVf6yicsq7bjMSQwy8ugfiOKY5CNUtrTPDkgQ/PitEERwl6OdgzCba0cEWX6uVJeixBKQVloQ==
   olsongruopltds[.]com mscid=OeGfkf2O7PmAIeZ2NiuqLL19OhSGduTDaOx1ltpCd3Lajh786LkihIUoGwVI1L5B0kuTz6XdrhZqtu4igObWIw==
   intalycare[.]com     mscid=VuE1co1D+xPMIpl4ShtqGYDLVoXx8S9/kogJszPTbUjPyKXLsCDWphPvAAssIuNlmtJMHE3cmfOGFR1dRBJnqQ==
   spectrummxray[.]com  mscid=Sp4U1naz1sQqZwzCzfRzcAVn7NHYFxrcNY/SOskCOx8tps/G6rQngrSQjPaFuztX0RPEeOg6z9YY/FCe94UKDQ==
   mvlegacycconstruction[.]com mscid=D0xvEd577cJT0kF5E7MXcAeGXaNdVpzkg2ImIqjcPiYXg/BuUl2BDlHoIdZUf+LxsBf8Fq0B0R5n1Hx0Dae47w==
   iwnmweb[.]com        mscid=y8hEAyonnkRTAR636Rp/htAF6tm8RI/jjrql+becDWXLCI9bvloRhJ+Zpd8/fUnKaK14xtHxHDaQJrl6LLV8DA==
```

Evidence links, per domain: the urlscan result I used, the Verisign RDAP record, and Google Public DNS TXT. The urlscan links describe dated historical scans. RDAP and DNS links return current records and do not preserve collection-time responses.

- `aspoolco[.]com`: [Scan](https://urlscan.io/result/01a1f8dc-2a96-7414-9abc-768bc2455a61/) · [RDAP](https://rdap.verisign.com/com/v1/domain/aspoolco.com) · [DNS TXT](https://dns.google/resolve?name=aspoolco.com&type=TXT)
- `olsongruopltds[.]com`: [Scan](https://urlscan.io/result/01a2579d-88bc-738d-aea4-1d43cd02d8b7/) · [RDAP](https://rdap.verisign.com/com/v1/domain/olsongruopltds.com) · [DNS TXT](https://dns.google/resolve?name=olsongruopltds.com&type=TXT)
- `spectrummxray[.]com`: [Scan](https://urlscan.io/result/01a23bc4-3629-771a-bfdd-d9a25ae34d1e/) · [RDAP](https://rdap.verisign.com/com/v1/domain/spectrummxray.com) · [DNS TXT](https://dns.google/resolve?name=spectrummxray.com&type=TXT)
- `tradelelectric[.]com`: [Scan](https://urlscan.io/result/01a25cc6-a50a-77ba-875a-edd7aa6518d0/) · [RDAP](https://rdap.verisign.com/com/v1/domain/tradelelectric.com) · [DNS TXT](https://dns.google/resolve?name=tradelelectric.com&type=TXT)
- `rfccrop[.]com`: [Scan](https://urlscan.io/result/01a22b9e-841f-704a-a39e-9a3cef325231/) · [RDAP](https://rdap.verisign.com/com/v1/domain/rfccrop.com) · [DNS TXT](https://dns.google/resolve?name=rfccrop.com&type=TXT)
- `welterstorages[.]com`: [Scan](https://urlscan.io/result/01a22e45-f4be-73af-a587-9a8efbca14fe/) · [RDAP](https://rdap.verisign.com/com/v1/domain/welterstorages.com) · [DNS TXT](https://dns.google/resolve?name=welterstorages.com&type=TXT)
- `blairparkerdesigns[.]com`: [Scan](https://urlscan.io/result/01a268ad-d2ae-708a-85a4-4d1f68716972/) · [RDAP](https://rdap.verisign.com/com/v1/domain/blairparkerdesigns.com) · [DNS TXT](https://dns.google/resolve?name=blairparkerdesigns.com&type=TXT)
- `hiexercadiafl[.]com`: [Scan](https://urlscan.io/result/01a232f5-6139-70ab-9975-00668648e846/) · [RDAP](https://rdap.verisign.com/com/v1/domain/hiexercadiafl.com) · [DNS TXT](https://dns.google/resolve?name=hiexercadiafl.com&type=TXT)
- `sevicechannel[.]com`: [Scan](https://urlscan.io/result/01a23564-52bc-75b8-aeb2-f46b55dbb8f0/) · [RDAP](https://rdap.verisign.com/com/v1/domain/sevicechannel.com) · [DNS TXT](https://dns.google/resolve?name=sevicechannel.com&type=TXT)
- `grfllip[.]com`: [Scan](https://urlscan.io/result/01a25113-02b1-74a9-a230-f45a3e049c0e/) · [RDAP](https://rdap.verisign.com/com/v1/domain/grfllip.com) · [DNS TXT](https://dns.google/resolve?name=grfllip.com&type=TXT)
- `iwnmweb[.]com`: [Scan](https://urlscan.io/result/01a251a2-c00c-719c-a8c4-6389dde86857/) · [RDAP](https://rdap.verisign.com/com/v1/domain/iwnmweb.com) · [DNS TXT](https://dns.google/resolve?name=iwnmweb.com&type=TXT)
- `mvlegacycconstruction[.]com`: [Scan](https://urlscan.io/result/01a23ae1-d14c-7779-acca-ee8fe0e9f977/) · [RDAP](https://rdap.verisign.com/com/v1/domain/mvlegacycconstruction.com) · [DNS TXT](https://dns.google/resolve?name=mvlegacycconstruction.com&type=TXT)
- `intalycare[.]com`: [Scan](https://urlscan.io/result/01a2570c-9517-7259-9c6d-e4dcc49582ab/) · [RDAP](https://rdap.verisign.com/com/v1/domain/intalycare.com) · [DNS TXT](https://dns.google/resolve?name=intalycare.com&type=TXT)
Failed urlscan attempt on `tradelelectric[.]com`, 2026-12-12 05:28:15 UTC (not a landing-page load): [Failed scan](https://urlscan.io/result/01a268b9-2a8a-703e-8e41-f75371c99330/)

MX and DMARC checks use the same Google Public DNS endpoint with `type=MX`, and with `name=_dmarc.<domain>` and `type=TXT`.

- [Sneaky 2FA: exposing a new AiTM Phishing-as-a-Service (Sekoia, 2025-01-16)](https://www.sekoia.com/blog/sneaky-2fa-exposing-a-new-aitm-phishing-as-a-service) - sekoia.com
- [Sneaky 2FA phishing kit analysis (Push Security, published 2026-08-27, updated 2026-11-30)](https://pushsecurity.com/threat-intelligence/sneaky-2fa) - pushsecurity.com
- [Sneaky 2FA malware trends and IOCs (ANY.RUN; the list is live and changes)](https://any.run/malware-trends/sneaky2fa/) - any.run
- [M365 Tenant-Backed BEC Estate (yankywilson, limited independent research)](https://github.com/yankywilson/m365-bec-estate-2026) - github.com
- [mscid tenant fingerprint write-up (yankywilson)](https://github.com/yankywilson/m365-bec-estate-2026/blob/main/docs/02-techniques/02-mscid-tenant-fingerprint.md) - github.com
- [urlscan.io search: page.url WExOGNhYS0](https://urlscan.io/search/#page.url%3A%22WExOGNhYS0%22) - urlscan.io
- [urlscan.io search API documentation (search_date_limit_days)](https://docs.urlscan.io/apis/urlscan-openapi/search) - docs.urlscan.io
- [crt.sh certificate search: sevicechannel.com](https://crt.sh/?q=sevicechannel.com) - crt.sh

ANY.RUN overlap, with dates. The ANY.RUN page changes between loads. As of 2026-12-12 it listed at least five of the grouped domains in one check (`spectrummxray`, `intalycare`, `olsongruopltds`, `iwnmweb`, `mvlegacycconstruction`), while my 2026-12-11 snapshot and a later re-fetch listed `olsongruopltds`, `blairparkerdesigns`, `intalycare` and `spectrummxray`. At least six distinct grouped domains have therefore appeared, so I do not claim the grouping is unreported.

Data collected 2026-12-11 to 2026-12-12 (UTC): urlscan public scan records, Verisign and rdap.org RDAP, Cloudflare DNS-over-HTTPS (around 06:39 UTC on 2026-12-12) and crt.sh. Screenshots were captured between about 08:04 and 08:05 UTC on 2026-12-12.

