# PlanWAIZ

A weekly planner that fits flexible work around fixed commitments. Tell it “I’m 45 minutes late” and review a revised schedule before syncing it to Google Calendar.

[Run locally](#run-locally) · [Try a scenario](#try-a-scenario) · [Telegram commands](#telegram-commands) · [Integrations](#optional-integrations)

## How it works

The planner separates **events** with fixed times from **tasks** that can move or split into smaller blocks. A language model can interpret requests, while a rule-based scheduler decides where work fits. The calendar view lets you review the result before accepting it.

```mermaid
flowchart TD
    A[Web UI or Telegram] --> B{Request type}
    B -->|Command| C[Command parser]
    B -->|Natural language| D[Agent or local parser]
    C --> E[Tasks and fixed events]
    D --> E
    E --> F[Rule-based scheduler]
    F --> G[Review proposed week]
    G -->|Revise| E
    G -->|Accept with sync enabled| H[Google Calendar]
```

## Run locally

Use a recent Node.js release and npm. The web app runs without API credentials or external packages.

```sh
git clone https://github.com/benjaminbelaunde/planWAIZ.git
cd planWAIZ
cp .env.example .env
npm start
```

Open [localhost:3000](http://localhost:3000) and set your work hours and preferences. Leave credentials blank for the local demo.

## Try a scenario

1. Add a fixed meeting tomorrow afternoon.
2. Enter `/add Finish deck in 120m by tomorrow 5pm priority high`.
3. Run `/plan` and check how the deck fits around the meeting.
4. Enter `/replan delayed 45`. Compare the new proposal with the first one. The meeting stays fixed.
5. If you need shorter work sessions, try `/split <task-id> 3` with the task’s ID and plan again.

## Tests

```sh
npm test
```

## Optional integrations

### Natural language

To enable natural-language Telegram handling and explicit online factual lookups, add these to `.env`:

```bash
OPENAI_API_KEY=your_key_here
OPENAI_MODEL=gpt-5.4
```

If `OPENAI_API_KEY` is missing, the app falls back to a local heuristic parser and disables real online lookup.

### Telegram commands

Send these to `POST /api/telegram/webhook` using a Telegram update payload, or mirror them in the UI:

- `/setup`
- `/add Finish deck in 120m by tomorrow 5pm priority high`
- `/plan`
- `/replan delayed 45`
- `/split <task-id> 3`
- `/accept`
- `/reject`

For real Telegram testing, `TELEGRAM_CHAT_ID` is not needed. The bot replies to whichever chat sent the command and stores the latest chat it saw.

Non-command natural language now also works. Examples:

- `I need to finish the investor deck tomorrow before 5`
- `Tomorrow night dinner`
- `Tomorrow dinner at a pizza place in Berkeley`
- `Plan my week around my meetings`
- `I'm 45 minutes late`
- `Break down the investor deck into 3 parts`
- `What are the opening hours for my gym tonight?`

### Google Calendar

To enable sync, supply a valid `GOOGLE_ACCESS_TOKEN` with Calendar scope in `.env`. The server uses:

- `GET /calendar/v3/calendars/{calendarId}/events`
- `POST /calendar/v3/calendars/{calendarId}/events`

If the token is missing, the app stays fully usable in local-only mode and reports the sync limitation in the UI.

## Limitations

This prototype stores data in local JSON files and uses a manually supplied Calendar token. Keep credentials and personal schedules out of version control. Use test data when evaluating the integrations.
