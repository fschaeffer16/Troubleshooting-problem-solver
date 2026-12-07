# Handoff

## What this thread is and where everything lives

A problem solver for Frank. The rules are in CLAUDE.md. Read it first.

- problems/: one file per problem.
- TRACKER.md: every problem and its status.
- SESSIONS.md: a dated review of every session.
- DECISIONS.md: Frank's rulings, dated, in his words.
- LEARNINGS.md: mistakes made and the lesson.
- allowed-sites.md: the master list of allowed sites for the "Default" environment, sorted, with baseline and swap sites and a swap log. Keep it current after every change.

## Problems in progress

- Tech outages reported 2026-11-17 (problems/tech-outages-2026-11-17.md). Frank's position: "I don't believe all these outages are a coincidence". As of 2026-11-22: each incident has its own stated cause and each is a change to a live system; officials testified on Nov 18 that the causes differ and no attack was found. Open: the FAA router root cause (FBI involved), a suspected intrusion at a court software vendor on Nov 13. No new outages found after Nov 18. The thread only checks when woken; no schedule is approved.

## Standing rulings

See DECISIONS.md.

- 2026-11-17, pushing: "You can push without me. You cannot push solutions or builds of fixes or solutions without me"
- 2026-11-17, Reddit and TMZ: "You can use Reddit and TMZ you just have to face check them"
- 2026-11-17, site requests: "When you want sites added give them to me in code formatting"
- 2026-11-17, shell downloads: "You have my OK for shell downloads"
- 2026-11-17, news sites: "My sites were an attempt to give you access to news. You can research reliable tech news sites, science news sites, health news study sites, geopolitical sites, whatever you need for information."
- 2026-11-17, spin and conspiracy theories: "You are here to dig into problems, eliminate political spin and conspiracy theories... now notice I did not say to ignore spin or conspiracy theories. They need to sometimes be tested before discounted to see if maybe they were born from a small slice of truth that we need to pull and research more."

## Blocked

- Reading pages: the page-reading tool (WebFetch) fails on sites added during the 2026-11-17 session. Shell downloads (curl) work and Frank approved them that day. www.dhs.gov, www.nsa.gov and www.jpmorganchase.com refuse shell downloads (403). status.cloud.microsoft needs a browser.
- allowed-sites.md has a list check dated 2026-11-17. Frank approved the clean-up. The thread cannot change the allowed list: both changes it sent were rejected by the environments service. Frank makes the changes in the settings; the thread reads the list and updates allowed-sites.md.

## Update 2026-12-07

- New problem: West Palm Beach "ghost chases" case. File: problems/west-palm-beach-ghost-chases.md. Nine searches run. Every fact is EXCERPT. No source page opened: all the sites that carry the case are off the allowed list. Site requests given to Frank in code format. Federal case number from search: 9:25-cv-81544, Southern District of Florida.
- Tech outages problem: nothing checked since 2026-11-22 20:04 UTC. Still no check-in schedule from Frank.
- Later on 2026-12-07: Frank added the eight sites. www.wlrn.org, www.wpbf.com, cbs12.com, www.wflx.com and www.wptv.com open with plain curl. dockets.justia.com, www.courtlistener.com and www.palmbeachpost.com refuse automated visits. 15 stories read and recorded in the problem file. Court records still unread. allowed-sites.md updated: 169 entries, 164 unique.
- www.govinfo.gov works for law: U.S. Code (https://www.govinfo.gov/link/uscode/42/1983?type=usc&year=mostrecent&link-type=html), U.S. Reports PDFs (https://www.govinfo.gov/content/pkg/USREPORTS-523/pdf/USREPORTS-523-833.pdf pattern: volume, first page), and some appeals court opinions. Case law for the West Palm Beach suit is in the problem file.
- 2026-12-07 round nine (West Palm Beach): the counts against Etienne incorporate only complaint paragraphs 1 to 63, so his history in paragraph 91 is outside them, and his own knowledge from the 2021 chase is not pleaded. Frank asked to see every gap before any PDF is made. Opposition brief still not in hand.
- 2026-12-07 round ten: www.wpb.org opens. City IA audit AUD20-05 read and saved in problems/evidence/. The 2021 Special Investigations Audit is not on the city auditor pages.
- 2026-12-07 round eleven: no GHOST productivity figures exist in any source opened; no GHOST dismissals before June 2025. Etienne gave aid at the 2021 crash and left the 2024 one. FBI/FDLE homicide counts not checked.
- 2026-12-07 round twelve: homicide counts unverified; need www.fdle.state.fl.us, cde.ucr.cjis.gov or ucr.fbi.gov. Corrupt-motive theory recorded as untested, not discounted.
- 2026-12-07 round thirteen: FBI homicide table for West Palm Beach PD (ORI FL0500800) is in the problem file. Endpoint pattern: cde.ucr.cjis.gov/LATEST/summarized/agency/<ORI>/homicide?from=MM-YYYY&to=MM-YYYY&type=counts. FDLE site refuses automated visits.
- 2026-12-07: Palm Beach clerk eCaseView (appsgp.mypalmbeachclerk.com/eCaseView/) needs a human for the reCAPTCHA guest login. Frank asked to download the officers' probable cause affidavits and upload them. sa15.org (bare) requested.
- 2026-12-07: verified shortlist is in the problem file. Key law: Barnett v. MacArthur (city liable without officer liability), Grider v. City of Auburn (intracorporate conspiracy bar). Waiting on Frank to approve the list before any PDF.
- 2026-12-07 round fifteen: filings are at storage.courtlistener.com/recap/gov.uscourts.flsd.702922/ (pattern in the problem file). D.E. 78, 79, 93, 104 saved in problems/evidence/. D.E. 86 (plaintiffs' response) and D.E. 69 not available. No further amendments allowed per D.E. 69. Paragraph cites in the file are to D.E. 67-1, not the filed D.E. 70.
- 2026-12-07 PDF delivered: documents/west-palm-beach-federal-court-arguments.pdf. Built from HTML with Playwright; the source HTML was in the session scratchpad and is not in the repo. Stress test result is in the problem file under "Stress test and PDF". allowed-sites.md still lacks table rows for the clerk sites, www.sa15.org and storage.courtlistener.com, and its header counts are stale.
- 2026-12-07 round seventeen is in the problem file. Eleventh Circuit index search works by appeal number: media.ca11.uscourts.gov/opinions/pub/searchcase.php?begin=0&num=1&numBegin=1&query=NN-NNNNN (use unpub/ for unpublished). The PDF has not been revised with round seventeen; Frank has not approved a revision.
- 2026-12-07 round eighteen is in the problem file. Old federal opinions: https://static.case.law/<reporter>/<vol>/cases/<page4>-01.json (f2d, f3d), allowed by Frank today. Case texts saved in problems/evidence/cases/.
- 2026-12-07: IA 24-005 is coming from the plaintiffs' lawyer through Frank; no public records request needed unless that fails. When it arrives: check who the officers thought was driving, whether any of the seven tried their own stop, and Maroto's statement.
- 2026-12-07 round nineteen in the problem file. Tell-the-lawyer item: D.E. 104 cites Perez v. Sweetwater (2016) without its 2019 appeal, No. 18-10498. Next: read Soakai once the Ninth Circuit site is allowed.
- 2026-12-07 round twenty: closest case found is Estate of Soakai v. Abdelaziz (9th Cir. 2025), saved in problems/evidence/cases/. Not cited in any filing seen. Supreme Court dockets: https://www.supremecourt.gov/RSS/Cases/JSON/<docket>.json
- 2026-12-07: one-page lawyer PDF at documents/soakai-and-the-rule-7-8-window.pdf (HTML source beside it). Main points: Soakai is absent from filings seen; Local Rule 7.8 allows a 200-word notice after argument and before decision; Perez 2019 appeal should be disclosed; discretionary authority (Hughes v. Locure) needs leave. The 12-page PDF is still not revised.
