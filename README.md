# CodeForge: Interview Practice App

A browser-based coding interview trainer with Python and SQL problems, a 30-day daily challenge, timers, and streak and accuracy tracking. It also has an AI coach that explains optimal solutions.

## Built with AI

I don't write web code. This project was built almost entirely by **Claude (Anthropic)** through an iterative conversation. My role was:

- Describing what I wanted the app to do
- Testing it as a user and reporting bugs
- Directing fixes across multiple versions (v4 → v6)

Bugs I found and had fixed include:

- Syntax errors not being highlighted in the editor
- SQL problems not showing the database schema
- The SQL editor labeled "Python 3"
- False syntax errors on valid code
- The AI coach failing outside of Claude.ai

## Features

- Python and SQL practice problems
- Code editor with syntax highlighting and live error detection
- Daily challenge, countdown timers, and streak tracking
- AI-powered test feedback and solution coaching

## Using the app

AI features (Run Tests, Submit, Give Up) require **your own Anthropic API key**:

1. Get a key at [console.anthropic.com](https://console.anthropic.com).
2. Click **API Key** in the app header and paste it in.

The key is stored only in your browser's local storage and is sent only to Anthropic. The editor, problems, and linting work without a key.

## Limitations

- Tests are evaluated by the AI, not by actually running your code, so results can occasionally be wrong.
- Progress is saved only in your browser, not across devices.

## Tech

HTML, CSS, JavaScript, CodeMirror, Anthropic Claude API
