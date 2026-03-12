# Email Design Skill

An AI agent skill for designing high-converting marketing emails with properly embedded images.

## What It Does

- Guides AI agents to create professional HTML email templates
- Ensures images display correctly across all email clients (Gmail, Outlook, Apple Mail, Yahoo)
- Provides 3 image embedding methods: Base64 Data URI, Public URL, CSS-Only design
- Includes subject line formulas, CTA patterns, mobile optimization, and deliverability rules

## Install

```bash
npx skills add SHUJILAI/email-design-skill
```

## Key Features

- **Image Embedding Guide** - Prevents broken images in sent emails (base64, public URL, CSS-only)
- **Email Layout Patterns** - Inverted pyramid, single column, 600px max width
- **Subject Line Formulas** - 6 proven patterns with open rate impact data
- **CTA Buttons** - Bulletproof button HTML that works in Outlook
- **Mobile Optimization** - 60%+ of emails opened on mobile
- **Deliverability Checklist** - Image-to-text ratio, alt text, SPF/DKIM/DMARC

## Supported Platforms

Works with any AI coding agent that supports the Agent Skills standard:
- Claude Code
- GitHub Copilot
- Cursor
- Windsurf
- Gemini CLI
- And 40+ more via [skills.sh](https://skills.sh)

## Image Generation

Supports two methods for generating email header images:

1. **inference.sh CLI** (`infsh`) - HTML-to-image conversion, AI image generation with 50+ models
2. **AI Gateway API** (`generate-image` skill) - Direct API integration

## License

MIT
