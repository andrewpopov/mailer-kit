---
kind: security
summary: Require nodemailer 10.3.1 or later, which fixes address-parsing flaws that could add recipients
---

nodemailer before 10.1.4 can read part of a quoted name or comment in an address as another recipient (GHSA-8c8m-p3m8-cjg8, GHSA-m943-m63m-w62w, GHSA-85x2-q946-cp5h, GHSA-g73g-hqqh-jr95), and up to 10.0.12 a hostile SMTP server can stall the client (GHSA-4ffr-jq9g-5ffx). The dependency range now starts at 10.3.1. The kit's own API is unchanged.
