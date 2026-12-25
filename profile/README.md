<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/meety-labs/.github/main/profile/assets/meety-labs-banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/meety-labs/.github/main/profile/assets/meety-labs-banner-light.svg">
    <img src="https://raw.githubusercontent.com/meety-labs/.github/main/profile/assets/meety-labs-banner-light.svg" alt="Meety Labs — Open communication. Simple by design. Independent by choice." width="100%">
  </picture>
</p>

# Welcome to Meety Labs 👋

Meety Labs is an independent open-source initiative building simpler ways for people to connect, communicate and collaborate.

We build self-hosted communication tools and the reusable foundations behind them, with a focus on simplicity, privacy-conscious design, reliable software and freedom from unnecessary external services.

## Our ecosystem

| Project | What it's about | Availability |
| :--- | :--- | :--- |
| [**Meety**](https://github.com/russlank/meety) | **Meet, simply.** — Self-hosted voice and video meetings, screen sharing and an optional integration API. | [Releases](https://github.com/russlank/meety/releases) · [Docker Hub](https://hub.docker.com/r/russlank/meety) |
| [**Meety Nexus**](https://github.com/russlank/meety-nexus) | **Call people on your own server.** — Accounts, contacts, ringing on every device, messages with groups, threads and files, and meetings with guest links; the calls themselves take place in Meety. | [Releases](https://github.com/russlank/meety-nexus/releases) · [Docker Hub](https://hub.docker.com/r/russlank/meety-nexus) |
| [**Meety Nexus UI**](https://github.com/russlank/meety-nexus-ui) | Reusable React components, layouts, themes and design tokens for Meety applications. | [Releases](https://github.com/russlank/meety-nexus-ui/releases) |
| [**Meety Nexus Desktop**](https://github.com/russlank/meety-nexus-desktop) | **Calls and messages in a window of their own.** — The desktop client for Nexus, for Windows and Linux. | [Releases](https://github.com/russlank/meety-nexus-desktop/releases) |
| **Meety Tempo** | **Make time to meet.** — A proposed companion for scheduling and coordinating meetings. | Planned · Not released |

## Meety — Meet, simply.

[![Release](https://img.shields.io/github/v/release/russlank/meety?sort=semver&style=flat-square&logo=github&label=Release&color=0d9488)](https://github.com/russlank/meety/releases/latest)
[![Docker Hub](https://img.shields.io/docker/v/russlank/meety?sort=semver&style=flat-square&logo=docker&label=Docker%20Hub&color=2496ED)](https://hub.docker.com/r/russlank/meety/tags)
[![Docker Pulls](https://img.shields.io/docker/pulls/russlank/meety?style=flat-square&logo=docker&label=Pulls&color=2496ED)](https://hub.docker.com/r/russlank/meety)
[![License](https://img.shields.io/github/license/russlank/meety?style=flat-square&color=0d9488)](https://github.com/russlank/meety/blob/main/LICENSE)

Pick a name, start a meeting, share a link. No accounts, no client installation and no database required. Audio, video and screen sharing run through your own Meety and LiveKit deployment. Start a meeting now, arrange one for later or integrate Meety into your own application through its documented API.

<p align="center">
  <a href="https://github.com/russlank/meety"><img src="https://raw.githubusercontent.com/russlank/meety/v0.5.1/doc/images/meeting.png" width="820" alt="Meety meeting interface with two simulated participants"></a>
</p>

<sub>Meeting screenshot from Meety's automated tests using simulated cameras.</sub>

[Get started](https://github.com/russlank/meety#quick-start) · [User guide](https://github.com/russlank/meety/blob/main/doc/user-guide.md) · [Deployment](https://github.com/russlank/meety/blob/main/doc/deployment.md) · [Integration API](https://github.com/russlank/meety/blob/main/doc/integration-api.md) · [Security and privacy](https://github.com/russlank/meety/blob/main/doc/security.md)

Meety is designed for small meetings on a self-hosted server. Media is encrypted in transit; end-to-end encryption through the media server is not currently provided.

## Meety Nexus — Call people on your own server.

[![Release](https://img.shields.io/github/v/release/russlank/meety-nexus?sort=semver&style=flat-square&logo=github&label=Release&color=0d9488)](https://github.com/russlank/meety-nexus/releases/latest)
[![Docker Hub](https://img.shields.io/docker/v/russlank/meety-nexus?sort=semver&style=flat-square&logo=docker&label=Docker%20Hub&color=2496ED)](https://hub.docker.com/r/russlank/meety-nexus/tags)
[![Docker Pulls](https://img.shields.io/docker/pulls/russlank/meety-nexus?style=flat-square&logo=docker&label=Pulls&color=2496ED)](https://hub.docker.com/r/russlank/meety-nexus)
[![License](https://img.shields.io/github/license/russlank/meety-nexus?style=flat-square&color=0d9488)](https://github.com/russlank/meety-nexus/blob/main/LICENSE)

Nexus adds accounts, personal contacts, ringing and call history to Meety. Select a contact, place a call and, when it is accepted, meet through Meety; every device of a person rings, and one accepts. People also write to each other, two of them or in groups, with threads, reactions and files, and start a meeting with a link for guests, now or planned for later. Nexus runs in the browser, includes an administration interface and offers a documented API for independent clients. There is no open registration: people join with a code or an invitation from you.

<p align="center">
  <a href="https://github.com/russlank/meety-nexus"><img src="https://raw.githubusercontent.com/russlank/meety-nexus/v0.5.1/doc/images/messages.png" width="650" alt="Nexus web client with a conversation: a message with a picture and a reply"></a>
</p>

<sub>Nexus Web interface from the project's automated test screenshots.</sub>

[Try Nexus](https://github.com/russlank/meety-nexus#try-it) · [User guide](https://github.com/russlank/meety-nexus/blob/main/doc/user-guide.md) · [Deployment](https://github.com/russlank/meety-nexus/blob/main/doc/deployment.md) · [Client API](https://github.com/russlank/meety-nexus/blob/main/doc/client-api.md) · [Security and privacy](https://github.com/russlank/meety-nexus/blob/main/doc/security.md)

Nexus arranges the call; Meety carries the conversation. Meety remains usable independently, without Nexus. Messages and files are stored on your server and readable by it, as e-mail is.

## Meety Nexus Desktop — Calls and messages in a window of their own

[![Release](https://img.shields.io/github/v/release/russlank/meety-nexus-desktop?sort=semver&style=flat-square&logo=github&label=Release&color=0d9488)](https://github.com/russlank/meety-nexus-desktop/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/russlank/meety-nexus-desktop/total?style=flat-square&logo=github&label=Downloads&color=0d9488)](https://github.com/russlank/meety-nexus-desktop/releases)
[![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20Linux-0d9488?style=flat-square)](https://github.com/russlank/meety-nexus-desktop#install)
[![License](https://img.shields.io/github/license/russlank/meety-nexus-desktop?style=flat-square&color=0d9488)](https://github.com/russlank/meety-nexus-desktop/blob/main/LICENSE)

The same contacts, calls, messages and history as the Nexus web client, plus what a desktop program can do: calls ring even with the window closed to the tray, with a system notification; meetings open by themselves after you call or accept; the sign-in stays in the system's store for secrets. Built with Electron and the shared UI foundation.

<p align="center">
  <a href="https://github.com/russlank/meety-nexus-desktop"><img src="https://raw.githubusercontent.com/russlank/meety-nexus-desktop/v0.2.1/doc/images/contacts.png" width="650" alt="Nexus Desktop with contacts, one of them connected, and buttons for audio and video calls"></a>
</p>

[Install](https://github.com/russlank/meety-nexus-desktop#install) · [Download](https://github.com/russlank/meety-nexus-desktop/releases) · [Privacy and security](https://github.com/russlank/meety-nexus-desktop#privacy-and-security)

## Meety Nexus UI — A shared design foundation

[![Release](https://img.shields.io/github/v/release/russlank/meety-nexus-ui?sort=semver&style=flat-square&logo=github&label=Release&color=0d9488)](https://github.com/russlank/meety-nexus-ui/releases/latest)
[![License](https://img.shields.io/github/license/russlank/meety-nexus-ui?style=flat-square&color=0d9488)](https://github.com/russlank/meety-nexus-ui/blob/main/LICENSE)

An independently versioned React component library, packaged as `@meety-labs/ui`. It provides reusable components, layouts, light and dark themes, and shared design tokens. Its compiled styles work without requiring Tailwind in consuming applications. The Nexus web client and Nexus Desktop are built with it, and it runs under a strict Content Security Policy.

[Explore the library](https://github.com/russlank/meety-nexus-ui) · [Download packages](https://github.com/russlank/meety-nexus-ui/releases)

## What's ahead

With calls, messages and a desktop client in place, our current direction is to make Nexus a fuller place for teams and groups: lasting channels, group meetings started right from a conversation, and formatted messages.

Meety Tempo remains a proposed independent scheduling companion. These are development directions, not promises of functionality or delivery dates.

## What we value

- **Simplicity** — easy to use, straightforward to understand and maintain.
- **Privacy** — explicit consent, minimal data collection and transparent limitations.
- **Independence** — self-hosting and freedom from unnecessary external services.
- **Good engineering** — clear boundaries, reliability, testing and pragmatic design.
- **Openness** — useful software, shared ideas and a welcoming community.

## Get involved

Try Meety or Nexus, share your experience, suggest an improvement or contribute a fix. We welcome feedback from users, self-hosters and developers alike.

[Meety discussions](https://github.com/russlank/meety/discussions) · [Meety issues](https://github.com/russlank/meety/issues) · [Nexus issues](https://github.com/russlank/meety-nexus/issues) · [Desktop issues](https://github.com/russlank/meety-nexus-desktop/issues) · [Support development](https://github.com/sponsors/russlank)

The projects are currently maintained under [@russlank](https://github.com/russlank). Meety Labs is the home of the evolving ecosystem; project links will follow the repositories if they move. The released projects' own code is MIT-licensed; bundled third-party components retain their own licenses.
