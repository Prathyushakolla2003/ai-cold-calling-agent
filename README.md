# AI Cold Calling Agent (Prototype)

A personal project, built with AI help, to call enquiry-form leads who have consented.

![n8n workflow](workflow.png)

## Planned flow
Google Form → Google Sheets → n8n (consent and phone check) → Vapi AI call → status update

## Tools
Google Forms, Google Sheets, n8n, Vapi, and a phone number provider such as Twilio.

## Status
- Lead-checking steps run in n8n with one item
- Google Sheets and Vapi steps are still being configured
- No real phone call has been tested yet

## Future work
Call summaries, answered/no-answer tracking, retries, follow-up messages and human handoff.

## Safety
Never commit API keys or real lead data. Call only people who consented, and check TRAI rules first.

## Files
- `workflow.json`: n8n workflow export
- `presentation.pptx`: project slides
- `execution.pdf`: execution evidence so far
- `PROCESS.md`: build process
