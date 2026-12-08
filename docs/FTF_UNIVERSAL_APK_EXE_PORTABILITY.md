# FTF — Universal APK/EXE Portability Standard

ID: JH-FTF-PORTABILITY-001 | Owner directive: 2026-12-08

This supplements the JAY & HARLEY FTF master reference, without replacing it. Applies to every current and future Project Genesis software build.

## Mandatory at project start and every milestone
- Recover the strongest existing working code, exact repository/branch/commit, backups, tests and artifacts. Never rebuild from scratch without a justified technical need and owner approval.
- Design the functional core (business rules, AI worker contracts, APIs, schemas, permissions, persistence models, tests) to be reusable between Android APK and Windows EXE wherever technically feasible.
- Use thin platform adapters for UI, storage, notifications, OS permissions and packaging. Android-specific source cannot simply be renamed an EXE; choose architecture based on existing code and avoid unnecessary rewrites.
- Keep both APK and EXE as explicit targets from the start. APK-first delivery is allowed, but Windows readiness must be tracked and not silently deferred or forgotten.
- Test each platform independently. Record source SHA, CI/build status, artifact checksums, installation/runtime and user-visible functionality. A build passing is not proof of a finished app.
- Preserve user data, security, backups, recovery, existing features and FTF visual standards. Cost-first; no unauthorized spending, destructive changes, merges or releases.
- Use existing/free cloud builders first; no mandatory Lenovo connection for cloud builds.

## Acceptance
Every feature reports Android status and Windows status separately (implemented, built, installed, verified, blocked). Cross-platform is claimed only after testing both targets. Any unavoidable divergence must be documented with its minimal adapter and reason.

This document is a standing development rule, not proof that either platform's build currently works.
