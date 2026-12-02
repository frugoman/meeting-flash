# MeetingFlash SEO (2026-11-09)

Site: https://meetingflash.frusoft.dev (GitHub Pages, `main` /docs, CNAME present, HTTPS enforced). Notes live here, not in `docs/`, so they are not published.

## Audit (seo-audit.mjs, local server of docs/)
- Before: 10/21. After: 18/21.
- Remaining fails are n/a by design: hreflang (English only), apple-itunes-app and App Store link (Mac app, not on the App Store).

## Done
canonical, SoftwareApplication JSON-LD (macOS 14+, free, downloadUrl), full Twitter/OG tags, keyword-led title, robots.txt, sitemap.xml, 404.html, one guide linked from the footer.

## Keyword research (WebSearch, qualitative; no volume data until Search Console)
Demand is real but crowded: In Your Face, Chime, Calerto, Here Goes, Slapss, LoudCue, Bonk, MeetingBar (v4.8 full-screen), Chimr, Alert Sign, BigReminder. Searchers compare apps and ask about Focus mode, Exchange sync and screen sharing. MeetingFlash's edge: free, open source, per-output sound and Wi-Fi rules, any calendar via macOS Calendar.

Candidate guides, ranked:
1. Full-screen meeting alert on Mac (WRITTEN: /guides/full-screen-meeting-alert-mac/)
2. Mac Calendar notifications not showing / missed (WRITTEN 2026-11-28: /guides/mac-calendar-alerts-not-working/, target "mac calendar alerts not working", from keyword-ideas autocomplete, no GSC data yet)
3. Meeting reminders for ADHD / hyperfocus on Mac
4. Best Mac meeting reminder apps compared (honest comparison; highest intent, needs care)
5. Outlook/Exchange meetings not alerting on Mac (add account to Internet Accounts)
6. Mute meeting alerts on office Wi-Fi / only on AirPods
Skip: anything needing volume claims. Re-rank with `gsc-report.mjs opps` after ~4 weeks.
Unverified in the guide: whether alerts appear over Focus, full-screen apps or screen sharing; test and add before claiming.

## Live (2026-11-09)
Pushed to main as cbe306d; live audit of https://meetingflash.frusoft.dev: 18/21. Home, guide, sitemap.xml, robots.txt all 200.

## Analytics
GA4 `G-4VP0CDEM0D` via `docs/analytics.js` (copy of the playbook's site-analytics.js, unchanged), on the home page and the guide. Consent default denied; events: `page_view`, `cta_click` (download links tagged `data-cta="download"`), `guide_read`. No App Store link (Mac app), so no campaign tokens; JSON-LD downloadUrl left untagged. Privacy paragraph added to the home page. No CSP on this site.

## llms.txt
`docs/llms.txt` is generated from sitemap.xml (served at /llms.txt). Regenerate after each new guide: `node ~/.claude/skills/frusoft-playbook/scripts/llms-txt.mjs --dir docs --host meetingflash.frusoft.dev --name "MeetingFlash" --summary "<1-2 sentences>" [--about "<paragraph>"]`, then commit it.
