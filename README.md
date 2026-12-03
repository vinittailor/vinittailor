<h1 align="center">Vinit Tailor</h1>

<p align="center">
  <b>Flutter Developer · Mobile Application Engineer · Creator of TraceCloak</b><br/>
  I design and ship production mobile apps, and I build developer tools for safer AI-assisted coding.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/vinittailor/"><img src="https://img.shields.io/badge/LinkedIn-vinittailor-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Vinit Tailor on LinkedIn"/></a>
  <a href="https://dev.to/vinittailor"><img src="https://img.shields.io/badge/Dev.to-vinittailor-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Vinit Tailor on Dev.to"/></a>
  <a href="https://pub.dev/packages/tracecloak"><img src="https://img.shields.io/badge/pub.dev-tracecloak-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="tracecloak on pub.dev"/></a>
  <a href="https://www.npmjs.com/~vinittailor"><img src="https://img.shields.io/badge/npm-vinittailor-CB3837?style=for-the-badge&logo=npm&logoColor=white" alt="Vinit Tailor on npm"/></a>
</p>

Vinit Tailor is a Flutter developer and mobile application engineer with nearly 4 years of production experience. He has shipped live apps on the App Store and Google Play for restaurant, hospitality, fintech and B2B clients, and he created TraceCloak, an open-source tool that stops AI coding assistants from leaking API keys.

## Quick facts

| | |
| :--- | :--- |
| Role | Flutter Developer, Mobile Application Engineer |
| Experience | Nearly 4 years, from architecture to App Store and Play Store release |
| Focus | Flutter and Dart, native Android (Kotlin) and iOS (Swift) integration, real-time systems, AI-assisted development |
| Known for | [TraceCloak](https://pub.dev/packages/tracecloak): secret redaction for Cursor, Claude Code, VS Code, JetBrains and Flutter |
| Live apps | 7 production apps on the App Store, Google Play and the web ([see below](#live-apps-in-production)) |
| Education | B.Tech in Information Technology, UKA Tarsadia University |

## Results from production work

- Cut Sentry error volume by **95%** (24k to 1k a month) on a high-traffic ordering flow by removing root-cause race conditions.
- Reduced feature deployment time by **40%** with a reusable, time-zone-aware order-fulfillment engine shared across four restaurant brands.
- Improved app responsiveness by **30%** through image caching, a shared data layer and strict controller disposal.
- Held **60 FPS** in a live forex trading interface under high-frequency price updates.
- Built a socket-based group-ordering system that keeps carts in sync across several devices at once.

## TraceCloak: secret redaction for AI coding

<p>
  <a href="https://pub.dev/packages/tracecloak"><img src="https://img.shields.io/pub/v/tracecloak?label=pub.dev&logo=dart" alt="tracecloak pub.dev version"/></a>
  <a href="https://marketplace.visualstudio.com/items?itemName=tracecloak.tracecloak"><img src="https://img.shields.io/badge/VS%20Code-Marketplace-007ACC?logo=visualstudiocode&logoColor=white" alt="TraceCloak on the VS Code Marketplace"/></a>
  <a href="https://open-vsx.org/extension/tracecloak/tracecloak"><img src="https://img.shields.io/open-vsx/v/tracecloak/tracecloak?label=Open%20VSX" alt="TraceCloak Open VSX version"/></a>
  <a href="https://plugins.jetbrains.com/plugin/36549-tracecloak--secret-redaction"><img src="https://img.shields.io/jetbrains/plugin/v/36549?label=JetBrains&logo=jetbrains" alt="TraceCloak JetBrains plugin version"/></a>
  <a href="https://www.npmjs.com/package/@tracecloak/core"><img src="https://img.shields.io/npm/v/@tracecloak/core?label=npm&logo=npm" alt="@tracecloak/core npm version"/></a>
</p>

TraceCloak masks API keys, tokens and passwords before Cursor, Claude Code, GitHub Copilot or your Debug Console can expose them. It is local-first, stores no secrets, adds nothing to release builds, and maps to CWE-798 and CWE-532.

| Platform | Get it |
| :--- | :--- |
| Flutter / Dart | [`tracecloak` on pub.dev](https://pub.dev/packages/tracecloak) |
| VS Code | [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=tracecloak.tracecloak) |
| Cursor, Windsurf, VSCodium | [Open VSX](https://open-vsx.org/extension/tracecloak/tracecloak) |
| Android Studio, IntelliJ IDEA | [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/36549-tracecloak--secret-redaction) |
| Terminal CLI and Node.js | [`@tracecloak/core`](https://www.npmjs.com/package/@tracecloak/core), [`@tracecloak/node-sdk`](https://www.npmjs.com/package/@tracecloak/node-sdk), [`@tracecloak/console`](https://www.npmjs.com/package/@tracecloak/console) |

Source: [tracecloak_flutter](https://github.com/vinittailor/tracecloak_flutter) · Every tool on one page: [ECOSYSTEM.md](https://github.com/vinittailor/tracecloak_flutter/blob/main/ECOSYSTEM.md) · Guide: [How to Stop AI Coding Assistants from Leaking Your API Keys](https://dev.to/vinittailor/how-to-stop-ai-coding-assistants-from-leaking-your-api-keys-4-layer-defense-guide-j3l)

<!-- Add future products here as new ## sections, newest first. -->

## Live apps in production

Client apps I built or contributed to as a Flutter developer. App names and trademarks belong to their owners.

| App | Category | What I built | Get it |
| :--- | :--- | :--- | :--- |
| Lenny's Grill & Subs | Restaurant ordering | Socket-based multi-device group ordering, Punchh loyalty, Olo Pay | [App Store](https://apps.apple.com/us/app/lennys/id1455195524) · [Google Play](https://play.google.com/store/apps/details?id=com.lennysgrill.app) |
| Stoner's Pizza Joint | Restaurant ordering | Recursive menu mapping for half-and-half pizza logic | [App Store](https://apps.apple.com/us/app/stoners-pizza-joint/id1453377479) · [Google Play](https://play.google.com/store/apps/details?id=com.ce.android.brand.stonerspizza) |
| 3 Pepper Burrito | Restaurant ordering | Toast POS checkout and in-app AI chat | [App Store](https://apps.apple.com/us/app/3-pepper-burrito/id6741808110) · [Google Play](https://play.google.com/store/apps/details?id=com.threepepper.burrito) |
| Sandbar Beachfront Hostel | Hospitality | Room booking with a native Belize Bank payment SDK (Kotlin and Swift bridges) | [App Store](https://apps.apple.com/us/app/sandbar-beachfront-hostel/id6736616523) · [Google Play](https://play.google.com/store/apps/details?id=com.deliverect.certification) |
| LiveFxHub | Fintech, forex trading | Real-time price streaming interface at 60 FPS | [Website](https://www.livefxhub.com/) |
| Play Player | Turf booking | Mobile app, web admin panel and Laravel APIs | [App Store](https://apps.apple.com/in/app/play-player/id1672188060) |
| FIGEIT Seller | B2B e-marketplace | Vendor app for a live B2B marketplace | [Google Play](https://play.google.com/store/apps/details?id=com.apps.figeit.seller) |

## Open-source projects

| Project | What it is | Stack |
| :--- | :--- | :--- |
| [TaskLoom](https://github.com/vinittailor/task_loom) | Agentic AI task planner. A Gemini function-calling loop of up to 8 tool turns, with a human-in-the-loop approval gate for sensitive actions and an LLM-as-judge test suite. | Flutter, Gemini, BLoC, Clean Architecture |
| [InkMind](https://github.com/vinittailor/ink_mind) | On-device hybrid RAG and image classification. Semantic and keyword retrieval merged with Reciprocal Rank Fusion, switchable SQLite / ObjectBox HNSW storage, TFLite inference on background isolates at 60 FPS. | Flutter, Gemini, ObjectBox, TFLite |
| [CallWave](https://github.com/vinittailor/callwave) | Peer-to-peer WebRTC audio calling with chat and read receipts, plus native Kotlin plugins for audio-level metering and ringtones. | Flutter, WebRTC, Firebase, BLoC |
| [Open Fashion](https://github.com/vinittailor/open_fashion) (in progress) | Multi-client e-commerce platform: Node.js/Express 5 backend, Flutter admin dashboard, and a native Android app with a shared design system. | Node.js, PostgreSQL, Redis, Flutter (Riverpod), Kotlin (Jetpack Compose) |

## Tech I work with

<p>
  <img src="https://skillicons.dev/icons?i=flutter,dart,kotlin,swift,androidstudio,firebase,nodejs,express,postgres,redis,docker,git,github,gitlab,vscode&perline=15" alt="Tech stack: Flutter, Dart, Kotlin, Swift, Android Studio, Firebase, Node.js, Express, PostgreSQL, Redis, Docker, Git, GitHub, GitLab, VS Code"/>
</p>

| Area | Tools |
| :--- | :--- |
| Mobile | Flutter, Dart, Kotlin, Swift (Method Channels), Jetpack Compose, Android XML |
| Architecture and state | Clean Architecture, MVVM, MVI, GetX, BLoC/Cubit, Provider, Riverpod |
| Real-time and data | WebSocket, WebRTC, Firebase, Hive, SQFlite, ObjectBox, Dio, REST, JWT/OAuth |
| AI | Gemini API (RAG, function calling), on-device TFLite, Claude, Cursor |
| Backend | Node.js, Express, PostgreSQL, Prisma, Redis, Socket.io, Docker |
| Payments | Stripe, Razorpay, Apple Pay, Google Pay, Olo Pay, Toast |
| Delivery | Codemagic CI/CD, Sentry, Firebase Crashlytics, PostHog, OneSignal |

## Writing

- [How to Stop AI Coding Assistants from Leaking Your API Keys (4-Layer Defense Guide)](https://dev.to/vinittailor/how-to-stop-ai-coding-assistants-from-leaking-your-api-keys-4-layer-defense-guide-j3l), Dev.to, December 2026
