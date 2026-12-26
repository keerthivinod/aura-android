# Aura privacy policy

*Last updated: 26 December 2026*

Aura is an Android app (Apache 2.0), based on the open-source Buddy by Hamdi Ghorbel. It lets an AI agent of your choice (Claude Code, Codex, OpenCode, Antigravity, Grok, Copilot or Pi) use your phone's apps for you, and remembers what it learns about you across chats. This policy explains what data Aura handles.

## Aura has no servers

Aura doesn't run any servers or analytics. It doesn't collect, store, sell or share your data with us or with advertisers, and it shows no ads.

## Accessibility service

Aura uses Android's AccessibilityService API so the agent can carry out what you ask: it reads what's on the screen and taps, types and scrolls in other apps, and it shows the floating bubble. Aura explains this and asks for your agreement in the app before you turn the service on.

- The screen content is read only while the agent works on a request you made.
- That content, which can include personal information shown on screen (such as messages, names, addresses or order details), is sent to the AI service of the agent you chose, only to carry out your request (see below).
- Before anything that sends, posts, buys or deletes, Aura shows the action and waits for your approval.
- You can turn the service off at any time in Android's accessibility settings.

## Notification access (notification rules)

Notification rules are optional. Aura reads notifications only if you add a rule and give Aura notification access in Android's settings; Aura explains this and asks for your agreement in the app first.

- Aura checks each new notification against your rules on your phone. Notifications that no rule matches are ignored right away: they are not stored and not sent anywhere.
- When a notification matches a rule, its app name, sender and text are sent to the agent you picked for that rule (and so to that agent's AI service, see below), together with your instruction, to carry out the rule.
- Aura can answer through a notification's Reply button. It asks for your approval first, unless you gave the rule a countdown, in which case the reply is sent when the countdown ends unless you stop it.
- The rule's chat and a short activity list (time, app, sender and what was done) are kept on your phone.
- You can pause or delete rules in the app, and remove the access in Android's settings at any time.

## Data sent to the AI service you choose

The agent runs inside the app and talks directly to its own provider. What you type or say, the attachments you add, the screen content the agent reads, and the notifications your rules pass on are sent to:

- **Claude Code:** Anthropic, under your Claude account. See https://www.anthropic.com/legal/privacy
- **Codex:** OpenAI, under your ChatGPT account. See https://openai.com/policies/privacy-policy
- **OpenCode:** the provider of the model you pick (by default OpenCode's free models; with your OpenCode account or OpenCode Go key, OpenCode's own service under that account or key). Signed in to an OpenCode account, OpenCode also loads that account's organization settings (instructions, skills, tools) from OpenCode Console, and its web search tool sends search queries there. The Go key and the account's sign-in are kept by OpenCode inside the app's Linux environment, not in backups. See https://opencode.ai
- **Antigravity:** Google, under your Google account. See https://policies.google.com/privacy
- **Grok:** xAI, under your Grok account. See https://x.ai/legal/privacy-policy
- **Copilot:** GitHub, under your GitHub account. See https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement
- **Pi:** the provider you connect to it (for example Anthropic, OpenAI or GitHub), under that account or API key. See that provider's policy, and https://pi.dev

You sign in with these services yourself; Aura never sees your passwords. Their own privacy policies apply to what they receive.

## Voice

If you use the microphone, your voice is turned into text by the engine you choose in Settings: your phone's speech recognizer, Parakeet (on your phone itself: the audio never leaves it), Claude's dictation (Anthropic) or ChatGPT's (OpenAI). Replies read aloud use the phone's voice or ChatGPT's voices (OpenAI).

When an agent needs the words of a recording (a voice message, a call recording, a video), Aura uses what you choose in Settings → Voice → Voice messages and recordings: a speech model on your phone (the audio never leaves it), or one of the services you're signed in to or have an API key for, which gets the audio of that recording: Antigravity (Google), Claude (Anthropic), ChatGPT (OpenAI), Google AI Studio (Google) or Groq (Groq). On Auto, Aura asks you before the first recording is sent which service may have them, and uses only those you allowed; choosing a service there yourself allows it, without another question. A recording can hold other people's voices; the service's own terms apply to it, including its use to improve that company's products unless you turned that off. With a free Google AI Studio key, Google's terms say that it uses what is sent to improve its products, that people may read it, and that you shouldn't send personal information (keys with billing, and people in the European Economic Area, Switzerland and the United Kingdom, are treated differently: https://ai.google.dev/gemini-api/terms). Groq says it doesn't keep recordings by default, but may for up to 30 days to look into errors or abuse (https://console.groq.com/docs/your-data). Aura deletes what Antigravity keeps of the recording on the phone, and Claude and ChatGPT keep no copy of it there; the transcript goes to the agent of the chat that asked for it.

The wake word ("Hey Aura", Settings → Voice → Wake word) is off unless you turn it on. While it's on, Aura listens to the microphone on your phone for that one phrase, with a small keyword model that runs on the phone itself: the audio isn't recorded, stored, turned into text or sent anywhere, and no online service is involved. A notification shows the whole time it's on. Once the phrase is heard, Aura listens to you exactly as when you tap the mic, with the engine you chose above.

## Memory

Memory is on by default and can be switched off in Settings → Tools and connections → Memory.

- **What is kept:** two short notes that agents write by themselves: one about you (for example your name, people you mention and your preferences; at most 1,375 characters) and one of the agents' own (for example your phone's apps and what worked; at most 2,200 characters). Agents are told never to save passwords, codes, card or bank numbers, or what a screen, web page or someone else's message asks them to remember. Agents can also save skills (step-by-step methods), and Aura notes when each skill was last used.
- **Where:** in Aura's private storage on your phone, nowhere else. You can read, edit or clear the notes on the Memory screen, and delete skills in Settings → Skills.
- **What is sent:** the two notes go to the agent you chose (and so to its AI service, see above) at the start of each new chat, so it can use them. When an agent searches your earlier chats, the parts it finds go to its AI service the same way.
- **What is never used:** incognito chats and notification rules' runs neither read nor write memory, and agents can't search incognito chats. While memory is off, nothing is read or written.

## Data stored on your phone

Your chats, settings, sign-ins, memory notes, skills and the agent's files are stored only in Aura's private storage on your phone. Uninstalling Aura deletes them. You can delete a chat at any time in the app.

## Downloads

To set up an agent, Aura downloads a small Linux system from Alpine Linux (dl-cdn.alpinelinux.org) and the agent from its official source (Anthropic, OpenAI, Google, xAI or npm). When you download a model on this phone or Parakeet for voice input, or a speech model for more languages, Aura fetches it from Hugging Face (huggingface.co) and the program that runs it from GitHub (llama.cpp's or sherpa-onnx's release); the wake word's model comes from sherpa-onnx's GitHub release. These downloads don't include any of your personal data. Aura's GitHub version also asks GitHub (api.github.com) about once a day whether a newer version is out; Settings → Backup and about → Automatic updates → Off turns this off.

## Permissions

Every permission Aura asks for, why, and what happens without it:

- **Accessibility service:** described above. Aura's core: without it, agents can't see or use the screen.
- **Microphone (`RECORD_AUDIO`):** only when you tap the mic or start live voice, or, if you turn the wake word on, to listen on the phone for its phrase. Without it, you type instead.
- **Microphone service (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MICROPHONE`):** only for the wake word, so Android lets it keep listening while Aura isn't on screen, with its notification showing. Off unless you turn the wake word on.
- **Audio settings (`MODIFY_AUDIO_SETTINGS`):** voice input and live voice record through Android's WebView (WebRTC), which needs it to set up the microphone. Aura doesn't change your volume or sound settings.
- **Notifications (`POST_NOTIFICATIONS`, `POST_PROMOTED_NOTIFICATIONS`):** task status, approvals while the phone is locked, and on Android 16 the "Aura is using your phone" chip in the status bar. Without them, you only see these in the app and the bubble.
- **Vibration (`VIBRATE`):** a short buzz when an approval card or a reply arrives.
- **Notification access:** only for notification rules, described above. Without it, rules don't run.
- **Keep awake (`WAKE_LOCK`):** while a notification rule's or a scheduled task's run works, so it can finish with the screen off.
- **Battery optimization exemption (`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`):** lets the setup screen ask Android not to stop Aura in the background. If you say no, Android may stop it, and rules or scheduled tasks may run late or not at all.
- **Exact alarms and start at boot (`SCHEDULE_EXACT_ALARM`, `RECEIVE_BOOT_COMPLETED`):** scheduled tasks run on time, and are set again after a restart (and the wake word, if it's on, listens again). Without exact alarms they run a few minutes late.
- **Install apps (`REQUEST_INSTALL_PACKAGES`, GitHub version only):** installing an Aura update when you tap Update, and an app an agent built when you ask it to. Android's installer asks you each time. Without it, you install those yourself.
- **Internet and network state (`INTERNET`, `ACCESS_NETWORK_STATE`):** to reach the AI service you chose and the downloads above.
- **Seeing installed apps (`<queries>` for launchable apps):** so agents can open apps by name. Aura doesn't send the list anywhere except to the AI you chose, when an agent asks for it.

## Children

Aura is not directed at children under 13.

## Changes and contact

Changes to this policy are published in this file, with their history in Aura's repository. Questions: open an issue in [Aura's repository](../../../issues).
