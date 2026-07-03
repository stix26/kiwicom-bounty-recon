# Bug Bounty Session — 2026-07-02 (Kiwi.com)

**Target:** Kiwi.com HackerOne program (handle: kiwicom)
**HackerOne User:** stix26
**Date:** 2026-07-02

---

## Summary

Full recon against Kiwi.com's bug bounty program. Found via H1 API program listing.

**1 reportable finding:** CORS origin reflection with credentials on tequila.kiwi.com.

## Findings

### tequila.kiwi.com — CORS Origin Reflection with Credentials

- **Description:** All endpoints on tequila.kiwi.com reflect the Origin header in Access-Control-Allow-Origin, with Access-Control-Allow-Credentials: true. The `null` origin is also accepted.
- **Impact:** Any website can make credentialed cross-origin requests to tequila.kiwi.com and read the responses. The application is an SPA ("Tequila by Kiwi.com") that returns 200 on all paths.
- **Similar to:** Slack slackb.com finding (Report #3832895), but with credentials enabled — higher potential impact.
- **Affected endpoints:** tequila.kiwi.com (all paths), api.tequila.kiwi.com (credentials allowed)

### status.kiwi.com — Wildcard CORS

- Description: access-control-allow-origin: * on public status page
- Severity: Informational (public data only)

## Pipeline

| Step | Result |
|------|--------|
| H1 API program discovery | Kiwi.com program found (handle: kiwicom) |
| Subdomain enumeration | 1,278 subdomains (kiwi.com + skypicker.com) |
| Live host probing | 13 live hosts identified |
| CORS testing | 1 reportable finding, 1 informational |
| GitHub in scope | github.com/kiwicom/* (SOURCE_CODE) |

## Files Saved

- targets.txt
- subdomains-all.txt
- live-hosts.txt
- cors-tests.txt
- session-log.md
