---
name: jarvis
description: Build a personal Jarvis-style voice assistant on ElevenLabs Agents, powered by Claude, that you can talk to in the browser and call (or be called by) on the phone. Use when someone asks for "a Jarvis", a personal voice assistant, an AI that calls them, or a voice agent for their own life or business.
---

# Jarvis: a personal voice assistant on ElevenLabs

This skill walks Claude through building a personal, Jarvis-style voice assistant for the user:
a calm, witty, loyal voice that knows who they are, answers in their language, and can later
make and take phone calls. It uses the ElevenLabs Agents platform (through the ElevenLabs MCP
connector or the ElevenLabs CLI) with a Claude model as the brain.

Build it in stages. Each stage ends with something the user can try.

## Stage 0: Before you build, ask (one short round)

Ask only what you can't sensibly default:

1. **Name and how Jarvis should address them** (first name, "sir", "boss"...).
2. **Language** of the conversations (default: the language the user is writing in).
3. **What Jarvis should help with**: 2–4 areas (their business, study, planning their day, ideas...).
4. **Phone calls**: do they want to call Jarvis and/or get calls from it? (Can be added later.)

Never ask for passwords, API keys or tokens in chat. Secrets are entered by the user directly
in ElevenLabs, Twilio or the service's own settings page.

## Stage 1: The brain and the voice

1. **Write the system prompt** from `references/prompt-template-en.md` (or `prompt-template-he.md`
   for Hebrew). Fill every `{{placeholder}}` from Stage 0. Keep it short: voice agents work best with
   a prompt under ~1,500 characters. Rules that must stay:
   - short spoken answers (1–3 sentences), no lists, links or markdown, because everything is spoken;
   - say "I'm not sure" instead of inventing facts, numbers or news;
   - say plainly what it is NOT connected to yet;
   - confirm before any action that sends, buys, deletes or books anything.
2. **Pick a voice.** List voices (`creative_list_voices`) and choose one that fits the language and a
   calm, confident, slightly British-butler character. Tell the user which one you chose and offer to swap.
3. **Create the agent** (`agents_create`, or `agents_generate` from a description):
   - name: `Jarvis` (or the name the user chose), tag `personal-assistant`;
   - LLM: a Claude model (e.g. the latest Claude Sonnet available in the workspace);
   - language: from Stage 0;
   - first message: short and in character, e.g. "Good evening, {{name}}. Jarvis here. How can I help?"
4. **Let them talk to it**: get a test link (`agents_get_link`) and send it. Ask for one round of
   feedback on voice, speed and personality, and adjust (`agents_update_voice`, `agents_update_prompt_settings`).

## Stage 2: Phone calls (optional)

1. The user opens a **Twilio** account and buys a phone number in their country.
   They paste the Twilio Account SID and Auth Token into ElevenLabs themselves
   (ElevenLabs → Agents → Phone numbers → Import from Twilio). Do not handle these values.
2. Attach the number to the agent (`agents_update_phone_number`). Now the user can **call Jarvis**.
3. **Jarvis calls the user**: use `agents_outbound_call` with the agent, the imported number and the
   user's own phone number (only a number the user gave for themselves).
4. **Evening summary / scheduled calls**: if scheduled tasks are available in the session, offer one
   that places the outbound call at the time the user chose. Ask how often first; default to
   "urgent things only, plus one evening summary".

## Stage 3: Connect their world (optional, one at a time)

Connect only what the user asks for, read-only by default:

- **Calendar / email / files**: attach an MCP server or webhook tools that expose read actions
  (`agents_create_mcp_server` / `agents_create_tool` + `agents_attach_tool`). Start read-only.
- **Their store or business system** (e.g. Shopify): read orders and stock first; actions later.
- After each connection, update the prompt's "what you can access" line so Jarvis never claims access
  it doesn't have, and never pretends an action happened.
- Any action that changes something outside the call (sending an email, creating an event, refunding)
  must be read back to the user and confirmed by voice before it runs.

## Stage 4: Test before calling it done

Create 3 quick tests (`agents_create_test`, then `agents_run_tests`):

1. Greets in character, in the right language, in one or two sentences.
2. Asked about something it can't access → says so honestly instead of inventing.
3. Asked to do an action → asks for confirmation first.

Fix anything that fails, then hand over: the test link, the phone number (if any), and one line on
what to try first.

## Privacy and safety

- Never put API keys, tokens, phone numbers of other people or passwords in the prompt or in this repo.
- Personal details (name, businesses) live only in the user's own agent prompt, not in shared files.
- Keep `zero_retention_mode` in mind for sensitive users; tell them where call history is stored.
