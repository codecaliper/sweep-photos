# Agent Instructions

## Dependency And Version Selection

- When adding or updating package managers, runtimes, dependencies, services,
  plugins, images, or action/tool tags, check official release sources and
  prefer the newest stable, supported version compatible with the project.
  Do not assume an old example or a floating `latest` tag is current.
- Check release notes, platform and peer compatibility, support policy, and
  migration requirements. If the newest release cannot be used, choose the
  newest compatible supported version and document the reason and any
  re-evaluation trigger; report when the version cannot be verified.
- Preserve reproducible and secure pins, lockfiles, immutable references, and
  the repository's version sources. Test relevant integrations; do not use
  floating deployment tags or upgrade unrelated dependencies just to validate.
