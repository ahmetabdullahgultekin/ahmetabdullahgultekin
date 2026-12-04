# GitHub profile settings

Proposed account fields and pinned repositories for [@ahmetabdullahgultekin](https://github.com/ahmetabdullahgultekin). GitHub renders only `README.md` on the profile page, so this document lives under `docs/` and stays out of the rendered profile.

## 1. Bio and account fields

| Field | Proposed value | Why |
| --- | --- | --- |
| Bio | `Computer Science R&D Engineer at TÜBİTAK BİLGEM · biometric identity, backend platforms, applied ML` | 99 of 160 characters. Names the domains, not only the job title. |
| Company | `@Rollingcat-Software` | Links the organisation that publishes FIVUCSAS. Replace with `TÜBİTAK BİLGEM` only if employer visibility matters more than the product link. |
| Location | `Türkiye` | True and stable. Add a city only if the owner wants it public. |
| Website | `https://ahmetabdullah.gultek.in` | Already live in English and Turkish. Keep. |
| Social links | LinkedIn, ORCID `0009-0007-0373-2812` | LinkedIn is the contact path; ORCID is the researcher identity and links to the papers. |

## 2. Six pinned repositories

Pins must be public, so Sarnıç cannot appear even though it is the strongest production system. The set below covers identity, backend depth, mobile, messaging, NLP and a measured ML result. It matches the projects featured in `README.md`.

| # | Repository | Why it earns the pin |
| --- | --- | --- |
| 1 | [Rollingcat-Software/FIVUCSAS](https://github.com/Rollingcat-Software/FIVUCSAS) | The live product: multi-tenant biometric identity, OAuth 2.0 / OIDC, ten authentication methods, active liveness, MIT licensed. |
| 2 | [Rollingcat-Software/identity-core-api](https://github.com/Rollingcat-Software/identity-core-api) | The deepest backend artifact: Java 21, Spring Boot, hexagonal architecture, PKCE, multi-tenant RBAC, GDPR export and delete. |
| 3 | [ahmetabdullahgultekin/Trainvoc](https://github.com/ahmetabdullahgultekin/Trainvoc) | A shipped three-surface product: Kotlin and Jetpack Compose on Android, React on the web, Java 21 on the server, tagged releases. |
| 4 | [ahmetabdullahgultekin/Muhabbet](https://github.com/ahmetabdullahgultekin/Muhabbet) | Kotlin end to end: Spring Boot modular monolith, Kotlin Multiplatform shared module, Compose Multiplatform client, KVKK focus, releases. |
| 5 | [ahmetabdullahgultekin/Mizan](https://github.com/ahmetabdullahgultekin/Mizan) | A public Python and FastAPI engine with verified counting methods and semantic search. Adds breadth outside identity. |
| 6 | [ahmetabdullahgultekin/btk-datathon-2026](https://github.com/ahmetabdullahgultekin/btk-datathon-2026) | External, measurable ML proof: private leaderboard 4 of 579, MSE 81.6322, with a readable notebook. |

Runner-ups: `biometric-processor` (face and voice ML service, linked from FIVUCSAS), `client-apps` (Android and desktop clients) and `spoof-detector` (presentation-attack research). Swap one in if the product family should dominate the pins.

## 3. Description and topics per pinned repository

All descriptions are English, under 160 characters, and name the stack only where it matters.

### Rollingcat-Software/FIVUCSAS

- Description, 139 of 160 characters: `Multi-tenant face and identity verification: OAuth2/OIDC, ten authentication methods, active liveness. Spring Boot, FastAPI, React, Kotlin.`
- Topics: `biometric-authentication`, `face-recognition`, `identity-verification`, `multi-tenant`, `oauth2`, `oidc`, `spring-boot`, `kotlin-multiplatform`

### Rollingcat-Software/identity-core-api

- Description, 128 of 160 characters: `Identity and OAuth2/OIDC backend for FIVUCSAS: multi-tenant RBAC, N-step MFA, account linking. Java 21, Spring Boot, PostgreSQL.`
- Topics: `spring-boot`, `java-21`, `oauth2`, `oidc`, `multi-tenancy`, `rbac`, `biometric-authentication`, `fivucsas`

### ahmetabdullahgultekin/Trainvoc

- Description, 118 of 160 characters: `Vocabulary learning ecosystem: Android app, React web multiplayer, Spring Boot server. Kotlin, Jetpack Compose, React.`
- Topics: `vocabulary`, `language-learning`, `android`, `jetpack-compose`, `spring-boot`, `react`, `kotlin`, `education`

### ahmetabdullahgultekin/Muhabbet

- Description, 113 of 160 characters: `Privacy-first, KVKK-oriented messaging platform: WebSocket chat, Compose Multiplatform client. Kotlin end to end.`
- Topics: `kotlin`, `kvkk`, `messaging`, `privacy`, `kotlin-multiplatform`, `compose-multiplatform`, `spring-boot`, `modular-monolith`

### ahmetabdullahgultekin/Mizan

- Description, 118 of 160 characters: `Quranic text analysis with verified letter, word and Abjad counts. Python, FastAPI, PostgreSQL, sentence-transformers.`
- Topics: `quran`, `nlp`, `text-analysis`, `abjad`, `python`, `fastapi`, `postgresql`, `islamic-studies`

### ahmetabdullahgultekin/btk-datathon-2026

- Description, 110 of 160 characters: `BTK Datathon 2026 solution: private 4/579, MSE 81.6322. Generator-aware features, BERTurk, 23-member stacking.`
- Topics: `kaggle`, `datathon`, `machine-learning`, `stacking`, `feature-engineering`, `berturk`, `tabular-regression`

## 4. Applying the settings

1. Set the bio, company, location and social links from section 1 in the GitHub profile settings.
2. Open the profile, choose "Customize your pins", and select the six repositories in section 2.
3. In each repository, set the description and topic list from section 3 through the About panel.
4. Keep the pins and the featured cards in `README.md` in sync when a project changes status.

## 5. Checks before publishing a pin

- Each pinned repository is public and not archived.
- Its README has a screenshot or diagram above the first paragraph.
- No pinned repository links a dead domain or a private repository.
- The FIVUCSAS status block and the Trainvoc and Muhabbet release tags are current.
