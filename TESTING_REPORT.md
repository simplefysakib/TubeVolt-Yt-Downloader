# TubeVolt-Yt Downloader — release verification

**Verification date:** 29 November 2026

**APK display name:** TubeVolt

**Version:** 1.1.5 (version code 7)

## Build, tests, and Lint

Both GitHub and Appteka release APKs were rebuilt and verified. Each flavor ran 17 unit tests with 0 failures, 0 errors, and 0 skipped tests. GitHub release Lint completed with **0 errors and 175 warnings**; the warnings remain for future maintenance review. Both APKs report version 1.1.5 / code 7 and verify with APK Signature Scheme v2 using the newly generated release certificate.

## Reviewed behavior

The release adds image-only download options from extractor-provided URLs: YouTube video links expose their available thumbnail, while Instagram may expose a post image or preview. It also races Instagram yt-dlp extraction with a bounded direct public-page metadata parse. These are code paths covered by review and related unit checks, not live-network guarantees. The existing YouTube playlist selection, duplicate check, save-before-ad behavior, and foreground download flow remain present.

## Device-test limits

No Android device or emulator was attached. Installation/update, Recents-swipe continuation, process-death recovery, runtime UI, live YouTube/Instagram image or video downloads, MP3/MP4 processing, audio synchronization, ad timing, notifications, power-management behavior, and store compatibility were **not** tested on-device. The unit tests do not exercise the service lifecycle, Unity Ads callbacks, or real downloads end-to-end.

Android force-stop / Active apps Stop cannot be overridden. Device-maker task killers, power loss, network loss, and storage errors can interrupt work; in some cases, reopening the app may be required to resume. These checks do not guarantee that every download or device will work without issues.
