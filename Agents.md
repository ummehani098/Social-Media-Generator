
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

## Platform Character Limits

LinkedIn
Maximum: 3,000 characters.

X
Maximum: 279 characters.

Instagram
Maximum: 2,200 characters.

## n8n Workflow Rules

- Use Structured Output Parser for AI output.
- Validate JSON before publishing.
- Never publish without approval.
- Handle API errors.
- Never expose API keys or credentials.
- Preserve original source ideas.


## AI Draft Reviewer

- Review LinkedIn, X and Instagram drafts.
- Evaluate relevance, hook, clarity, engagement,
  platform fit and tone.
- Score each criterion from 1 to 10.
- Calculate the overall score.
- Approval threshold: 7/10.
- Drafts scoring below 7 must be rewritten.
- Drafts scoring 7 or higher should be preserved.
- Include reviewer feedback.
- Preserve original drafts for comparison.
- Mark rewritten drafts with rewritten: true.
- Mark approved unchanged drafts with rewritten: false.

## Final Validation

- Recheck X after rewriting.
- X must remain below 280 characters.
- Fail execution if the final X draft is empty.
- Fail execution if the final X draft is 280 characters or longer.
- Recalculate final character counts.
