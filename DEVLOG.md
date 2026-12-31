# Development log · CadetReady

[Project overview](README.md) · [Türkçe](DEVLOG.tr.md)

## 31 December 2026 — Expanded psychometric and aviation training

The private feature branches now contain a 14-exercise psychometric center, expanding the five original engines with multitasking, four spatial exercises and four memory exercises. 3D Mental Rotation was refined for phone readability; Auditory Memory uses on-device English speech synthesis.

- 60 CRM scenarios across six competencies.
- AI-assisted board interview with 18 bilingual prompts and adaptive follow-ups.
- Aviation English: 72 vocabulary terms, 24 listening items and 18 speaking exercises.
- Technical Center: 36 lessons and 144 questions; session and incorrect-answer review.
- Separate exercise/session engines and catalog validation checks preserve modularity.

**Verification:** Feature branches and latest technical-center snapshot were inspected on GitHub. The developer reported earlier device checks and static validation; full validation of the latest integrated build, StoreKit behavior and App Store release remains pending. No new runtime tests were performed for this showcase update.

**Next:** Complete device regression, accessibility and audio checks; validate integration and prepare a release.

## 31 December 2026 — Psychometric Preparation Center (development build)

The current source introduces an airline-oriented educational guide library alongside the five existing interactive exercise engines. Guides support search, filtering and target prioritization; they lead into the current exercise and Pro access flows without altering persisted scores or the SwiftData schema.

The public showcase was refreshed from the current source architecture, covering native persistence, question caching, speech and AI consent, purchase handling and the independent validation checks. The developer reported building the updated app and trying it on a physical iPhone. The public showcase does not independently verify a new App Store release or full regression test coverage.

**Next sprint:** Design and validate an original interactive multitasking exercise, separate from the educational multitasking guide.
