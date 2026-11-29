# AI Appointment Booking Agent

An AI-powered Telegram bot that books appointments from plain-English messages, such as "Book a meeting tomorrow at 4pm to discuss the project." The bot extracts the date, time, and purpose, checks Google Calendar, creates the event if the slot is free, and replies with a confirmation. If a detail is missing, it asks for it.

## Demo Video
https://drive.google.com/file/d/1qkTb6oUxZqsvSJVMlmiPcEr5jQrYNihZ/view?usp=sharing

## How It Works
1. The user sends an appointment request to the Telegram bot.
2. n8n receives the message through a Telegram Trigger node.
3. An HTTP Request node sends the text to the Groq API, which extracts the date, time, and purpose.
4. A Code node (JavaScript) parses the AI response into usable fields.
5. An IF node checks whether any detail is missing:
   - If something is missing, the bot asks the user for it.
   - If everything is present, the workflow continues.
6. A Google Calendar node checks availability for the requested slot.
7. A second IF node decides what happens next:
   - If the slot is free, the event is created and a confirmation is sent on Telegram.
   - If the slot is taken, the bot tells the user and asks for another time.

## Tools Used
- **Telegram Bot API:** receiving and sending messages
- **n8n (Cloud):** workflow automation
- **Groq API:** understanding the natural-language request
- **Google Calendar API:** checking availability and creating events

## Setup
1. Create a Telegram bot with BotFather and copy the bot token.
2. Get an API key from Groq.
3. Create a Google Cloud project, enable the Calendar API, and set up OAuth credentials.
4. Import `workflow.json` into n8n.
5. Add your Telegram token, Groq API key, and Google Calendar credentials to the relevant nodes.
6. Activate the workflow and message your bot on Telegram.

## Known Limitation
The bot handles one message at a time. If a request is incomplete and the bot asks for missing details, the next reply is treated as a new request instead of continuing the same booking. Multi-turn memory would be a good future improvement.

## Deliverables
- `workflow.json`: exported n8n workflow
- `Prompt.md`: all prompts used
- Demo video: linked above
- GitHub repository: https://github.com/Gur070/ai-appointment-booking-agent
