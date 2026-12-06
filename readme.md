AI-Powered Social Media Content Generator, Reviewer & Rewriter

An automated n8n workflow that uses Google Gemini AI to generate, review, improve, and validate social media content for LinkedIn, X (Twitter), and Instagram.

The workflow transforms a single idea and requested tone into three platform-specific drafts, evaluates their quality using an AI reviewer, rewrites drafts that fail the quality threshold, and validates the final X post against its character limit.

🚀 Project Overview

Creating engaging social media content for multiple platforms can be time-consuming. Each platform has different content requirements, character limits, and audience expectations.

This workflow automates the process using AI and n8n.

Simply provide:

A content idea.
A desired writing tone.

The workflow automatically generates three drafts, reviews their quality, improves weaker drafts, and returns structured JSON output.

✨ Key Features
Multi-Platform Content Generation: Creates content for LinkedIn, X, and Instagram.
Custom Tone Selection: Supports different writing styles, such as Inspirational, Professional, Friendly, and Thought-provoking.
Structured JSON Output: Returns organized content in a predictable JSON structure.
AI Content Reviewer: Evaluates each draft against six quality criteria.
Automated Content Rewriting: Rewrites drafts scoring below 7/10.
Character Limit Validation: Ensures the X post does not exceed 279 characters.
Empty Draft Detection: Prevents empty X posts from passing validation.
Character Counting: Uses JavaScript to calculate the actual X post length.
🛠️ Technologies Used
Technology	Purpose
n8n	Workflow automation
Google Gemini	AI content generation
LangChain	AI model integration
Structured Output Parser	JSON output formatting
JavaScript	Character validation and data processing
⚙️ Workflow Architecture

The workflow consists of the following stages:

1. Manual Trigger

Starts the automation manually.

2. Set Idea and Tone

Defines the input parameters.

Example:

json
{
  "idea": "Leadership requires adaptability",
  "tone": "Thought-provoking"
}

3. Generate Three Drafts

Google Gemini generates three platform-specific drafts.

LinkedIn

Maximum 3,000 characters.
Professional and informative.
Strong opening hook.
Useful takeaway.
Ends with a question or CTA.
Relevant hashtags.

X (Twitter)

Maximum 279 characters.
Short and engaging.
Conversational tone.
One central message.
Avoids unnecessary hashtags.

Instagram

Maximum 2,200 characters.
Relatable and engaging.
Strong opening line.
Readable paragraphs.
CTA and relevant hashtags.
4. Initial X Character Validation

Extracts the generated output and checks its structure before the review stage.

5. AI Draft Reviewer

An AI reviewer independently evaluates each platform's draft.

It considers six criteria:

Relevance
Hook
Clarity
Engagement
Platform Fit
Tone

Each draft receives an overall score out of 10.

Approval rules:

Score	Decision
7–10	APPROVED
Below 7	REWRITE REQUIRED
6. AI Draft Rewriter

The rewriting stage uses the reviewer's feedback.

Drafts scoring 7 or above retain their original content.
Drafts scoring below 7 are rewritten.
Original meaning and requested tone are preserved.
Character counts are recalculated.
7. Final X Character Validation

JavaScript performs the final X post validation.

Validation rules:

Condition	Result
279 characters	PASS
280 characters	FAIL
Empty draft	FAIL
Missing X object	FAIL
Missing X draft	FAIL

The character count is calculated using:

javascript
const xLength = [...data.x.draft].length;


If validation fails, the workflow throws an error.

📊 Example Input
json
{
  "idea": "Consistency beats motivation",
  "tone": "Inspirational"
}

📤 Expected Output Structure

The workflow returns structured JSON containing the original and final drafts, review scores, feedback, rewriting status, and character counts.

Example:

json
{
  "linkedin": {
    "original_draft": "Original LinkedIn post",
    "draft": "Final LinkedIn post",
    "score": 8,
    "feedback": "Strong content and clear message",
    "rewritten": false,
    "character_count": 150
  },
  "x": {
    "original_draft": "Original X post",
    "draft": "Final X post",
    "score": 5,
    "feedback": "The opening hook needs improvement",
    "rewritten": true,
    "character_count": 120,
    "validation": "PASSED"
  },
  "instagram": {
    "original_draft": "Original Instagram post",
    "draft": "Final Instagram post",
    "score": 9,
    "feedback": "Eng