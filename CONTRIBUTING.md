# Contributing to Doxed as a Service

Thank you for your interest in operationalizing your own exposure. Before you
open a pull request, read this. It is the one part of the project that is not
a joke.

## The one rule

**No real personal data. Not yours, not anyone else's. Ever.**

This includes, but is not limited to:

- Real names, aliases, or usernames tied to a real person.
- Real national IDs, passport numbers, tax IDs, or any government identifier.
- Real email addresses, phone numbers, or postal addresses.
- Real dates of birth.
- Real employers, schools, or physical locations.
- Data you believe is "already leaked." It is still real. We do not want it.

If any of the above appears in a pull request, the PR will be closed without
merge and the author will be asked to rotate the exposed values (change the
password, revoke the token, call the bank) rather than relying on us deleting
the branch.

## What to submit instead

A fictional profile that validates against
[`schema/person.schema.json`](schema/person.schema.json).

The schema only accepts values from reserved, documentation-only ranges:

| Field | Reserved value you must use |
|---|---|
| Email domain | `*.invalid`, or `example.com` / `example.net` / `example.org` (RFC 2606, RFC 6761) |
| Spanish DNI | `00000000X` |
| Passport | `EXAMPLE` followed by digits |
| Phone (international) | `+<cc>0000000...` or `+1 555-01xx-xxxx` |
| Date of birth | `1900-01-01` |
| Postal address | `1 Fictional Street, Nowhere` |
| `metadata.fictional` | `true` (literal) |

If you need a reserved range for a country the schema does not cover yet,
open an issue first.

## Workflow

1. Fork the repository.
2. Copy `examples/person.example.json` into `profiles/` and rename it.
3. Edit with fictional values that validate against the schema.
4. Run the validator locally (see below).
5. Open a PR. CI will reject it if the schema does not pass.

## Local validation

Any JSON Schema draft 2020-12 validator will do. For example:

```bash
npx ajv-cli validate \
  -s schema/person.schema.json \
  -d "profiles/*.json" \
  --spec=draft2020
```

## Scope

We are deliberately keeping this small: one schema, a handful of example
profiles, and a README. Please do not send PRs that add a backend, a
submission form, an "exposure score" API, or anything else that could be
mistaken for a real service. The joke works because the repository is inert.

## Code of conduct

Be funny. Do not punch down. Do not name real people, even as a bit. If a
contribution reads as harassment of a specific person or group, it will be
removed regardless of how fictional the JSON claims to be.
