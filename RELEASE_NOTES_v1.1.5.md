# TubeVolt 1.1.5 — version code 7

## What changed

The download options screen now exposes an **Images** section. It offers the best available extractor thumbnail/image URL as a separate image-only download. On YouTube video links, this is the thumbnail image. On Instagram, it is the image or preview URL made available by yt-dlp or the public post page. Carousel-wide extraction and an original-resolution image are not guaranteed when the extractor only exposes a preview.

Instagram metadata fetching now runs yt-dlp extraction and a bounded public-page metadata parse concurrently, returning the first result that contains a usable video, audio, or image option. The direct-page client uses shorter connection/read bounds to avoid leaving a slow request blocking the UI. This is a best-effort speed improvement; it does not guarantee instant responses or success for private, login-only, rate-limited, removed, or otherwise unavailable posts.

The image download path streams the image directly, preserves the detected image extension, reports progress, rejects HTML login/error pages masquerading as images, and refreshes an expired image URL once where possible. The playlist picker also uses the AndroidX-compatible tint attribute so release lint no longer reports an error.

## Verification

- `testGithubReleaseUnitTest`: 17 tests, 0 failures, 0 errors.
- `testApptekaReleaseUnitTest`: 17 tests, 0 failures, 0 errors.
- `lintGithubRelease`: completed successfully, 0 errors and 175 warnings.
- `assembleGithubRelease assembleApptekaRelease`: completed successfully.
- APK metadata verified as `1.1.5` / version code `7`; both APKs verify with APK Signature Scheme v2.
- New release certificate SHA-256: `103cca4bdef69fe396fbe1c11c39deb0402f521dbdc05f661ddda7d9b4695ad7`.

## Important installation note

This release uses a new signing key instead of the key used for prior releases. Android generally prevents installing this APK as an in-place update over an older TubeVolt APK signed by the prior key. Users may need to uninstall the earlier app first; this can erase TubeVolt's app-private settings and download history. Files already saved to shared Downloads storage are separate from that app-private data. The private key and its password are intentionally not published with this public repository.

## Testing boundary

Verification covered JVM unit tests, release lint, compilation, APK packaging, version metadata, and APK signatures. It did not include a physical device or emulator, live YouTube/Instagram image and video downloads, or audio synchronization checks across supported extractor sites. Extractor behavior and media availability can change independently of TubeVolt.
