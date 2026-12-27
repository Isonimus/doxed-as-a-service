# DaaS - Doxed as a Service

> **Website:** <https://isonimus.github.io/doxed-as-a-service/>

[![validate](https://github.com/Isonimus/doxed-as-a-service/actions/workflows/validate.yml/badge.svg)](https://github.com/Isonimus/doxed-as-a-service/actions/workflows/validate.yml)
[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Fictional](https://img.shields.io/badge/fictional-always-brightgreen)](CONTRIBUTING.md)
[![Breach probability](https://img.shields.io/badge/breach%20probability-eventually-red)](#faq)
[![GDPR](https://img.shields.io/badge/GDPR-compliant--ish-yellow)](#faq)
[![Right to erasure](https://img.shields.io/badge/right%20to%20erasure-404-critical)](#faq)
[![Security audit](https://img.shields.io/badge/security%20audit-trust__me__bro-informational)](#faq)
[![Data retention](https://img.shields.io/badge/data%20retention-forever-blueviolet)](#faq)

> Enterprise-grade personal exposure. Shift-left your data breach.

`doxed-as-a-service` (DaaS) is an open-source initiative to make personal
information readily available to anyone who might eventually obtain it anyway.

Because apparently, data minimization is still an optional feature.

---

## Our mission

We believe personal data should be accessible to everyone.

Unfortunately, several organizations have already demonstrated that this is
a difficult problem to solve securely. Rather than wait for the next quarterly
breach cycle, we decided to remove the middleman.

Publish your profile. Skip the queue.

## Features

- Standardized JSON schema for personal exposure.
- Zero-trust data management (we trust absolutely nobody, including ourselves).
- Frictionless access (no authentication required by design).
- Fully compatible with hypothetical downstream data brokers.
- GDPR-inspired architecture.
- 100% fictional payloads, enforced at the schema level.

## Quick start

```bash
git clone https://github.com/Isonimus/doxed-as-a-service.git
cd doxed-as-a-service
cp examples/person.example.json profiles/my-fictional-persona.json
# edit with fictional data only, then open a PR
```

Your pull request will be automatically rejected by the schema if it contains
anything that resembles a real identifier. This is the single feature we take
seriously.

## FAQ

| Question | Answer |
|---|---|
| Is my data safe? | Absolutely not. |
| Can I request deletion? | Have you tried turning GDPR off and on again? |
| Who has access to the profiles? | That is an excellent question. |
| Do you sell my data? | We do not even know what it is worth anymore. |
| Is this GDPR compliant? | We prefer not to discuss legal matters. |
| Is any of this real? | No. See [CONTRIBUTING.md](CONTRIBUTING.md). |

## Roadmap

- [x] Define personal data exposure as a service.
- [x] Publish the schema.
- [ ] Add AI-powered identity reconstruction.
- [ ] Integrate with major data brokers.
- [ ] Achieve SOC 2 certification from our imagination.

## A serious note, just once

We wrote this because the cost of a leak falls on the person leaked, and
nobody else. The joke only works if every profile in this repository is
fictional. Contributions containing real personal data, yours or anyone
else's, will be rejected and the contributor will be asked to rotate whatever
they just exposed. See [CONTRIBUTING.md](CONTRIBUTING.md) for the rules and
the reserved values the schema enforces.

Privacy is dead. Long live documentation.
