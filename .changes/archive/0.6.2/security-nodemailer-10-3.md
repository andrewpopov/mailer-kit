---
kind: security
summary: Require nodemailer 10.6.11 or later, which fixes address-parsing flaws that could misdirect mail
---

Older nodemailer versions could send mail to the wrong recipient when an address held a crafted quoted name, comment or domain (fixed in 10.1.4: GHSA-8c8m-p3m8-cjg8, GHSA-m943-m63m-w62w, GHSA-85x2-q946-cp5h; fixed by 10.4.1: CVE-2026-125755, CVE-2026-137514). GHSA-g73g-hqqh-jr95 and GHSA-4ffr-jq9g-5ffx are fixed too. The dependency range now starts at 10.6.11, the newest 10.x release. The kit's own API is unchanged.
