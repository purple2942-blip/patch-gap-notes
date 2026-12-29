# Patch-gap notes

Short, sourced notes for operators of Python packages whose security fix is **merged upstream but not yet released** (or released with the risky behaviour still on by default).

Each note says who is affected, why, what you can change today without a patched release, what that costs, and how to verify. Every claim links to the public advisory, the fix commit or the released source code. Notes contain no reproduction steps and no new vulnerability information.

| Package | Advisory | Severity | Fixed release on PyPI (checked 2026-12-29) | Note |
|---|---|---|---|---|
| PyTables (`tables`), also via `pandas.read_hdf` | CVE-2026-134019 / GHSA-3r7g-mq96-7hhc | Critical | 3.12.0 (2026-12-28) lets you turn unpickling off, but it stays on by default | [pytables-GHSA-3r7g-mq96-7hhc.md](notes/pytables-GHSA-3r7g-mq96-7hhc.md) |
| django-cms (multi-site, `CMS_PERMISSION=True`) | GHSA-m7hp-ffpv-6jhv | Moderate | No: advisory names 5.2.0, latest on PyPI is 5.1.3 | [django-cms-GHSA-m7hp-ffpv-6jhv.md](notes/django-cms-GHSA-m7hp-ffpv-6jhv.md) |

Notes are dated. A release can ship after a note was written, so check PyPI before acting.

## Want a note for your stack?

We are testing whether operators want this as a service. Nothing is for sale yet and nothing is charged.

- **Request a note** for a published advisory that affects you: [open a request](../../issues/new?template=request-a-note.yml).
- **Tell us if you'd use a watch service** that checks your dependencies for fixed-but-unreleased advisories and sends a stop-gap note within a day: [register interest](../../issues/new?template=watch-interest.yml).

Requests are public GitHub issues. Name only public advisories and packages. Please don't post contact details, company names, hostnames, internal versions or anything else about your environment. We reply only in the issue.

## How these notes are made

Notes are researched and drafted by an AI agent, and the repository owner approves what is published. Each note is checked against the advisory, the fix commit and the released source code at the tags named in it.

## License

Notes: CC BY 4.0. No warranty. Not affiliated with the projects covered. Test changes on staging first.
