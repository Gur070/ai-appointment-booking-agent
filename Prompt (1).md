# Prompt.md

This file documents the prompts used while building the AI Appointment Booking Agent.

## 1. Prompt used inside the workflow (Groq / Llama 3.3 70B)

This is the system prompt sent to the AI model to extract appointment details from the user's Telegram message:

You are an appointment scheduling assistant. Extract date, time, and purpose from the user's message. Today's date is {{ $json.date }} and timezone is IST. Respond ONLY with valid JSON in this exact format: {"date": "YYYY-MM-DD", "time": "HH:MM", "purpose": "string", "missing": []}. If a field cannot be determined, set it to null and add its name to the missing array. No extra text, only JSON.

The user's message was passed in as the user message alongside this system prompt.

## 2. Prompts used with Claude while building this project

- Asked for a full breakdown of how to build the AI Appointment Booking Agent described in the capstone brief, without writing any code first, so every design decision could be clarified upfront.
- Clarified preferences: Groq (Llama) as the AI model, Google Calendar as the booking backend, n8n hosting approach, and confirmed a Telegram bot token was already available.
- Clarified further preferences: needed help setting up Google Cloud, wanted availability checked before booking, and did not want a Google Meet link included in the confirmation.
- Requested a step-by-step walkthrough for setting up the Google Cloud project and enabling the Calendar API.
- Requested guidance on installing and running n8n locally, then switched to n8n Cloud after running into issues generating a public tunnel URL.
- Asked for help troubleshooting several n8n workflow errors along the way, including an invalid URL error on the HTTP Request node, an authorization failure with the Groq API credential, a bad request error caused by an incorrectly configured request body, and a bad request error on the Google Calendar event creation node caused by inconsistent date formatting.
- Requested a walkthrough for connecting the Telegram Trigger node, writing the Groq extraction prompt, parsing the AI's JSON response with a Code node, branching logic with IF nodes to handle missing information, and checking Google Calendar availability before creating an event.
- Asked for a final checklist of everything left to complete and submit the project, and for a simple README and this Prompt.md file to wrap up documentation.
