# #platform channel export: release 2.14.0 (27-28 November 2026)

Exported from Kathavan Audio's team chat (fictional). Times are IST. Only the messages about the 2.14.0 release are kept.

---

**Thu 27 Nov, 18:44, Lipsa (backend developer):** built 2.14.0 on my laptop to test the series endpoint, and uploaded it to the artefact store so Farhan can try it on staging. `artefacts/kathavan-api/2.14.0/kathavan-api-2.14.0.tar.gz`

**18:46, Farhan (on-call engineer):** deployed it to staging-api-01. /v1/series works.

**18:51, CI bot:** `kathavan-api` build #412 for tag `v2.14.0` passed. Uploaded `artefacts/kathavan-api/2.14.0/kathavan-api-2.14.0.tar.gz`.

**19:05, deploy bot:** prod-api-01..04: release 2.14.0 unpacked to `/opt/kathavan-api/releases/2.14.0/`, `current` switched. Health checks green.

**19:12, Farhan:** small thing: staging /healthz says `"debug": true`. Prod says `false`. Same version number on both. Is that expected?

**19:20, Lipsa:** hmm, no. Both should be the same build.

**Fri 28 Nov, 10:02, Debasish (platform lead):** I looked at the artefact store. There are **two objects** for 2.14.0 with the same file name. The store kept both versions: version 1 uploaded 18:44 (Lipsa), version 2 uploaded 18:51 (CI). Their SHA-256 values are different. I have saved both as `upload-1` and `upload-2`.

**10:05, Debasish:** I also ran `sha256sum` over every file in the release folder on prod-api-01 and saved the list as `prod-api-01_release-2.14.0.sha256`.

**10:09, Lipsa:** the source is the same commit, I am sure. So why are the files different?

**10:15, Debasish:** that is the real problem. Our build is not reproducible. Even two CI builds of the same commit give different hashes, so a checksum tells us nothing. If an auditor asks "prove that what runs in production is what is in git", we cannot.

**10:21, Debasish:** decision: before 2.15.0 ships on **18 December**, the build must produce **exactly the same bytes** from the same commit on any machine: Lipsa's Windows laptop, the Linux CI runner, anyone's machine. We will publish the SHA-256 with every release.

**10:24, Farhan:** and please stop the laptop builds going to the store. Staging is fixed now (redeployed from CI's upload).

**10:30, Debasish:** someone also needs to write down which upload is on prod and how we know. Not "I think". Evidence.
