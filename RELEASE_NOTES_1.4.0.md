# ChronoBible 1.4.0 Release Notes

**Release identity:** ChronoBible 1.4.0  
**Package:** `com.cronobible.app`  
**Android versionCode:** 10400  
**Date:** 2026-11-28 (Africa/Lagos)

## Highlights

- **Read Aloud repaired:** Hardened browser and Cordova WebView speech handling with state sync, chunked playback lifecycle, pause/resume/stop controls, navigation interruption handling, and unsupported-state reporting. Cordova native TTS plugin is detected when present; WebView speechSynthesis fallback remains.
- **Multi-verse highlighting:** Continuous range selection with explicit selection mode, colour application/removal, persistence in local storage, and preservation/migration of existing single-verse highlights.
- **Explore:** New Explore destination with Highlights (grouped by colour, filter, reference/text preview, navigate to source, remove) and Background (full unobstructed Genesis-to-Revelation illustration, contain/aspect-preserved, zoom/pan/close/Escape).
- **Report Issue / Send Feedback:** Compact Settings entry opens in-app form with Problem/Feedback categories, validation, submission/progress/success/failure states, duplicate-success guard, minimal diagnostics metadata, and configured-endpoint-only real submission (no fake success).
- **Responsive desktop layout:** Generous desktop/laptop widths while preserving readable scripture line lengths and conservative mobile/tablet behavior.

## Verification

- Automated: `vitest` 4 files / 14 tests passed; `tsc --noEmit` (web, data) passed; web production build passed.
- Browser/headless checks: responsive container classes rendered; screenshots captured at 390/1440/1920 widths for representative pages. Full interactive GUI/audio verification remains manual.
- Android: Cordova prepare/build/signing verification pending Captain/Number One signing handover; no physical-device audio verification claimed.

## Privacy / release notes

- Website remains public; application source/APK distribution remains private per established process.
- No secrets committed. Android signing performed only via secure local prompt by Captain/Number One.
