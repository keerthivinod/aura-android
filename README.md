# Aura

> **Aura is built on Buddy.** Aura is a modified version of **[Buddy](https://github.com/ghorbelhamdi/buddy-android)** (buddy-android) by **Hamdi Ghorbel** and its contributors, released as open source under the Apache License 2.0. Aura started from Buddy 2.9.0. Nearly everything in the app is their work: AI agents running on the phone, the phone tools, the built-in Linux, chats, voice input and output, scheduled tasks, the background browser and much more.
>
> Aura adds the changes listed below. Aura is not made or endorsed by Buddy's author. For Buddy itself, its documentation and its own releases, go to **[ghorbelhamdi/buddy-android](https://github.com/ghorbelhamdi/buddy-android)**.

## What Aura changed

Aura is maintained by [keerthivinod](https://github.com/keerthivinod). Its changes to Buddy 2.9.0:

- **Name and look:** the name Aura, a new icon, Aura purple as the accent. It installs as `app.aura.assistant`, so it sits beside Buddy if both are on one phone.
- **Memory across chats:** short notes agents keep about you and about their work, search in earlier chats, and a reminder to save after long tasks.
- **Skills that agents save**, archived when unused for 30 days.
- **The bubble's emotions:** eyes when it listens, a smile when a task is done, and more.
- **Hands-free voice:** the wake word "Hey Aura" (sherpa-onnx's on-device keyword spotter), listening again after a spoken reply, replies kept beside the bubble, a short version of long replies.
- **Live voice:** says why a call failed, uses Talk when ChatGPT refuses it, and resumes after a pause or a phone call.
- **Fixes:** Remote Control, SSH and the Codex session run once each, more checks in Check Aura, clearer safety messages for phone commands, and smaller fixes.
- **Updates** come from this repository's releases only.

Each release's notes list what changed in that version.

## Install and update

Download `aura.apk` from the [latest release](https://github.com/keerthivinod/aura-android/releases/latest). Aura checks this page once a day (Settings → Backup and about → Update notices) and offers new versions from here only. It never installs Buddy's releases. A separate notice tells Aura's developer when Buddy releases a new version.

Every release is signed with the same key, so it updates the installed app and keeps your chats, settings and sign-ins.

## Licence and credits

- **Buddy** by Hamdi Ghorbel and contributors: Apache License 2.0. Aura keeps that licence; see [LICENSE](LICENSE) and [NOTICE](NOTICE).
- The third-party components bundled with Buddy and Aura keep their own licences (listed in NOTICE and in the app under Settings → Open-source licences).
- The wake word uses [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) and its keyword model by k2-fsa (Apache License 2.0), downloaded when you turn it on.
