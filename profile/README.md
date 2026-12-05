<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/meety-labs/.github/main/profile/assets/meety-labs-banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/meety-labs/.github/main/profile/assets/meety-labs-banner-light.svg">
    <img src="https://raw.githubusercontent.com/meety-labs/.github/main/profile/assets/meety-labs-banner-light.svg" alt="Meety Labs — Open communication. Simple by design. Independent by choice." width="100%">
  </picture>
</p>

# Welcome to Meety Labs 👋

Meety Labs is an independent open-source initiative building simpler ways for people to connect, communicate and collaborate.

We enjoy building useful software that is easy to use, thoughtfully engineered and yours to run. Our focus is on self-hosting, privacy-conscious design, reliable communication and keeping unnecessary complexity out of the way.

## Our ecosystem

| Project | What it's about | Availability |
| :--- | :--- | :--- |
| [**Meety**](https://github.com/russlank/meety) | **Meet, simply.** — Lightweight, self-hosted voice and video meetings with screen sharing and temporary meeting rooms. | [Source & releases](https://github.com/russlank/meety/releases) · [Docker Hub](https://hub.docker.com/r/russlank/meety) |
| **Meety Tempo** | **Make time to meet.** — A proposed companion for scheduling, organizing and coordinating meetings using Meety. | Planned · Not released |

### Meety — Meet, simply.

[![Release](https://img.shields.io/github/v/release/russlank/meety?sort=semver&style=flat-square&logo=github&label=Release&color=0d9488)](https://github.com/russlank/meety/releases/latest)
[![Docker Hub](https://img.shields.io/docker/v/russlank/meety?sort=semver&style=flat-square&logo=docker&label=Docker%20Hub&color=2496ED)](https://hub.docker.com/r/russlank/meety/tags)
[![Docker Pulls](https://img.shields.io/docker/pulls/russlank/meety?style=flat-square&logo=docker&label=Pulls&color=2496ED)](https://hub.docker.com/r/russlank/meety)
[![License](https://img.shields.io/github/license/russlank/meety?style=flat-square&color=0d9488)](https://github.com/russlank/meety/blob/main/LICENSE)

Pick a name, start a meeting, share a link. No accounts, no client installation and no database required. Audio, video and screen sharing run through your own Meety and LiveKit deployment, with explicit controls for microphone and camera capture. A floating view keeps the meeting in a small window on top while you work elsewhere. Runs with Docker Compose or on Kubernetes.

<p align="center">
  <a href="https://github.com/russlank/meety"><img src="https://raw.githubusercontent.com/russlank/meety/v0.1.5/doc/images/meeting.png" width="820" alt="Meety meeting interface with two simulated participants"></a>
</p>

<sub>Illustrative meeting screenshot from Meety's automated tests using simulated cameras.</sub>

[Get started](https://github.com/russlank/meety#quick-start) · [Deployment guide](https://github.com/russlank/meety/blob/main/doc/deployment.md) · [Architecture](https://github.com/russlank/meety/blob/main/doc/architecture.md) · [Security and privacy](https://github.com/russlank/meety/blob/main/doc/security.md)

Meety is currently designed for small meetings on a self-hosted server. Media is encrypted in transit; end-to-end encryption is not currently provided. See the project documentation for limitations and hosting requirements.

## What we value

- **Simplicity** — easy to use, straightforward to understand and maintain.
- **Privacy** — explicit consent, minimal data collection and transparent limitations.
- **Independence** — self-hosting and freedom from unnecessary external services.
- **Good engineering** — clear boundaries, reliability, testing and pragmatic design.
- **Openness** — useful software, shared ideas and a welcoming community.

## What's ahead

We're exploring signed meeting invitations and integration APIs, optional PWA installation, and simplified deployment options. These are development proposals, not released features or promised delivery dates. Meety Tempo is a planned independent companion, not a dependency of the core application.

## Get involved

Try Meety, share your experience, suggest an improvement or contribute a fix. We welcome feedback from users, self-hosters and developers alike.

[Report an issue or suggest an idea](https://github.com/russlank/meety/issues) · [Contributing to Meety](https://github.com/russlank/meety/blob/main/CONTRIBUTING.md) · [Security reporting](https://github.com/russlank/meety/blob/main/SECURITY.md)

Meety is currently maintained under [@russlank](https://github.com/russlank). The organization is the home of the evolving ecosystem; project links will follow the repositories as they move. Meety's own code is MIT-licensed; bundled third-party components retain their own licenses.
