# Security Policy

## Reporting a Vulnerability

Please report security vulnerabilities **privately** via GitHub Security Advisories
(“Report a vulnerability”):
https://github.com/0n40i4/k0nsult-governance/security/advisories/new

Do not open public issues or discussions for security problems.
We do not publish a reporting e-mail address; the advisory form is the only channel.

### Coordinated disclosure

1. You report privately through the advisory form.
2. We acknowledge the report, reproduce it and agree a fix and disclosure timeline with you.
3. We publish the advisory together with the fix. Credit is given if you wish.

Please include: affected file or component, steps to reproduce, expected vs. actual result,
and your assessment of impact. Proof-of-concept code is welcome when it is minimal and harmless.

## Scope

This repository contains open commons (Apache-2.0): documents, manifests and self-tests in this repository.

**NOT part of this repository:** the proprietary k0nsult.cloud engine and the commercial **ipIII** module.
Their inclusion in any report does not authorise testing them.

## What not to do

- **Do not test systems you are not authorised to test.** This policy is not an invitation to attack
  k0nsult.cloud, its users, or any third party.
- No denial-of-service, social engineering, physical attacks, spam, or automated mass scanning.
- Do not access, modify or retain data that is not yours; stop and report as soon as you see someone else's data.
- Do not publish details of an unfixed issue before coordinated disclosure.

## Doctrine

- `claim <= proof` (evidence-first)
- **No Password Custody** — no secrets, keys, or credentials are stored in this repository
- **agents-not-people** — no scoring of natural persons
