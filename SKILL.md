---
name: reactor-x2-video-gen
description: "Generate short promo videos from a still NFT image using Reactor's X2 real-time video-to-video model via API (not the dashboard GUI). Use when the user wants to automate Reactor X2 video generation, animate a still image/character, or build a script that streams an image in and records the edited output. Covers the confirmed API endpoint, SDK flow, the still-image repaint trick, and the critical headless-recording pitfall."
version: 1.0.0
author: Community
license: MIT
platforms: [linux, macos, windows]
tags: [general]
---

# Reactor X2 Video Gen — Skill

Generate short promo videos from a still NFT image using Reactor's X2 real-time video-to-video model via API (not the dashboard GUI). Use when the user wants to automate Reactor X2 video generation, animate a still image/character, or build a script that streams an image in and records the edited output. Covers the confirmed API endpoint, SDK flow, the still-image repaint trick, and the critical headless-recording pitfall.

## Install

```bash
cp -r <skill-name> ~/.hermes/skills/<skill-path>/
```

Or clone this repository:

```bash
git clone https://github.com/iizcm/reactor-x2-video-gen-skill.git ~/.hermes/skills/<skill-path>/
```

## Usage

Invoke your AI agent with a clear instruction matching this skill's purpose. The agent will route tasks to this skill when the instruction matches its description or trigger keywords.

Refer to `README.md` in this repository for:
- Detailed step-by-step installation guide
- Bilingual documentation (English + Indonesian)
- Troubleshooting table
- Security best practices
- Customization tips

## Safety rules

- Never commit private keys, seed phrases, API tokens, or personal data to version control
- Use placeholders (`<YOUR_...>`) in all examples and code snippets
- Validate all outputs before acting on them
- Keep real credentials in your runtime's secure credential store only
