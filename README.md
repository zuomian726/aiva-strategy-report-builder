# AIVA Strategy Report Builder

A reusable Codex skill for turning brand strategy, project positioning, launch planning, and SEO/GEO monitoring material into polished strategy-report artifacts.

The included demo adapts an AIVA SEO + GEO status spreadsheet into a white-background, red-accented strategy report inspired by the AIVA brand official-account positioning page.

## What This Skill Does

- Structures strategy material into a clear executive report narrative.
- Uses a reusable report grammar: cover, numbered chapters, thesis callouts, identity hero, step lists, matrices, and summary chains.
- Provides a visual style reference extracted from the AIVA/Skywork strategy report pattern.
- Includes a finished HTML demo and screenshot for future implementations.

## Repository Structure

```text
.
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
├── references/
│   └── skywork-aiva-style.md
└── demo/
    ├── aiva-seo-geo-report.html
    └── aiva-seo-geo-report.png
```

## Demo

Open `demo/aiva-seo-geo-report.html` in a browser to see the complete report.

Preview:

![AIVA SEO + GEO report demo](demo/aiva-seo-geo-report.png)

## Install Locally

Copy this folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R . ~/.codex/skills/brand-strategy-report-builder
```

Restart Codex so it can discover the skill.

## Example Prompt

```text
Use $brand-strategy-report-builder to turn this project brief and metrics spreadsheet into a polished brand strategy report page.
```

## Notes

For private strategy reports, publish with `noindex,nofollow` and avoid exposing credentials, raw logs, private submissions, or source data that should remain internal.
