
# AGENTS.md

## Project Overview
This project uses n8n to automate
social media content generation and publishing.

Platforms:
- LinkedIn
- X (Twitter)
- Instagram

## AI Agent Instructions

- Generate platform-specific content.
- Follow the requested tone.
- Avoid repetitive content.
- Use clear and engaging language.
- Return valid JSON.
- Never include explanations outside JSON.

## Output Structure

{
  "source_idea": "string",
  "requested_tone": "string",
  "linkedin": {
    "draft": "string",
    "character_count": 0,
    "hashtags": []
  },
  "x": {
    "draft": "string",
    "character_count": 0,
    "hashtags": []
  },
  "instagram": {
    "draft": "string",
    "character_count": 0,
    "hashtags": []
  }
}

## Validation Rules

- X maximum: 279 characters.
- LinkedIn: professional and engaging.
- Instagram: conversational and engaging.
- Character counts must be accurate.
- Hashtags must be relevant.

## n8n Workflow Rules

- Use Structured Output Parser for AI output.
- Validate JSON before publishing.
- Never publish without approval.
- Handle API errors.
- Never expose API keys or credentials.
- Preserve original source ideas.
