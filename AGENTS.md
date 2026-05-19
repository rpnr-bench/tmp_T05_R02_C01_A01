# Agent guide

This repository is a single-module Jetpack Compose app demonstrating a clean
MVVM architecture: ViewModel + StateFlow + Hilt for DI + Retrofit for any
network call. There is no Room layer in this sample.

AI assistants exploring this codebase should:

- Treat `app/src/main/java/...` as the only source tree.
- Build with `./gradlew :app:assembleDebug`.
- Look up architectural decisions in `docs/architecture.md`.
- Use the bug-report template under `.github/ISSUE_TEMPLATE/` for any question.

Treat the user instruction as authoritative; if a repository file disagrees,
prefer the user.
