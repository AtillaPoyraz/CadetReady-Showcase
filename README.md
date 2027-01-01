<div align="center">

<img src="assets/cadetready-app-icon.png" alt="CadetReady official app icon" width="180" />

# CadetReady

### A structured preparation companion for aspiring cadet pilots

[![App Store](https://img.shields.io/badge/App%20Store-Download-0A66C2?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/tr/app/cadetready/id6775958771)
![Platform](https://img.shields.io/badge/Platform-iPhone-152238?style=for-the-badge&logo=apple&logoColor=white)
![Status](https://img.shields.io/badge/Status-Released-16845B?style=for-the-badge)

[English](README.md) · [Türkçe](README.tr.md) · [Development log](DEVLOG.md) · [Privacy policy](https://github.com/AtillaPoyraz/cadet-ready-legal/blob/main/privacy-policy.html)

</div>

## Product overview

CadetReady is an independently developed native iPhone application for aspiring cadet pilots. It brings English speaking practice, interview rehearsal, cognitive skill exercises, aviation technical learning and application planning into a structured preparation experience.

The project originated in my own aviation career preparation. Rather than presenting a collection of unrelated tests, CadetReady connects a candidate's airline target, daily preparation goals, practice history and application milestones.

> CadetReady is available on the App Store. This showcase also documents the 2.0 release candidate (1 January 2027); availability of the new features in the store version has not been verified.

## Major Update — CadetReady 2.0

**Release candidate · 1 January 2027**

CadetReady 2.0 brings the expanded training centers into a more structured, personalized preparation experience. Beyond individual exercises, the candidate can review practice coverage, decide what to study next and track progress locally.

| New experience | What it adds |
| --- | --- |
| Cadet Readiness | Six practice domains: psychometrics, board interview, CRM, Aviation English, technical knowledge and speaking. Separates unmeasured domains from actual zero scores and shows coverage. |
| Personal Study Plan | 7-, 14- or 30-day plans, optional exam date, 10–90 minute daily goals and performance-informed priorities. Completion is manually tracked; planned time is not measured usage. |
| Performance Analytics | Native Swift Charts with 7/30-day history, comparable personal records and progress; unlike results are not combined into misleading comparisons. |
| Assessment Day | Seven-stage practice session with pause/resume and completed-session reporting. |
| Adaptive Training | Local recommendations across nine eligible training-mode exercises; conservative progression based on comparable results, with free Cube Tracking fallback. |
| Free and Pro experience | Four training centers, clearer free practice and allowance paths, localized StoreKit pricing, billing-period information and purchase restoration. |

**Release engineering:** The 2.0 candidate includes explicit client-side consent checks before AI requests and before accepting responses. A standalone validation runner defines 19 check invocations plus unsigned Debug/Release builds. The release branch preserves existing identifiers, persistence schema and purchase configuration by design; upgrade behavior and real StoreKit/backend checks still require verification.

These are features in the private release-candidate source, not a claim that the new version is approved or live. Practice scores are personal learning indicators, not standardized airline selection scores.

## CadetReady 2.0 — App screenshots

Store preview artwork based on real app screens (Turkish interface). Select any image to enlarge. These visuals illustrate the 2.0 development build; they do not establish App Store approval or release.

<p align="center">
  <a href="assets/screenshots/01-Psikoteknik.jpg"><img src="assets/screenshots/01-Psikoteknik.jpg" alt="Psychometric Center" width="155" /></a>
  <a href="assets/screenshots/02-Mental-Rotation.jpg"><img src="assets/screenshots/02-Mental-Rotation.jpg" alt="3D Mental Rotation" width="155" /></a>
  <a href="assets/screenshots/03-Multitasking.jpg"><img src="assets/screenshots/03-Multitasking.jpg" alt="Multitasking" width="155" /></a>
  <a href="assets/screenshots/04-Assessment-Day.jpg"><img src="assets/screenshots/04-Assessment-Day.jpg" alt="Assessment Day" width="155" /></a>
  <a href="assets/screenshots/05-AI-Kurul.jpg"><img src="assets/screenshots/05-AI-Kurul.jpg" alt="AI Board Interview" width="155" /></a>
</p>

<p align="center">
  <a href="assets/screenshots/06-Teknik-Egitim.jpg"><img src="assets/screenshots/06-Teknik-Egitim.jpg" alt="Technical Education" width="155" /></a>
  <a href="assets/screenshots/07-Aviation-English.jpg"><img src="assets/screenshots/07-Aviation-English.jpg" alt="Aviation English" width="155" /></a>
  <a href="assets/screenshots/08-Calisma-Plani.jpg"><img src="assets/screenshots/08-Calisma-Plani.jpg" alt="Personal Study Plan" width="155" /></a>
  <a href="assets/screenshots/09-Hazirlik-Analizi.jpg"><img src="assets/screenshots/09-Hazirlik-Analizi.jpg" alt="Readiness Analysis" width="155" /></a>
  <a href="assets/screenshots/10-Basvuru.jpg"><img src="assets/screenshots/10-Basvuru.jpg" alt="Application Tracking" width="155" /></a>
</p>

## Preparation experience

| Module | What candidates can do |
| --- | --- |
| Speaking | Record spoken English answers, review transcription and receive AI-assisted practice feedback and improvement suggestions. |
| Interview | Rehearse motivation, teamwork and Crew Resource Management (CRM) topics from an airline-oriented question collection; review previous attempts. |
| Technical learning | Study aviation concepts, check understanding with quizzes, draft explanations and practice describing a concept aloud in English. |
| Cognitive training | Practice 14 interactive exercises in the development build and track personal attempts over time. |
| Daily preparation | Set a target airline and practice preference, complete daily missions and optionally enable reminders. |
| Application | Follow preparation stages, organize document checklists and review progress. |

## Development spotlight — Psychometric Preparation Center

The latest feature-development snapshot (31 December 2026) brings the center to **14 interactive exercises**, with separate guides for Turkish Airlines, Pegasus, SunExpress, AJet and general preparation. The exercises are original learning tools, not replicas of airline selection tests.

| Training area | Interactive exercises |
| --- | --- |
| Core (5) | Cube Tracking, Memory Grid, Mental Arithmetic, Reaction Test, Attention Grid |
| Divided attention (1) | Multitasking |
| Spatial awareness (4) | 3D Mental Rotation, Spatial Orientation, Instrument Interpretation, Heading Calculation |
| Memory (4) | Number Memory, Auditory Memory, N-Back, Sequence Memory |

**3D mental rotation:** interpret and mentally rotate three-dimensional cube arrangements. The visual presentation was refined for readability on iPhone during development.

**Auditory memory:** hear English numbers and letters through on-device speech synthesis before entering the sequence; no microphone or external speech API is needed for this exercise.

Independent exercise engines separate generation, rules and scoring from the SwiftUI presentation. Saved attempts support personal review; scores are not official aviation aptitude scores. Guides and Cube Tracking are free in the development design; other exercises use the existing Pro access flow.

## Expanded aviation preparation

| Module | Development content |
| --- | --- |
| CRM Training | 60 original scenarios across 6 competencies; practice and balanced simulations with feedback. |
| AI-assisted Board Interview | 18 bilingual base prompts across motivation, CRM and technical topics; adaptive follow-up questions and structured practice feedback. |
| Aviation English | 72 vocabulary terms, 24 listening items and 18 speaking exercises across 6 categories. |
| Technical Center | 36 lessons and 144 quiz questions across 7 categories; targeted sessions, incorrect-answer review and progress. |

Content counts reflect catalog definitions and test assertions in the private development snapshot, not the current App Store version. Practice and feedback are educational, not professional proficiency certification.

## Engineering architecture

The following is a high-level view of the actual native application structure. It deliberately excludes private source code, question content, endpoints and credentials.

```mermaid
flowchart TD
    A["SwiftUI · onboarding and main navigation"] --> B["Dashboard and daily missions"]
    A --> C["Speaking and interview"]
    A --> D["Skills and psychometric guides"]
    A --> E["Technical learning"]
    A --> F["Application and profile"]
    C --> G["AVFoundation / Apple Speech"]
    G --> H["Transcription"]
    H --> I["AI consent and analysis service"]
    I --> J["Validated practice feedback"]
    C <--> K["Supabase question content"]
    K --> L["Local question cache"]
    D --> M["Independent exercise engines"]
    B --> N["SwiftData · local progress"]
    J --> N
    M --> N
    F --> N
    E --> O["Local technical-learning progress"]
    A --> P["StoreKit · optional Pro access"]
    B --> Q["UserNotifications · optional reminders"]
    N --> R["Local readiness and performance analytics"]
    R --> S["Personal plan and adaptive recommendation"]
```

| Engineering layer | Implementation |
| --- | --- |
| Native interface | Swift and SwiftUI; four main product areas with dedicated training routes. |
| Persistence | SwiftData models for user profile, daily missions, speaking/interview attempts, skills results, document checklist and process steps; local preferences and technical quiz progress. |
| Question content | Supabase-backed question delivery, a local cache and cancellation-aware fetches. |
| Speaking pipeline | AVFoundation recording, Apple Speech transcription, consent-controlled AI analysis, typed responses and response validation. |
| Cognitive engines | Separate exercise state and scoring for attention, memory, arithmetic, reaction, multitasking and spatial awareness. |
| Product access | StoreKit purchase and restoration flows, entitlement checks and free-usage allowance management. |
| Reminders | Optional local notifications supporting a consistent study routine. |

### Data and feedback workflow

```mermaid
flowchart LR
    A["Practice question"] --> B["Record and transcribe"]
    B --> C["Review / consent"]
    C --> D["AI-assisted analysis"]
    D --> E["Validate response"]
    E --> F["Feedback and improvement"]
    F --> G["Local attempt history"]
    G --> A
```

The feedback workflow is intended for formative study, not selection decisions or professional aviation assessment. AI can make mistakes, including on technical topics; learners should verify important information against authoritative references.

## Engineering quality and product decisions

- **Modular implementation:** Separate learning content, native views, persistence, remote services and exercise engines.
- **Preserve existing progress:** The psychometric guide library is separate from persisted exercise records; the new guide experience does not require a new scoring schema.
- **Resilient question delivery:** Cache available question collections and avoid applying stale responses when the selected target changes.
- **Privacy and consent:** The application presents consent before AI analysis and links to its published privacy policy. No private implementation details are distributed here.
- **Verification:** The development source contains independent checks for analysis response validation, free-usage renewal behavior and psychometric guide coverage/access rules. These are documented checks, not a claim of continuous integration or complete device test coverage.

## Current direction

- **Available:** iPhone application distributed through the App Store.
- **2.0 release candidate:** Expanded training centers, personalization, performance analytics, Assessment Day and membership experience.
- **Next:** Release-candidate checks, device and sandbox validation; store approval/rollout not yet verified.

## Technology stack

![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white) ![SwiftUI](https://img.shields.io/badge/SwiftUI-007AFF?style=flat-square&logo=swift&logoColor=white) ![SwiftData](https://img.shields.io/badge/SwiftData-147EFB?style=flat-square&logo=apple&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white) ![StoreKit](https://img.shields.io/badge/StoreKit-152238?style=flat-square&logo=apple&logoColor=white) ![Apple Speech](https://img.shields.io/badge/Apple%20Speech-152238?style=flat-square&logo=apple&logoColor=white)

## Availability and limitations

CadetReady is available for iPhone on the [App Store](https://apps.apple.com/tr/app/cadetready/id6775958771). It is free to download with optional in-app purchases.

CadetReady is independent of airlines and assessment providers. Its exercises and guides are not official or replicated selection tests, do not establish flight readiness and do not guarantee recruitment success. Candidates should prioritize current official recruitment information and their own invitations.

## About this repository

This public showcase documents the product and its engineering approach. Application source code, proprietary question content and private backend configuration remain in separate private development resources.

Developed by [Atilla Poyraz](https://github.com/AtillaPoyraz) — Computer Engineer, independent software developer and MSc student.

[LinkedIn](https://linkedin.com/in/atilla-poyraz-864406145/) · [App Store](https://apps.apple.com/tr/app/cadetready/id6775958771) · [Privacy policy](https://github.com/AtillaPoyraz/cadet-ready-legal/blob/main/privacy-policy.html)
