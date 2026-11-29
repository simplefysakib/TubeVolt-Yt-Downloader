# TubeVolt-Yt Downloader

**Android app:** TubeVolt

**Latest release:** 1.1.5 (version code 7)

TubeVolt is an Android media downloader with MP4 video and MP3 audio choices, YouTube playlist selection, and Instagram post/Reel extraction. This public repository contains the GitHub-flavor APK and supporting documentation only. Application source code is not published here, and the Appteka-only APK is distributed separately.

## Download

Get the signed APK from the [latest GitHub release](https://github.com/simplefysakib/TubeVolt-Yt-Downloader/releases/latest). The release is tagged `v1.1.5` and includes the APK and release notes.

TubeVolt 1.1.5 adds an **Images** choice for image URLs exposed by the extractor. For YouTube video links this is the available thumbnail image; for Instagram, the available post image or preview image is offered. This does not imply extraction of every carousel item or a full-resolution original where the platform only exposes a preview. Instagram metadata lookup now races yt-dlp against a bounded direct public-page parse so a faster successful response can be used. Login-only, private, rate-limited, or changing platform responses may still fail or take longer.

YouTube playlists can be expanded into separate video choices. Users can choose videos individually or select all, with a setting controlling the initial selection behavior. A local duplicate check and download prompt is also included. Media permissions and Android 14 partial access can limit which already-saved files the app can detect.

## Verification and signing

Both release variants built successfully. The GitHub and Appteka release unit-test suites each passed 17 tests with 0 failures and 0 errors. GitHub-flavor release lint completed with 0 errors and 175 warnings. No physical-device, emulator, live Instagram/YouTube download, or cross-platform audio-sync test was available for this release.

The 1.1.5 APK uses a newly generated release signing key. This is a signing-key rotation from earlier TubeVolt APKs. Android will generally reject an in-place update over an APK signed with the previous key; uninstalling the older app first may be necessary and can remove TubeVolt's local app data. The release key and password are not included in this repository or in the APK release assets.

## Quality and responsible use

Download media only when you own it, have permission, or have another valid legal basis. Do not use TubeVolt to bypass DRM, authentication, paywalls, or other access restrictions. The app is independent and is not affiliated with, endorsed by, or sponsored by YouTube, Google LLC, Instagram, or other content platforms. See [legal notices](LEGAL_NOTICES.md), [privacy notice draft](PRIVACY_POLICY_DRAFT.md), and [third-party notices](THIRD_PARTY_NOTICES.md).

This repository contains no application source code and provides no explicit software reuse license. Publishing the APK does not grant rights to third-party media or software.
