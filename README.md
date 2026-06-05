# Slack AI Agent

This repository contains a Slack AI agent that listens for new members joining Slack channels, performs member research, analyzes fit using an AI model, stores results in Postgres, and posts a summary back to Slack.

## Project structure

- `index.js` - application entrypoint
- `db.js` - compatibility wrapper for database exports
- `src/logger.js` - shared logging helper
- `src/database.js` - Postgres connection and persistence functions
- `src/research.js` - company and GitHub research helpers
- `src/analysis.js` - AI analysis logic
- `src/slackAgent.js` - Slack event handling and Express server
- `.github/workflows/ci.yml` - CI workflow using GitHub Actions
- `build.sh` - build step used by CI

## Requirements

- Node.js 18+ (ES modules enabled)
- PostgreSQL database accessible via `DATABASE_URL`
- Slack app credentials
- Optional LangChain/Ollama credentials as required by the model runtime

## Environment variables

Create a `.env` file with the following values:

```env
SLACK_BOT_TOKEN=your-slack-bot-token
SLACK_SIGNING_SECRET=your-slack-signing-secret
SLACK_APP_TOKEN=your-slack-app-level-token
SLACK_PRIVATE_CHANNEL_ID=your-private-channel-id
DATABASE_URL=postgres://user:password@host:port/database
PORT=3000
NODE_ENV=development
COMPANY_NAME=Your Company
COMPANY_PRODUCT=Your Product
```

## Install

```bash
npm install
```

## Run locally

```bash
npm start
```

For development with hot reload:

```bash
npm run dev
```

## Build

The repository includes a `build.sh` helper. In CI it is invoked by GitHub Actions.

```bash
npm run build
```

## Database

The app creates a `member_analyses` table automatically when it starts. It stores member metadata, fit score, insights, recommendations, and research details.

## GitHub Actions

A workflow is defined in `.github/workflows/ci.yml`.

- `build` job checks out code and runs `./build.sh`
- `provenance` job runs the SLSA generator workflow from `slsa-framework/slsa-github-generator/.github/workflows/generator_generic_slsa3.yml@v2.1.0`

## Notes

- Keep secrets out of source control.
- If `NODE_ENV=development`, the app exposes a test endpoint at `/test/analyze-member`.
- `build.sh` is currently a placeholder; add project-specific build tasks there.
