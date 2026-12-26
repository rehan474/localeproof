# Security Policy

## Supported versions

| Version | Supported |
| ------- | --------- |
| 1.1.x   | ✅        |
| 1.0.x   | ✅        |

## Reporting a vulnerability

Please report security issues privately by emailing mohorehan@gmail.com
instead of opening a public issue. You should receive a response within a
few days. Please include steps to reproduce and the potential impact.

## Open dependency advisories (2026-12-26)

The full dependency audit reports one high-severity advisory in Nuxt's
transitive tooling dependencies, with no patched version listed upstream:

- [braces: recursive pattern denial of service](https://github.com/advisories/GHSA-vfj7-8cjw-p6xm)

The earlier node-forge advisory
([GHSA-86w9-cpqp-85rv](https://github.com/advisories/GHSA-86w9-cpqp-85rv)) is
fixed by updating node-forge to 1.4.5 in the lockfile, so its exception is
removed. Overrides also move transitive tar and minimatch copies to patched
major versions (tar 8, minimatch 11) ahead of upstream ranges.

Nuxt is a development dependency: production runs the built Node server, not
the Nuxt CLI, and braces is not present in the inspected server artifact.

CI runs strict high-severity audits on production dependencies and the built
server manifest with no exceptions. The full tooling audit reports the braces
advisory as a visible warning until **2027-02-24**. It fails for any new
advisory, critical severity, audit service error, expired review, or detected
inclusion of braces in the server output. This accepts a temporary
build-environment risk; it does not claim braces is patched. Builds must use
trusted source and never untrusted glob patterns. Reassess and remove the
exception when an upstream fix exists.
