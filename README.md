<div align="center">

<img src="assets/cadetready-app-icon.png" alt="CadetReady official app icon" width="180" />

# CadetReady

### A structured preparation companion for aspiring cadet pilots

[![App Store](https://img.shields.io/badge/App%20Store-Download-0A66C2?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/tr/app/cadetready/id6775958771)
![Platform](https://img.shields.io/badge/Platform-iPhone-152238?style=for-the-badge&logo=apple&logoColor=white)
![Status](https://img.shields.io/badge/Status-Released-16845B?style=for-the-badge)

[English](README.md) · [Türkçe](README.tr.md) · [Privacy policy](https://github.com/AtillaPoyraz/cadet-ready-legal/blob/main/privacy-policy.html)

</div>

## Product overview

CadetReady is an independently developed iPhone application for candidates preparing for cadet pilot selection. It combines language practice, interview preparation, cognitive exercises and application organization into one product.

The project grew out of my own experience preparing for a career in aviation. My goal was to turn a fragmented preparation routine into a more structured and sustainable learning experience.

## Core capabilities

| Area | Experience |
| --- | --- |
| Speaking practice | Record a response, generate a transcript and receive AI-assisted formative feedback. |
| Interview practice | Rehearse aviation interview topics, including Crew Resource Management (CRM), motivation and teamwork. |
| Cognitive exercises | Practice memory, attention, reaction, spatial tracking and mental processing through short exercises. |
| Personalized preparation | Explore question collections relevant to a target airline and organize practice around goals. |
| Application management | Keep track of preparation steps and document checklists. |

## Engineering overview

CadetReady brings together device capabilities, remote content and a feedback workflow. The following is a **high-level functional architecture**, not a source-code or infrastructure diagram.

```mermaid
flowchart TD
    A["iPhone app"] --> B["Practice modules"]
    A --> C["Application tracking"]
    B --> D["Audio recording and transcription"]
    B --> E["Cognitive exercises"]
    B <--> F["Supabase question content"]
    D --> G["AI analysis service"]
    B --> G
    G --> H["Scores and formative feedback"]
    C --> I["Local preparation data"]
    E --> I
    A --> J["Apple in-app purchases"]
```

| Component | Purpose |
| --- | --- |
| iOS application | Mobile practice experience, progress and preparation modules |
| Speech recognition | Converts speaking responses to text for analysis |
| Supabase | Remote question-bank delivery and backend functions |
| AI analysis | Provides feedback and suggested improvements for practice answers |
| Local storage | Supports preparation history, preferences and exercise progress |
| Apple purchase flow | Supports optional Pro features |

## Product design decisions

- **Learning-oriented feedback:** analyses are intended to support practice, not to make hiring or flight-readiness decisions.
- **Modular preparation:** language practice, interview rehearsal, cognitive exercises and planning are separate activities within the same product.
- **Remote content:** question collections can be updated without requiring a new App Store binary for every content change.
- **Privacy awareness:** the application explains its use of speech recognition, AI analysis and service providers in its published privacy policy.

## Availability

CadetReady is available for iPhone on the [App Store](https://apps.apple.com/tr/app/cadetready/id6775958771). It is free to download and offers optional in-app purchases.

CadetReady is an independent preparation tool. It is not an official airline assessment, aviation qualification or guarantee of selection.

## About this repository

This repository is a public product and engineering showcase. It does not distribute the application's source code, proprietary question bank, backend configuration or internal credentials.

Developed by [Atilla Poyraz](https://github.com/AtillaPoyraz) — Computer Engineer, software developer and MSc student.

[LinkedIn](https://linkedin.com/in/atilla-poyraz-864406145/) · [App Store](https://apps.apple.com/tr/app/cadetready/id6775958771) · [Privacy policy](https://github.com/AtillaPoyraz/cadet-ready-legal/blob/main/privacy-policy.html)
