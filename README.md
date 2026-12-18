# The Doll Files

I'm a non-engineer independent founder running a political intelligence and multimedia publication almost entirely through AI agents. I set the editorial direction, architecture, and approval rules; the agents handle research, site builds, audiovisual QC, browser automation, and verification scripts.

Everything in these repositories was specified and directed by me and built with AI agents. Each repo documents the actual workflows, scripts, and product friction encountered in daily operation.

## What I'm building

- **The Doll Files** ([thedollfiles.com](https://thedollfiles.com)): Independent political intelligence and multimedia platform covering Latin America, sovereignty, elite power, and technology.
- **Multi-platform short-form film pipeline**: Synchronized Reels and Shorts across [Instagram (@thedollfilesmedia)](https://www.instagram.com/thedollfilesmedia/), [TikTok (@thedollfilesmedia)](https://www.tiktok.com/@thedollfilesmedia), and [YouTube (@TheDollFilesTV)](https://www.youtube.com/@TheDollFilesTV).

## Verified operational state (Dec 18, 2026)

| Area | Verified status |
|---|---|
| Web platform | Static site (v3.47 snapshot: 152 files, 225 live-verified URLs, binary/metadata-aware privacy scanner) |
| Published audiovisual films | 3 live-action Shorts/Reels published (Dec 15-17, 2026) across IG, TikTok, and YouTube |
| Scheduled release pipeline | 15 cross-platform bookings verified natively (Dec 18-22) with SHA-256 master tracking and watch-with-sound QC |
| Automated repair & QC | Reproducible `ffmpeg`/`ffprobe` silence-detection and beat-locked crossfade audio repair preserving bit-identical video streams |
| Revenue | Pre-revenue ($0 live Stripe balance; audience is early-stage and small) |

The operational systems are real; the audience and revenue are early-stage. I'm transparent about both.

## Repositories

- **[tdf-newsroom](https://github.com/TheDollFiles/tdf-newsroom)**: How an agent-operated publication runs day to day: approval gates, verification rules, audiovisual QC, site builds, and sanitized automation scripts.
- **[grok-bot-feedback](https://github.com/TheDollFiles/grok-bot-feedback)**: Reproducible product feedback from running real daily workflows on Grok Bot: expected vs. observed behavior, evidence, and practical fixes.

## Operating principles

- **Human approval gate:** Nothing publishes, deletes, or spends without explicit owner sign-off.
- **Verify, don't assume:** Every claim, link, booking ID, and media file is verified natively (HTTP checks, SHA-256 hashes, `ffprobe` stream checks, and watch-with-sound review).
- **Preserve originals:** Original masters are archived read-only before any repair or platform swap.

No real names, faces, or personal locations. The brand is the byline.























