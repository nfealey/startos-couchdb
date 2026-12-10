# Security Policy

This policy covers the **CouchDB** StartOS package: the code in this repository, any
patches it carries, and how it configures and runs Apache CouchDB. A vulnerability in
CouchDB itself belongs with its upstream project, Apache CouchDB, whose process the ASF
documents at
<https://docs.couchdb.org/en/stable/cve/index.html#reporting-new-security-problems-with-apache-couchdb>;
reports go to security@couchdb.apache.org.

## Reporting a vulnerability

Email your report privately, never in a public issue, pull request or discussion:

- **Email:** nfealey@protonmail.com, with `[SECURITY]` at the start of the subject. Plain
  email is not encrypted, so a first message can be a summary; say if you need a secure
  channel for details. This address has a published OpenPGP key if you would rather
  encrypt:
  - Fingerprint: `6C20 7D73 B178 2FA8 E183  CA2A DEB0 A2AB 9FC2 357D`
  - Location:
    `curl 'https://api.protonmail.ch/pks/lookup?op=get&search=nfealey%40protonmail.com'`,
    or exported from Proton Mail under Settings → Encryption and keys. Check the
    fingerprint above before you send.
- **GitHub private vulnerability reporting:**
  <https://github.com/nfealey/startos-couchdb/security/advisories/new> (requires a signed-in
  GitHub account). That form is on the maintainer's own repository. A private report filed
  against this repository reaches Start9's admins, never the package maintainer.

Not sure which side it is? Report it here and we will forward it to the ASF if it belongs
upstream.

Include:

- The package version exactly as StartOS shows it, such as `3.5.3:2`, and the StartOS
  version it ran on.
- What an attacker gains, and what access they need to start.
- Steps to reproduce, ideally from a fresh install.
- Whether you want credit in the release notes, and the name to use.

Please use test data in screenshots and proof-of-concepts, not a real vault, and never paste
the admin password, `store.json`, session cookies or document contents into a report.

## What to expect

- Acknowledgement within 3 business days, then triage and a decision on acceptance within 7.
- A fix or mitigation within 30 days of acceptance where the change is in the packaging. A
  flaw in CouchDB itself is fixed in an upstream release on the ASF's timeline, and this
  package picks the fix up when it rebuilds on that release.
- Disclosure through a GitHub Security Advisory, with a CVE requested from GitHub where one
  is warranted, on a 90-day window agreed with you.
- Credit in the advisory if you want it. There is no monetary reward.

## Supported versions

Security updates are provided for the latest package release, which tracks the current
CouchDB 3.x series. Older package revisions receive no further fixes; upgrade instead.

## Scope

The package starts CouchDB with the settings the README documents: CORS open to the Obsidian
apps, request and document size limits raised, and the admin password kept in `store.json`
so the Compact Databases action can authenticate. That the password is stored in `store.json`
is a documented decision, not a finding by itself. What would be in scope is a path that
exposes it, or another setting, beyond the StartOS host.

## Out of scope

- Known issues in Apache CouchDB itself (report to security@couchdb.apache.org) or in a
  dependency (report to that project)
- Automated scanner findings without a demonstrated impact
- Social-engineering or physical-access attacks

## Good-faith research

We will not pursue action against researchers who act in good faith: report promptly, avoid
privacy violations, data destruction or service disruption, and keep to the disclosure
timeline above. Test only an instance you own or operate, or one you have permission to
test — this service is reachable on the network and often exposed beyond a LAN — and do not
access, alter or keep other users' data beyond what is needed to demonstrate the issue.
