<div align="center">

<img src="website/assets/greed-tone-berserker-logo.png" alt="GREED TONE Berserker emblem" width="180" />

# GREED TONE

**A dark, feature-rich Android music experience.**

[Website](https://nanjugamer78-bot.github.io/Greed-tone/) · [Releases](https://github.com/nanjugamer78-bot/Greed-tone/releases) · [Source](https://github.com/nanjugamer78-bot/Greed-tone)

</div>

GREED TONE is a community-maintained rebrand and continuation of the open-source LastWave Native Android YouTube Music client. The aim is to preserve the upstream app's existing playback, library, lyrics, download, audio, Android TV and Wear OS capabilities while giving the project its own identity.

## Project status
- Android app: upstream feature set retained; GREED TONE branding is being applied and validated.
- Website: static responsive landing page in `website/`.
- Builds: GitHub Actions build workflow is retained and can be run from Actions.
- Releases: installable builds will be published in GitHub Releases after successful CI validation.

## Build Android
Use the repository's Gradle wrapper and a compatible Android SDK/JDK 17 environment:
```bash
./gradlew :app:assembleDebug
```

## Website
The static site lives in `website/`. It can be previewed locally by opening `website/index.html`. GitHub Pages deployment is defined in `.github/workflows/greed-tone-pages.yml` and requires GitHub Pages to be enabled with GitHub Actions as the source.

## Upstream attribution and licence
GREED TONE is derived from **LastWave Native** by **Clash-Projects**. The upstream source and its contributors retain their copyright. This repository preserves the upstream GPL-3.0 licence in [LICENSE](LICENSE); modifications and redistributed derivative works must comply with that licence. See upstream project history and notices for original attribution.

- Upstream: https://github.com/Clash-Projects/LastWave-Native
- Upstream organisation: https://github.com/Clash-Projects

GREED TONE is an independent community project and is not affiliated with, endorsed by, or sponsored by the upstream authors, Google, YouTube or YouTube Music.
