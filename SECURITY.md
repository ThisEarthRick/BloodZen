# BloodZen security policy

BloodZen is an experimental local browser. There is no supported public-web release. Use only reviewed files in a private, link-free fixture directory and servers you control on the configured loopback port. Keep secrets, passwords and payment information out of the browser, URLs, fixtures and profiles. The profile is plaintext. A script-enabled launch trusts the entire selected directory, including restored documents.

## Reporting

Report suspected issues privately to the project owner through an existing private channel. There is no published security mailbox or guaranteed response time. If you lack a private channel, request one without exposing sensitive details. Do not post personal profiles, private URLs, credentials or sensitive crash dumps. Include the build, Windows version, launch flags with paths redacted, expected behavior, observed outcome and a minimal, non-sensitive local example.

The owner should acknowledge the report, record affected builds and trust boundaries, and reproduce it in a disposable local environment. Stop using affected features until the scope is known. Prioritize unintended network access, filesystem access, script permission changes, credential exposure, corruption and loss of isolation. Correct the cause, add a regression test and request independent verification before closing a release blocker.

## Updates and distribution

There is no automatic updater. Review the pinned compiler, package lock, native library versions and vendor advisories before any release and after a relevant advisory. Windows components receive fixes through Windows servicing. Change the Blood pin only with owner approval and repeat the documented Windows checks.

For a release, record the source revision, exact toolchain and dependency versions, test results and unresolved findings. Require an authenticated distribution channel, signed artifacts, verified updates and rollback testing before enabling public browsing. Publish affected versions and remediation after a fix is available. The project owner must designate a private reporting channel and release maintainer before external distribution.

See the [Phase 6 review record](docs/PHASE-6.md) for current evidence and outstanding controls.
