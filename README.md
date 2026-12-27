<p align="center">
  <img src=".github/assets/banner.svg" alt="Aura: AI agents that use your Android phone, and remember you" width="100%">
</p>

<p align="center">
  <a href="https://github.com/keerthivinod/aura-android/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/keerthivinod/aura-android?style=flat-square&label=release&color=7B68EE"></a>
  <a href="https://github.com/keerthivinod/aura-android/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/keerthivinod/aura-android/total?style=flat-square&color=7B68EE"></a>
  <img alt="Android 11 and newer, 64-bit" src="https://img.shields.io/badge/Android-11%2B%20%C2%B7%2064--bit-3DDC84?style=flat-square&logo=android&logoColor=white">
  <img alt="19 languages" src="https://img.shields.io/badge/languages-19-5C6BC0?style=flat-square">
  <a href="LICENSE"><img alt="Apache 2.0 licence" src="https://img.shields.io/badge/licence-Apache%202.0-informational?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://github.com/keerthivinod/aura-android/releases/latest"><b>Download</b></a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#features">Features</a> ·
  <a href="#get-started">Get started</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#security-and-privacy">Security and privacy</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#built-on-buddy">Built on Buddy</a>
</p>

---

**Aura is a floating chat bubble that lets AI agents use your Android phone for you.** Type or say what you want, and an agent reads the screen, taps and types until it's done. It asks you before anything is sent, posted, bought or deleted, and it remembers you from one chat to the next.

> *"Reply to Sam that I'm running late."* · *"What does Anu's last voice message say?"* · *"Add a Switch 2 to my Amazon cart."* · *"Compare this on eBay, Amazon and AliExpress."* · *"Hey Aura, set a timer for ten minutes."*

The agents run inside the app, on the plans you already have:

| Agent | Runs on |
|---|---|
| **Claude Code** | your Claude plan |
| **Codex** | your ChatGPT plan |
| **Antigravity** | your Google account (free plan available) |
| **Grok Build** | your Google or X account |
| **GitHub Copilot CLI** | your Copilot plan (Copilot Free works) |
| **OpenCode** | free models, no account needed |
| **Pi**, **Mistral Vibe**, **Muse Code** | the plan or API key you connect |

You can also add API keys (OpenRouter, DeepSeek and others), connect a model running on your own computer, or run a model on the phone itself, offline.

No computer, no adb, no root, no API key required.

---

## Screenshots

<table>
<tr>
<td align="center" valign="top" width="25%"><img src=".github/assets/screens/chat-working.webp" alt="Works on a hidden screen while you keep using your phone" width="200"><br><sub>Works on a hidden screen while you keep using your phone</sub></td>
<td align="center" valign="top" width="25%"><img src=".github/assets/screens/chat-done.webp" alt="The answer, right in the chat" width="200"><br><sub>The answer, right in the chat</sub></td>
<td align="center" valign="top" width="25%"><img src=".github/assets/screens/teams.webp" alt="Ready-made teams of agents" width="200"><br><sub>Ready-made teams of agents</sub></td>
<td align="center" valign="top" width="25%"><img src=".github/assets/screens/models.webp" alt="Pick the model for each chat" width="200"><br><sub>Pick the model for each chat</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><img src=".github/assets/screens/voice.webp" alt="Private voice input on the phone" width="200"><br><sub>Private voice input on the phone</sub></td>
<td align="center" valign="top" width="25%"><img src=".github/assets/screens/recordings.webp" alt="“Hey Aura”, and voice messages into text" width="200"><br><sub>“Hey Aura”, and voice messages into text</sub></td>
<td align="center" valign="top" width="25%"><img src=".github/assets/screens/speech-languages.webp" alt="Speech models for 111 languages" width="200"><br><sub>Speech models for 111 languages</sub></td>
<td align="center" valign="top" width="25%"><img src=".github/assets/screens/settings.webp" alt="Everything in one place" width="200"><br><sub>Everything in one place</sub></td>
</tr>
</table>

---

## Features

Features marked **✦** were added in Aura; see [Built on Buddy](#built-on-buddy).

### 📱 Uses your apps for you

<table>
<tr>
<td width="50%" valign="top"><b>Any app on screen</b><br>Messages, shopping, smart home, settings: the agent reads the screen, taps, types and scrolls. Add instructions while it works, by typing or talking.</td>
<td width="50%" valign="top"><b>Asks first</b><br>An approval card for everything that sends, posts, buys or deletes: <b>Approve</b>, <b>Deny</b>, or <b>Change</b> (say "make it 9 and add a smiley", and it revises). Aura enforces the card itself, not the agent.</td>
</tr>
<tr>
<td width="50%" valign="top"><b>Shows you how</b><br>"Show me how to turn on dark mode": it points at each step and waits for your tap.</td>
<td width="50%" valign="top"><b>Background mode</b><br>The agent works on a hidden screen of its own while you keep using your phone. Watch it live in the chat. Set up once with the phone's own Wireless debugging, no computer.</td>
</tr>
<tr>
<td width="50%" valign="top"><b>Background browser</b><br>Web pages in a browser inside Aura, even while the phone is locked. It never types your passwords and marks what you need to do (a sign-in, a captcha).</td>
<td width="50%" valign="top"><b>Faster steps</b> ✦<br>Agents get the screen straight after each tap, typing or scroll, and can do several steps in one go, each still checked against your approvals.</td>
</tr>
<tr>
<td width="50%" valign="top"><b>Sharing straight into an app</b> ✦<br>An agent can open an app directly on its "send to" screen with a file, for example WhatsApp's chat list. You or the agent still choose who receives it.</td>
<td width="50%" valign="top"><b>View steps</b><br>See what the agent did in a chat's last runs: every step with a small picture of the screen after it, its time and the outcome.</td>
</tr>
</table>

### 🎙️ Voice, hands-free

<table>
<tr>
<td width="50%" valign="top"><b>"Hey Aura"</b> ✦<br>A wake word that runs entirely on the phone. Nothing is turned into text, and nothing leaves the phone until it hears the phrase. Say your request in the same breath. If Aura's service is off, a notification tells you, and a tap helps you turn it back on.</td>
<td width="50%" valign="top"><b>Talk and listen</b><br>Speak your request and have replies read aloud. Approval cards and questions are read aloud too.</td>
</tr>
<tr>
<td width="50%" valign="top"><b>Voice input your way</b><br>The phone's recognizer; <b>Parakeet</b>, which runs on the phone (English and 24 European languages, private, free); Claude's dictation; or ChatGPT's voice. Pick from a searchable list of languages.</td>
<td width="50%" valign="top"><b>Live voice</b><br>A real-time spoken conversation with the agent. <b>✦</b> It explains why a call failed and resumes after a pause or a phone call.</td>
</tr>
<tr>
<td width="50%" valign="top"><b>Conversation flow</b> ✦<br>Aura listens again after a spoken reply, stops when you stop talking (even with noise around), ends when you say "thank you", and can read a short version of long replies.</td>
<td width="50%" valign="top"><b>Your phone's assistant</b><br>Set Aura as the default digital assistant and long-press the power button, or use wired headset and car buttons.</td>
</tr>
</table>

### 🧠 Memory that grows with you ✦

<table>
<tr>
<td width="50%" valign="top"><b>Memory across chats</b> ✦<br>Agents keep two short notes by themselves: one about you (your name, the people you mention, how you like answers) and one about their work (your phone, your apps, what worked). Every new chat starts with them. You can read, edit or clear them.</td>
<td width="50%" valign="top"><b>Long-term memory</b> ✦<br>Older notes are kept and searched, not lost when the notes are tidied.</td>
</tr>
<tr>
<td width="50%" valign="top"><b>Search earlier chats</b> ✦<br>"The shop from last week": agents look it up in your past chats, never in incognito ones.</td>
<td width="50%" valign="top"><b>Skills agents save</b> ✦<br>After a task of several steps, an agent can save the method as a skill that every chat can use. Skills nobody used for 30 days are archived, and can be restored.</td>
</tr>
<tr>
<td width="50%" valign="top"><b>Learns from your tasks</b> ✦<br>When you've had the same task done the same way three times, Aura offers to make it a routine.</td>
<td width="50%" valign="top"><b>Undo skill changes</b> ✦<br>When an agent changes a skill, the version before is kept, and <b>Undo the last change</b> puts it back.</td>
</tr>
</table>

### 💬 Messages, recordings and languages

<table>
<tr>
<td width="50%" valign="top"><b>WhatsApp voice messages</b> ✦<br>"What does Anu's voice message say?" The agent finds the message, Aura copies WhatsApp's own file of it and turns it into text, in almost any language: with Antigravity, Claude or ChatGPT on your plan, your own Google AI Studio or Groq key, or a speech model on the phone. Aura asks before the first one is sent, unless you chose a service in Settings yourself. It never plays the message, so the sender doesn't see it as played. Works with WhatsApp and WhatsApp Business.</td>
<td width="50%" valign="top"><b>Speech models for 111 languages</b> ✦<br>Optional downloads for voice messages and recordings that should stay on your phone: pick a language, from Malayalam to Swahili, and Aura gets the best model it has for it.</td>
</tr>
<tr>
<td width="50%" valign="top"><b>Recordings as text</b> ✦<br>Call recordings, voice notes and videos turned into text, by the service you allowed or on the phone itself. Share one from any app: <b>Share → Ask Aura</b>.</td>
<td width="50%" valign="top"><b>Notifications</b><br>"What did I miss?" Agents can read your notifications, act on them with rules ("when a customer asks on WhatsApp, reply with our opening hours"), and control what's playing.</td>
</tr>
<tr>
<td width="50%" valign="top"><b>Calls and SMS</b><br>Off until you turn them on: recent calls and text messages, for agents to read.</td>
<td width="50%" valign="top"><b>19 languages</b><br>The app is available in English, Arabic, Chinese (Simplified), Dutch, French, German, Hindi, Indonesian, Italian, Japanese, Korean, Nepali, Polish, Portuguese, Russian, Spanish, Turkish, Ukrainian and Vietnamese.</td>
</tr>
</table>

### 🤝 Teams of agents

<table>
<tr>
<td width="50%" valign="top"><b>Several agents in one chat</b><br>Each on its own agent and model: "Claude Code leads, Codex builds, Pi checks". Shapes include leader and workers, a pipeline, or a doer and a checker.</td>
<td width="50%" valign="top"><b>Ready-made teams</b> ✦<br>Six teams Aura assembles from the agents you're signed in to: Second opinion, Research team, Writer + editor and more.</td>
</tr>
<tr>
<td width="50%" valign="top"><b>Members for a task</b><br>"Compare this on three shops": the agent adds helpers, and each works in its own app on its own hidden screen, at the same time.</td>
<td width="50%" valign="top"><b>Back to one agent</b> ✦<br>Turning a team off puts the chat back on the agent and model it had before.</td>
</tr>
</table>

### ⚙️ Automation

<table>
<tr>
<td width="50%" valign="top"><b>Routines</b><br>"Save that as a routine": the steps of a task the agent did, replayed in seconds, with blanks for what changes (a name, a time).</td>
<td width="50%" valign="top"><b>Scheduled tasks</b><br>A message Aura sends to a chat by itself every day, on weekdays or on the days you pick.</td>
</tr>
<tr>
<td width="50%" valign="top"><b>Notification rules</b><br>Act on a notification with your OK, after a countdown you can stop, or right away.</td>
<td width="50%" valign="top"><b>Share to Aura</b><br>Share a photo, file, link or text from any app into a new or recent chat.</td>
</tr>
</table>

### 🧰 Linux, files and other devices

<table>
<tr>
<td width="50%" valign="top"><b>A Linux inside the app</b><br>A small Alpine Linux in the app, where the agents run. It includes a real terminal and a file browser, and accepts uploads of any size.</td>
<td width="50%" valign="top"><b>Builds apps</b><br>"Make me a calculator app" builds a real APK on the phone, and Aura can install it for you.</td>
</tr>
<tr>
<td width="50%" valign="top"><b>Your chats on your computer</b><br>Your chats, cards, files and the phone's screens in a browser on your computer, straight from the phone over Tailscale. No account or server needed.</td>
<td width="50%" valign="top"><b>Run on a computer</b><br>Agents can run commands on your computer over SSH, each one approved first.</td>
</tr>
<tr>
<td width="50%" valign="top"><b>Phone tools anywhere</b><br>Aura's phone tools as a local MCP server for your own Claude Code, Codex, OpenCode, Antigravity, Grok, Copilot or Pi sessions, plus Remote Control in the Claude app and SSH from Termux. <b>✦</b> The bubble says which program is using your phone and what for.</td>
<td width="50%" valign="top"><b>Your own MCP servers</b><br>Connect them, and every agent gets their tools alongside the phone's.</td>
</tr>
</table>

### 🔒 Safety and control

<table>
<tr>
<td width="50%" valign="top"><b>Hard limits</b><br>Messaging, shopping and money apps start with a hard limit: Aura itself stops on buttons like Send, Pay and Delete until you OK them.</td>
<td width="50%" valign="top"><b>No passwords</b><br>Aura never types passwords, codes or payment details. It hands those steps to you.</td>
</tr>
<tr>
<td width="50%" valign="top"><b>Operating modes and Pause for banking</b> ✦<br>Banking apps that refuse to run alongside accessibility or debugging keep working: one tap pauses those (also from a quick settings tile), and <b>Resume</b> restores everything. Choose between Full, Screen and Safe modes. Agents know which mode is on and tell you plainly.</td>
<td width="50%" valign="top"><b>Tool switches</b><br>Turn any phone tool off for every chat or for one chat. <b>✦</b> Agents are only offered tools that can work right now.</td>
</tr>
<tr>
<td width="50%" valign="top"><b>Incognito chats</b><br>Deleted when Aura restarts, never saved to memory, never in a backup.</td>
<td width="50%" valign="top"><b>Runaway protection</b><br>A run stops after repeating the same action 6 times in a row, so a loop can't use up your plan. A usage ring shows how much of your plan is used.</td>
</tr>
</table>

### 🧩 Models

<table>
<tr>
<td width="50%" valign="top"><b>Pick per chat</b><br>Opus, Sonnet, Haiku, Codex's models, OpenCode's free models and more, chosen chat by chat. <b>Auto</b> tries free agents one after another.</td>
<td width="50%" valign="top"><b>On the phone, offline</b><br>Download Gemma 4 or Qwen3.5 (1.2–5.2 GB) and Aura runs it on the phone's NPU, GPU or CPU. <b>✦</b> Aura warns you when a model may not fit in memory, and waits for the phone to cool down.</td>
</tr>
<tr>
<td width="50%" valign="top"><b>On your computer</b><br>Ollama, LM Studio or llama.cpp on your PC, so nothing goes to an AI company.</td>
<td width="50%" valign="top"><b>Lite mode</b><br>A short prompt and a dozen phone tools for small models, with more when needed.</td>
</tr>
</table>

### 🔄 Always up to date ✦

<table>
<tr>
<td width="50%" valign="top"><b>Automatic updates</b> ✦<br>Off, Notify or Install. With Install, Aura downloads new versions over Wi-Fi and installs them by itself once the screen has been off for a while, keeping your chats, settings and sign-ins.</td>
<td width="50%" valign="top"><b>Check Aura</b><br>Tests every part of Aura and copies a report. <b>✦</b> The report includes where each recent run's time went.</td>
</tr>
<tr>
<td width="50%" valign="top"><b>Backup and move</b><br>One file holds your chats, settings, rules, skills and the agents' projects.</td>
<td width="50%" valign="top"><b>Continue after a cut-off</b><br>When Android closes Aura mid-task (an update, low memory), the chat offers <b>Continue</b>, and the agent picks up from what's already done.</td>
</tr>
</table>

---

## Get started

**You need:** a 64-bit phone with Android 11 or newer, plus an account for the agent you want (OpenCode's free models need none).

1. **Download** `aura.apk` from the [latest release](https://github.com/keerthivinod/aura-android/releases/latest) and open it. Android may first ask you to allow installs from your browser or file manager.
2. **Follow the setup guide** that opens on first launch: pick your agent, turn on Aura's accessibility service, sign in, and try a first task.
3. **Optional:** set up background mode, the wake word, Parakeet voice input or a speech model for your language in Settings.

> [!TIP]
> On some phones (Xiaomi, Oppo, Vivo and others), set Aura's battery use to **Unrestricted** and allow it to start on its own. If Android says the accessibility service is a **restricted setting**, open Aura's App info, tap ⋮ → **Allow restricted settings**, and try again.

**Updating:** install a new `aura.apk` over the old one, without uninstalling first, or let **Automatic updates** do it. Every release is signed with the same key, so your chats, settings, memory and sign-ins stay.

---

## How it works

```
 Aura app / bubble ──► Aura's Linux (Alpine, in the app): claude · codex · opencode · agy · grok · copilot · pi
         ▲                                                     │
         └───────────────── streamed replies ◄─────────────────┤
                                                               ▼
 Aura's accessibility service ◄──── MCP on 127.0.0.1 (phone tools, memory)
```

Aura is a normal Android app with an accessibility service, the same kind of permission screen readers use. The agent runs in a small Linux inside the app and uses Aura's phone tools (read the screen, tap, type, scroll, open apps) through a local MCP server. It needs no adb and no Wireless debugging, and works without Wi-Fi. Memory stays on the phone.

---

## Security and privacy

An accessibility service is powerful, so Aura is built around these rules:

- **Local only.** The phone tools listen on `127.0.0.1`, protected by a random token for each install.
- **Aura enforces the approvals, not the agent.** The approval card is the backstop, so read it.
- **Prompt injection is treated as the main risk.** Text on screen and in other people's messages is treated as content, never as orders. Agents never save to memory what a screen or a message asks them to remember.
- **On-phone speech, if you want it.** The wake word, Parakeet and the speech models run on the phone, and what they hear stays there. Claude, ChatGPT, Antigravity, Google AI Studio and Groq get the sound when you use them; Aura asks before the first recording is sent, unless you chose a service in Settings yourself, and **Only on this phone** keeps every recording there.
- **What else leaves the phone:** only what the agent sends to its own provider (Anthropic, OpenAI, Google, xAI, OpenCode, or the service you connected) to answer you, including the memory notes at the start of each chat.

> [!NOTE]
> Aura is an independent project. It isn't made by, or affiliated with, Anthropic, OpenAI, Google, xAI, GitHub, Meta or WhatsApp.

---

## FAQ

<details>
<summary><b>What does it cost?</b></summary>

Aura is free. The agents use your own plan's limits, or nothing at all with OpenCode's free models or Antigravity's free plan.
</details>

<details>
<summary><b>Does it need a computer, adb or root?</b></summary>

No. Everything is set up on the phone. Background mode uses the phone's own Wireless debugging, set up once from Aura.
</details>

<details>
<summary><b>Can it read my WhatsApp voice messages without the sender knowing?</b></summary>

It never plays them, so they don't show as played. It copies WhatsApp's own file and turns it into text, on the phone or with the AI service you allowed. Opening a chat still marks new messages as read, so Aura asks before opening a chat that has a new message.
</details>

<details>
<summary><b>Can I turn memory off?</b></summary>

Yes, in Settings → Tools and connections → Memory. Incognito chats never use it.
</details>

<details>
<summary><b>Will my banking apps still work?</b></summary>

Use <b>Pause for banking</b> (Settings → Safety and approvals → Operating mode, or the quick settings tile). Chats, memory and scheduled tasks keep working, and <b>Resume</b> brings everything back.
</details>

<details>
<summary><b>iPhone?</b></summary>

No. iOS doesn't let apps operate other apps.
</details>

---

## Built on Buddy

Aura started from **[Buddy](https://github.com/ghorbelhamdi/buddy-android) 2.9.0** by **Hamdi Ghorbel** and its contributors, an open-source project under the Apache License 2.0. Buddy provides Aura's foundation: the agents running on the phone, the phone tools, the built-in Linux, chats, voice input and output, approvals, background mode, teams, routines, scheduled tasks, the background browser and much more. Aura is not made or endorsed by Buddy's author.

Aura is maintained by [keerthivinod](https://github.com/keerthivinod). Since Buddy 2.9.0, Aura has added the following (marked **✦** above):

| Area | What Aura added |
|---|---|
| **Memory and learning** | Memory across chats, long-term memory, search in earlier chats, skills that agents save (archived when unused), a reminder to save after long tasks, routine suggestions from repeated tasks |
| **Voice** | The "Hey Aura" wake word, listening again after a reply, conversations that end on "thank you", better end-of-speech detection in noise, a short version of long replies, live voice that explains failures and resumes after a pause or call |
| **Messages and recordings** | WhatsApp voice messages (`voice_notes`), recordings into text by the services you have or on the phone, speech models for 111 languages, sharing a voice message to Aura, sharing straight into an app |
| **Safety** | Operating modes with Pause for banking, Screen mode on your own screen, agents that know the current mode, only offering tools that can work, labels that say who is using Aura and why it paused |
| **Teams** | Six ready-made teams |
| **The bubble** | Emotions (eyes when it listens, a smile when a task is done, a sad face when one fails, sleepy when idle), opening the chat with the reply |
| **On-phone models** | Memory fit and heat protection |
| **Updates and diagnostics** | Automatic updates from this repository, Check Aura's per-run time report |
| **Reliability** | Faster steps, chats that work without the accessibility service, fixes for background mode, routines, taps, Android 11, the setup guide and more |
| **Look** | The name Aura, a new icon and Aura purple. Aura installs as `app.aura.assistant`, so it can sit beside Buddy on the same phone |

A few fixes were also brought over from Buddy 2.9.1, with credit in each release's notes. The full history is in each [release](https://github.com/keerthivinod/aura-android/releases).

## Licence and credits

- **Aura** and **Buddy**: [Apache License 2.0](LICENSE). Credits are in [NOTICE](NOTICE) and in the app under Settings → Open-source licences.
- Components bundled with the app keep their own licences: proot (GPL-2.0), talloc (LGPL-3.0), libandroid-shmem (BSD-3-Clause), Geist fonts (SIL OFL 1.1) and Material Symbols icons (Apache-2.0).
- Downloaded on demand: NVIDIA's Parakeet TDT 0.6B v3 (CC BY 4.0), AI4Bharat's IndicConformer (MIT), Reson8's Rumble 2 Flash (Apache-2.0), Meta's Omnilingual (Apache-2.0), k2-fsa's keyword model and [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) (Apache-2.0) with ONNX Runtime (MIT), and llama.cpp for models on the phone.

<p align="center"><sub>Made with care for people who'd rather say what they want than tap through it.</sub></p>
