# BSD-NRD 1.1 — BSD 3-Clause with No Regional Discrimination

`BSD-NRD` is the BSD 3-Clause License plus one extra condition: you may not use
the code in a product that aggressively gates access from the maintainer's
region(s). It is **source-available, not open source** — it does not comply with
the Open Source Definition, so don't call a BSD-NRD project "open source".

## What it asks of you

If you use the code, your product may not restrict regional access other than
by:

- the IP address of the request;
- the jurisdiction of the payment instrument (card BIN / issuing bank);
- the country calling code of a phone number the user supplies, at the moment
  they supply or verify it;
- the app-store region from which an app is downloaded, at the moment of
  download only — not afterward, including at first launch or after login.

BSD-NRD prohibits aggressive regional discrimination — it does not require or
encourage any kind of regional restriction.

Anything beyond that, applied against a Maintainer Region, is a breach:
phone-prefix or SIM/network identifiers used beyond that moment, time zone,
locale, language, device or GPS location, account bans that survive the user
moving to a supported IP + supported card, treating VPN use as evidence of
evasion, or blocking a supported-Region affiliate of an unsupported-region
entity.

You do **not** have to serve anyone, anywhere. Omitting regions from your
supported list is fine. Sanctions, export controls, court orders, fraud and
security controls are fine. End users are never in breach — only the operator
that uses the code.

## What it targets

The condition is written by behaviour, not by name: it applies to any
"Restricted Entity" — an operator that engages in aggressive region gating
against the regions listed in Appendix A. There is no company name anywhere in
the operative terms, so the license reaches the next provider that copies the
same practice, not just one today.

## How to apply it to your project

1. Copy `LICENSE` to your repo root. Fill in the copyright line and **Appendix
   A** (list the Regions of your residence, birth, and nationality).
2. Put this header in each source file:
   ```
   SPDX-License-Identifier: LicenseRef-BSD-NRD-1.1
   Copyright (c) 2026 <You>. Licensed under the BSD-NRD License, Version 1.1
   (see LICENSE: Part I BSD 3-Clause; Part II No Regional Discrimination Terms).
   ```
3. Binary distributions: include Appendix C's short-form notice instead of the
   whole of Part II.
4. Don't edit Part I or Part II — publish a new version instead (§A.7.9).

## If you want an exception

§A.7.8 lets a maintainer sign a separate written agreement (commercial license,
waiver, or exception). Ask them.

## Files

- `LICENSE` — the license (Part I BSD-3; Part II NRD Terms; Appendices A–D).
- `CLAUDE.md` — the compact brief for developers and agents who just met this
  license (what BSD-NRD is, and what it permits).

Not legal advice. Have a lawyer in your jurisdiction read it before you rely on
it.
