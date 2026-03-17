# bl-email-automation

AI-powered email management and response drafting system for Banyan Labs CTO.

## Overview

This project automates email inbox management by:
- Filtering unwanted emails based on configurable rules
- Drafting responses in the CTO's voice using AI
- Learning preferences through Gmail labels
- Streamlining the review process

## Quick Start

1. **Configuration:**
   - `config/voice.md` — Your writing style and email voice
   - `config/email-filters.md` — Rules for filtering emails

2. **Workflows:**
   - n8n workflows are exported to `src/n8n/`
   - Webhook endpoints in `src/webhooks/`

3. **Documentation:**
   - `docs/prd.md` — Product requirements and feature specs
   - `docs/technical.md` — Architecture and implementation details

## Project Status

- [ ] PRD finalized
- [ ] Configuration templates created
- [ ] n8n workflow designed
- [ ] Gmail integration configured
- [ ] AI voice learning implemented
- [ ] Email filtering system built
- [ ] Draft review workflow established

## Files

- `docs/prd.md` — Detailed product requirements
- `docs/technical.md` — Technical architecture
- `config/voice.md` — Voice/tone guidelines
- `config/email-filters.md` — Filter rules
- `src/n8n/` — Exported n8n workflows
- `src/webhooks/` — Custom webhook handlers
