<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/meety-labs/.github/main/profile/assets/meety-labs-banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/meety-labs/.github/main/profile/assets/meety-labs-banner-light.svg">
    <img src="https://raw.githubusercontent.com/meety-labs/.github/main/profile/assets/meety-labs-banner-light.svg" alt="Meety Labs — Open communication. Simple by design. Independent by choice." width="100%">
  </picture>
</p>

# Welcome to Meety Labs 👋

Meety Labs builds self-hosted, open-source communication software: video meetings, direct calls,
messaging and the shared foundations behind them. Everything runs on infrastructure you control,
with no SaaS media provider and no external service unless you switch one on.

**Website:** [meety-labs.github.io](https://meety-labs.github.io/)

## The ecosystem

| Project | Role | Built with | Shipped as |
| :--- | :--- | :--- | :--- |
| [**Meety**](https://github.com/russlank/meety) | Link-based voice and video meetings, screen sharing, integration API | ASP.NET Core (.NET 10), React, LiveKit | Container image (`amd64`, `arm64`) |
| [**Meety Nexus**](https://github.com/russlank/meety-nexus) | Accounts, presence, direct calls, messages, channels, huddles, webhooks, administration | ASP.NET Core (.NET 10), EF Core, PostgreSQL, React | Container image (`amd64`, `arm64`), client package |
| [**Meety Nexus Desktop**](https://github.com/russlank/meety-nexus-desktop) | Desktop client for Nexus | Electron, React, TypeScript | Windows setup, `.deb`, AppImage (x64, arm64) |
| [**Meety Nexus UI**](https://github.com/russlank/meety-nexus-ui) | Components, layouts and design tokens, `@meety-labs/ui` | React, compiled CSS | npm tarball on GitHub releases |
| **Meety Tempo** | A proposed companion for scheduling meetings | — | Planned · not released |

## How the pieces fit

```mermaid
flowchart LR
    W[Web client<br/>browser or phone] -- "Client API, SSE events" --> N[Meety Nexus]
    D[Nexus Desktop] -- "Client API, SSE events" --> N
    A[Nexus Admin] -- "Admin API" --> N
    N --> P[(PostgreSQL)]
    N -- "integration API:<br/>meetings, admissions" --> M[Meety]
    M -- "rooms, short-lived tokens" --> L[LiveKit SFU]
    W == "WebRTC media" ==> L
    D == "WebRTC media" ==> L
```

Nexus arranges who talks to whom; Meety and LiveKit carry the conversation. Meety is useful on its
own, without Nexus. Each project has its own documented API and its own release cycle.

## Meety — Meet, simply.

[![Release](https://img.shields.io/github/v/release/russlank/meety?sort=semver&style=flat-square&logo=github&label=Release&color=0d9488)](https://github.com/russlank/meety/releases/latest)
[![Docker Hub](https://img.shields.io/docker/v/russlank/meety?sort=semver&style=flat-square&logo=docker&label=Docker%20Hub&color=2496ED)](https://hub.docker.com/r/russlank/meety/tags)
[![Docker Pulls](https://img.shields.io/docker/pulls/russlank/meety?style=flat-square&logo=docker&label=Pulls&color=2496ED)](https://hub.docker.com/r/russlank/meety)
[![License](https://img.shields.io/github/license/russlank/meety?style=flat-square&color=0d9488)](https://github.com/russlank/meety/blob/main/LICENSE)

Pick a name, start a meeting, share the link. No accounts, no installation, no database.

<p align="center">
  <a href="https://github.com/russlank/meety"><img src="https://raw.githubusercontent.com/russlank/meety/v0.7.0/doc/images/meeting.png" width="820" alt="Meety meeting with two simulated participants and the meeting controls"></a>
</p>

- **Stateless server.** LiveKit is the only authority on whether a room exists; rooms are never
  created implicitly, so an old link or token cannot bring a meeting back. A meeting ends when its
  last participant leaves, and nothing about it is kept.
- **Short-lived, room-scoped tokens.** The server signs a LiveKit token per participant and room;
  the browser keeps no token in storage.
- **Consent first.** Camera, microphone and screen start only when the user switches them on (or
  through a signed link from an application the host integrated).
  Devices can be switched during a meeting; grid, focus and full view work on desktop and phone.
- **Integration API** described by OpenAPI: meetings by reference, signed admissions for your own
  users, and event notifications to your application.
- **Operations:** optional creation code, rate limits and meeting caps; health and identity
  endpoints; optional OpenTelemetry export. Docker Compose (with or without the bundled Traefik)
  and a Kustomize example for Kubernetes.
- Media is encrypted in transit (WebRTC, TLS); end-to-end encryption through the media server is
  not provided.

[Quick start](https://github.com/russlank/meety#quick-start) · [Architecture](https://github.com/russlank/meety/blob/main/doc/architecture.md) · [Deployment](https://github.com/russlank/meety/blob/main/doc/deployment.md) · [Integration API](https://github.com/russlank/meety/blob/main/doc/integration-api.md) · [Security](https://github.com/russlank/meety/blob/main/doc/security.md) · [User guide](https://github.com/russlank/meety/blob/main/doc/user-guide.md)

## Meety Nexus — Call people on your own server.

[![Release](https://img.shields.io/github/v/release/russlank/meety-nexus?sort=semver&style=flat-square&logo=github&label=Release&color=0d9488)](https://github.com/russlank/meety-nexus/releases/latest)
[![Docker Hub](https://img.shields.io/docker/v/russlank/meety-nexus?sort=semver&style=flat-square&logo=docker&label=Docker%20Hub&color=2496ED)](https://hub.docker.com/r/russlank/meety-nexus/tags)
[![Docker Pulls](https://img.shields.io/docker/pulls/russlank/meety-nexus?style=flat-square&logo=docker&label=Pulls&color=2496ED)](https://hub.docker.com/r/russlank/meety-nexus)
[![License](https://img.shields.io/github/license/russlank/meety-nexus?style=flat-square&color=0d9488)](https://github.com/russlank/meety-nexus/blob/main/LICENSE)

Press a name and it rings on every device of that person; one accepts, and both meet in Meety.
Around the calls: messages, groups and channels, huddles and apps.

<p align="center">
  <a href="https://github.com/russlank/meety-nexus"><img src="https://raw.githubusercontent.com/russlank/meety-nexus/v0.7.0/doc/images/channel.png" width="650" alt="Nexus channel with a build log posted by an app and a reply from a team member"></a>
</p>

- **Communication:** contacts with presence, direct audio and video calls with history and missed
  calls; direct messages, groups and channels with threads, mentions, reactions, formatting and
  files; huddles (drop-in meetings of a group or channel, with guest links); meetings now or planned,
  with a calendar file.
- **Webhooks:** build servers and other programs post into channels as apps with their own name and
  picture; addresses can be replaced at any time.
- **One server, one database.** A PostgreSQL advisory lock plus an owner row ensure that only one
  server changes the data. Every change is one short transaction that locks the users involved in a
  fixed order, then tells the event streams.
- **Events, not polling.** Clients follow Server-Sent Events that only say *what* to fetch, never the
  data itself, so a stream cannot overflow or leak state.
- **Separate entrances:** the Client API (`/api/v1`) and the Admin API (`/admin/v1`) listen on
  different ports, plus a local socket for operator commands. Every endpoint declares where it
  exists and who may use it.
- **Sign-in without passwords:** one-time codes, e-mail or invitations; device tokens carry an
  HMAC-SHA-256 signature and are checked by their form before the database is asked. Keys can be
  rotated.
- **Clients negotiate.** A discovery document announces the server version, the contract of the
  Client API and the desktop versions it recommends, so clients know before signing in whether
  they fit.
- **Hardened container:** not root, no capabilities, a read-only file system, a strict Content
  Security Policy; OpenTelemetry traces and metrics record routes, never paths, names or addresses.
- Optional Web Push wakes closed browsers; Nexus Admin manages people, codes, invitations, channels,
  webhooks, huddles, files and audit records.

[Try it](https://github.com/russlank/meety-nexus#try-it) · [Architecture](https://github.com/russlank/meety-nexus/blob/main/doc/architecture.md) · [Deployment](https://github.com/russlank/meety-nexus/blob/main/doc/deployment.md) · [Client API](https://github.com/russlank/meety-nexus/blob/main/doc/client-api.md) · [Admin API](https://github.com/russlank/meety-nexus/blob/main/doc/admin-api.md) · [Security](https://github.com/russlank/meety-nexus/blob/main/doc/security.md) · [User guide](https://github.com/russlank/meety-nexus/blob/main/doc/user-guide.md)

Messages and files are stored on your server and readable by it, as e-mail is.

## Meety Nexus Desktop — Calls and messages in a window of their own

[![Release](https://img.shields.io/github/v/release/russlank/meety-nexus-desktop?sort=semver&style=flat-square&logo=github&label=Release&color=0d9488)](https://github.com/russlank/meety-nexus-desktop/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/russlank/meety-nexus-desktop/total?style=flat-square&logo=github&label=Downloads&color=0d9488)](https://github.com/russlank/meety-nexus-desktop/releases)
[![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20Linux-0d9488?style=flat-square)](https://github.com/russlank/meety-nexus-desktop#install)
[![License](https://img.shields.io/github/license/russlank/meety-nexus-desktop?style=flat-square&color=0d9488)](https://github.com/russlank/meety-nexus-desktop/blob/main/LICENSE)

Everything of the Nexus web client, plus what a desktop program can do: calls ring with the window
closed to the tray, meetings open by themselves, invitation links fill in the server and code.

<p align="center">
  <a href="https://github.com/russlank/meety-nexus-desktop"><img src="https://raw.githubusercontent.com/russlank/meety-nexus-desktop/v0.4.0/doc/images/contacts.png" width="650" alt="Nexus Desktop with contacts, one of them connected, and buttons for audio and video calls"></a>
</p>

- **Sandboxed window** with context isolation and no Node; it loads only the program's own pages.
- **A gateway in the main process** passes only the Client API routes it knows to the server, and
  keeps the sign-in in the system's store for secrets (Electron `safeStorage`), never in the window.
- Meetings run in a separate session without a bridge to the program.
- Installers for x64 and arm64, with `SHA256SUMS` and build attestations.

[Install](https://github.com/russlank/meety-nexus-desktop#install) · [Architecture](https://github.com/russlank/meety-nexus-desktop/blob/main/doc/architecture.md) · [Download](https://github.com/russlank/meety-nexus-desktop/releases)

## Meety Nexus UI — A shared design foundation

[![Release](https://img.shields.io/github/v/release/russlank/meety-nexus-ui?sort=semver&style=flat-square&logo=github&label=Release&color=0d9488)](https://github.com/russlank/meety-nexus-ui/releases/latest)
[![License](https://img.shields.io/github/license/russlank/meety-nexus-ui?style=flat-square&color=0d9488)](https://github.com/russlank/meety-nexus-ui/blob/main/LICENSE)

React components, layouts and design tokens, packaged as `@meety-labs/ui` and used by the Nexus web
client and Nexus Desktop. The compiled style sheet needs no Tailwind in the application, styles
nothing outside its own components and uses no inline styles, so it runs under a strict Content
Security Policy. Light, dark and system themes, every value a CSS variable; checked against WCAG 2.2
AA in a real browser.

[Explore the library](https://github.com/russlank/meety-nexus-ui) · [Download packages](https://github.com/russlank/meety-nexus-ui/releases)

## How we build

- **Clear boundaries:** each server is one project organized by feature folder, and tests or lint
  rules check that a folder uses only what it may.
- **Documented contracts:** every API is described by OpenAPI and checked against the code in CI;
  the TypeScript types of the clients are generated from those descriptions.
- **Tested end to end:** unit tests, integration tests (for Nexus against real PostgreSQL, with Testcontainers) and
  browser tests (Playwright) against the full stack with simulated cameras; the pictures in the
  guides come from those tests.
- **Reproducible releases:** one version per project, checked against its tag; multi-architecture
  images, checksums and changelogs that name the upgrade steps.
- **Privacy by default:** no analytics, no tracking, no personal data in logs or traces.

## What's ahead

Nexus keeps growing as a place for teams and groups, and the clients follow it. Meety Tempo remains a
proposed scheduling companion. These are directions, not promises of features or dates.

## Get involved

Try Meety or Nexus, share your experience, suggest an improvement or contribute a fix. Feedback from
users, self-hosters and developers is welcome.

[Meety discussions](https://github.com/russlank/meety/discussions) · [Meety issues](https://github.com/russlank/meety/issues) · [Nexus issues](https://github.com/russlank/meety-nexus/issues) · [Desktop issues](https://github.com/russlank/meety-nexus-desktop/issues) · [Support development](https://github.com/sponsors/russlank)

The projects are maintained under [@russlank](https://github.com/russlank); Meety Labs is the home of
the ecosystem, and links will follow the repositories if they move. The projects' own code is
MIT-licensed; bundled third-party components keep their own licenses.
