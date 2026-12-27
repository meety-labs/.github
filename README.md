# Meety Labs — organization profile

This repository contains the public GitHub organization profile for [Meety Labs](https://github.com/meety-labs), its visual assets and shared community guidance.

**Open communication. Simple by design. Independent by choice.**

## Repository structure

| Path | Purpose |
| --- | --- |
| [`profile/README.md`](profile/README.md) | Public organization overview |
| [`profile/assets/`](profile/assets/) | Light/dark banners, avatar and asset provenance |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Default contribution guidance |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Shared community expectations |
| [`SECURITY.md`](SECURITY.md) | Default private vulnerability-reporting guidance |
| [`SUPPORT.md`](SUPPORT.md) | Where to ask for help |
| [`LICENSE`](LICENSE) | MIT license for this repository's own content |

## Maintainer notes

- GitHub displays the public profile from `profile/README.md` in this public `meety-labs/.github` repository (renamed from `meety-labs`; the old name redirects). Keep the default branch `main`, or update the banner URLs in the profile.
- Upload `profile/assets/meety-labs-avatar.png` as the organization profile picture via organization Settings → General. Git commits cannot set the organization avatar or description.
- Suggested display name: **Meety Labs**. Suggested description: **Open communication. Simple by design. Independent by choice.**
- Enable private vulnerability reporting where supported and review each project's security policy before advertising a private reporting channel. No public contact email is assumed by these files.
- The current product lives at `russlank/meety`; `meety-labs/meety` is a fork of it, and the Docker Hub image remains `russlank/meety`. Do not change links until the source repository or image actually moves. Pin the product once it belongs to the organization.
- The screenshots are linked to release tags (currently Meety and Nexus `v0.7.0`, Desktop `v0.4.0`) rather than to a changing branch. Refresh them deliberately when a release changes the UI.
- The profile text describes features and how the projects are built, never specific versions; the badges and release pages carry the versions.
- The badges come from shields.io and show the latest GitHub release, Docker Hub tag and pulls (Meety, Nexus), downloads and platforms (Desktop) and the license, matching the projects' own READMEs; they update by themselves. No analytics services are used.
- The default community files apply to eligible organization repositories without their own equivalents; the existing Meety repository under the personal account retains its own policies.
- Keep planned features marked as planned, and check links, banner rendering in both themes and the public profile view after changes.

Reference: [GitHub organization profile documentation](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile).
