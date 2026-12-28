# The Doll Files
### Independent media founder · AI workflow designer · Grok Bot evaluator

I run an independent political intelligence and multimedia publication covering Latin American politics, institutional power and technology.

I use Grok Bot to build and operate production workflows across research, audiovisual quality control, publishing and verification. I design workflows, test agent decisions and document failures during actual releases. The scripts are AI-assisted.

### Built with Grok

- **[Audiovisual inspection and repair utility](https://github.com/TheDollFiles/tdf-newsroom/blob/main/scripts/audio_qc_and_repair.sh)** · An AI-assisted FFmpeg tool for detecting audio defects, repairing localized glitches and preserving original video streams.
- **[Eight documented Grok Bot issues](https://github.com/TheDollFiles/grok-bot-feedback)** · Operational failures, expected behavior, supporting evidence and proposed improvements.
- **[Agent-operated newsroom](https://github.com/TheDollFiles/tdf-newsroom)** · Multi-platform production workflows with human approval, privacy safeguards and release verification.

### Try the tools

[Run both examples locally](https://github.com/TheDollFiles/tdf-newsroom#run-the-demos) without credentials or API calls.

- [Audio repair test](https://github.com/TheDollFiles/tdf-newsroom/blob/main/tests/audio_demo.sh) creates a dropout, repairs it and checks the video payload and audio timing.
- [Newsroom decision benchmark](https://github.com/TheDollFiles/tdf-newsroom/blob/main/scripts/evaluate.py) scores eight synthetic cases, including wrong-channel detection, missing evidence and human review.

## Shipped work

| Work | Evidence |
|---|---|
| Live publication | [The Doll Files](https://thedollfiles.com) · seven films on the website as of Dec 23, 2026 |
| Agent-operated newsroom | [tdf-newsroom](https://github.com/TheDollFiles/tdf-newsroom) · production documentation, approvals, sanitized automation examples and verification |
| Audiovisual quality control | [Audio inspection and repair utility](https://github.com/TheDollFiles/tdf-newsroom/blob/main/scripts/audio_qc_and_repair.sh) · SHA-256, stream checks, silence detection, loudness and targeted repair with video stream copying |
| Privacy and release integrity | [Verification architecture](https://github.com/TheDollFiles/tdf-newsroom/blob/main/docs/privacy-and-link-verification.md) · metadata/text scanning, positive controls, checksummed snapshots and live link checks |
| Grok Bot field feedback | [grok-bot-feedback](https://github.com/TheDollFiles/grok-bot-feedback) · eight operator-side issue reports, expected versus observed behavior, evidence limitations and proposed improvements |

The December 23 production register records 20 approved film masters passing automated full decode and technical continuity checks. Human end-to-end listening and some platform placements remain outstanding. Technical verification is not the same as perceptual approval or publication. This describes an early-stage solo operation, not audience reach or commercial scale.

My background includes compensated AI evaluation, focused on instruction adherence, judgment and evidence-based feedback.

## What I want to build and test with Grok

- Evidence-first political intelligence: dated research briefs with original sources, translations, explicit uncertainty and human editorial approval.
- Agentic release operations: reconcile platform inventories, verify the exact approved master, detect wrong-account states and stop at authorization gates.
- Reproducible QA tooling: improve and test media inspection and privacy tooling with synthetic assets and documented regression cases.
- Competitive evaluation: compare identical non-confidential tasks across available models, capturing task success, source support, instruction adherence, recovery behavior and available usage attribution.
- Product feedback: turn reproducible failures into sanitized reports, with expected and actual behavior, evidence and retest criteria.

[Detailed evaluation and build plan](https://github.com/TheDollFiles/tdf-newsroom/blob/main/docs/grok-builder-portfolio.md)

## Operating principles

Human authorization governs publishing, deletion, account changes and spending. Preserve original masters, verify results natively, distinguish technical checks from human judgment, and never substitute an unsupported claim for a verified fact.

The brand is the byline. No private credentials, personal identifying details, unpublished editorial materials or confidential evaluation tasks are included.
