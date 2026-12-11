# Jarvis: a Claude skill that builds your own voice assistant

> A Claude skill that builds a personal, Iron-Man-style **Jarvis** voice assistant for you, on
> [ElevenLabs Agents](https://elevenlabs.io/agents) with a Claude model as its brain.
> Talk to it in the browser, call it on the phone, or let it call you with an evening summary.

Yes: this skill was written by Claude, so that Claude can build a Jarvis. 🙂

## What you get

- A voice agent with a Jarvis personality: calm, sharp, dry humor, short spoken answers.
- Works in your language (templates included for **English** and **Hebrew**).
- Optional: a phone number (via Twilio), so you can call Jarvis and Jarvis can call you.
- Optional: read-only connections to your calendar, email, files or store, added one at a time.
- Built-in honesty and safety rules: it says what it can't access, never invents facts,
  and asks for a clear "yes" before any action.

## Install

1. Download this repo (or just the `skills/jarvis` folder).
2. In Claude, add it as a skill (Settings → Capabilities → Skills → upload the `jarvis` folder as a zip),
   or copy `skills/jarvis` into your Claude Code skills folder (`~/.claude/skills/jarvis`).
3. Connect the **ElevenLabs** connector in Claude (or have the ElevenLabs CLI available).

## Use

Just ask Claude:

> Build me a Jarvis.

Claude asks four quick questions (your name, language, what Jarvis should help with, phone calls or not),
then builds the agent, picks a voice, sends you a link to talk to it, and tests it.

## What's inside

```
skills/jarvis/
├── SKILL.md                          # the step-by-step build instructions for Claude
└── references/
    ├── prompt-template-en.md         # Jarvis system prompt, English
    └── prompt-template-he.md         # Jarvis system prompt, Hebrew
```

## Privacy

This repo contains **no keys, tokens, phone numbers or personal data**. Your details live only in
your own ElevenLabs agent. Twilio and other credentials are entered by you, directly in their own
settings pages, never in chat.

## Author

Made by **David Shmuel** (Jerusalem), built together with Claude.

## License

MIT
