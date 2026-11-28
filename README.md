# 🥔 P0tatoshkaa

### Your favorite sarcastic AI-powered Twitch chatbot.

![Version](https://img.shields.io/badge/version-2.0.0--beta.3-blueviolet?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Twitch](https://img.shields.io/badge/Twitch-9146FF?style=for-the-badge&logo=twitch&logoColor=white)
![Status](https://img.shields.io/badge/Development-Active-success?style=for-the-badge)

---

## About

P0tatoshkaa is a custom AI-powered Twitch chatbot designed to make chat more interactive, entertaining and unpredictable.

Powered by locally hosted artificial intelligence, P0tatoshkaa combines witty responses, sarcasm, humor and multilingual communication.

## Features

- AI-powered conversations
- Sarcastic and playful personality
- Multilingual communication
- Multi-channel support
- Colored chat messages
- Randomized command assistance
- Locally hosted AI
- Active development
- Local GWENT card database and keyword lookup
- Direct factual answers for supported GWENT queries
- Short-term conversation memory with separate sessions per viewer and channel
- Context-aware GWENT follow-up questions and typo confirmation for supported queries
- Anti-hallucination safeguards for recognized GWENT questions

## Commands

| Command | Description |
|---------|-------------|
| `!ai <message>` | Talk to P0tatoshkaa or ask about GWENT cards and mechanics |
| `!ahoj` | Get a friendly greeting |

## GWENT Integration — Beta

P0tatoshkaa now uses a local GWENT.ONE database to look up card information rather than relying solely on AI-generated knowledge.

- 1,381 card records, including non-collectible cards and leader abilities.
- 83 recognized gameplay keywords and mechanics.
- Card ability and provision lookups directly from the database for supported questions.
- Exact card names take priority over partial matches; ambiguous partial names can prompt a selection.
- Direct lookup of additional card statistics, including power, armor, rarity, faction, type and Gold/Bronze classification (supported queries; further testing in progress).
- Context-aware follow-up questions about the last discussed card.
- Typo suggestions and confirmation for supported card queries.
- Separate factual GWENT responses and playful general conversation.
- Recognized GWENT queries without matching verified data return a clarification or a not-found response instead of falling back to creative answers.
- Failed card lookups do not establish a verified card in conversation memory.
- Improved topic separation to reduce unsupported GWENT claims in general conversation.
- In-game collection statistics from a verified collection snapshot (1,558 card copies, including duplicate Bronze copies).

Current database snapshot: **14.10.0**. Automatic Balance Council updates are not implemented yet. Anti-hallucination safeguards reduce unsupported claims but do not guarantee accuracy for every formulation. Complex questions and AI-generated translations may still contain inaccuracies. This is an unofficial fan project, not affiliated with CD Projekt RED.

Card data source: [GWENT.ONE API](https://api.gwent.one/). The database is stored locally and is not distributed in this repository.

### Example questions

- `!ai what does Heatwave do?`
- `!ai how many provisions is Renfri?`
- `!ai what is Resilience?`
- `!ai what does Vilgefortz Renegade do?`
- `!ai what is Potato Peeler GWENT card` (example of an unknown-card lookup)

### Conversation Memory

- Remembers up to 10 recent question-and-answer pairs per viewer and Twitch channel.
- Sessions expire after 30 minutes of inactivity.
- Remembers the last discussed GWENT card for supported follow-up questions.
- Memory is kept in RAM and is cleared when the bot restarts; it is not saved to a conversation file.
- General conversation and multilingual follow-up behavior are still being tested.

Example: `!ai what is Renfri?` → `!ai how many provisions?` → `!ai is it gold or bronze?`

## Technology Stack

- Python
- TwitchIO
- Twitch EventSub
- Ollama
- Qwen3 8B

## Changelog

### v2.0.0-beta.3 — Anti-Hallucination Update
- Added safeguards against invented cards, factions and unsupported GWENT facts for recognized queries.
- Improved handling of unknown card names and unclear GWENT questions with explicit not-found responses or requests for clarification.
- Prevented failed lookups from being treated as verified cards in conversation memory.
- Improved topic separation between GWENT and general AI conversation to reduce context-related hallucinations.
- Preserved short-term memory settings (10 question-and-answer pairs; 30-minute inactivity timeout) and the sarcastic personality for general conversation.
- Tested unknown-card handling, ambiguous faction follow-ups, topic clarification, general conversation, Renfri's provision cost and the Doomed mechanic in Twitch chat.

### v2.0.0-beta.2 — Memory & Accuracy Update
- Added short-term, per-viewer and per-channel conversation memory (10 question-and-answer pairs; 30-minute inactivity timeout).
- Added context-aware GWENT follow-up questions and card typo confirmation for supported queries.
- Prioritized exact card names over partial matches while retaining disambiguation for ambiguous names.
- Improved direct card statistic lookups, including Gold/Bronze classification.
- Fixed incorrect answers to supported Gold/Bronze follow-up questions.
- Verified selected card lookups, provision and rarity follow-ups, color classification and typo confirmation in Twitch chat.

### v2.0.0-beta.1 — The GWENT Update
- Added local GWENT.ONE database integration with 1,381 card records and 83 keywords.
- Integrated GWENT knowledge into the existing AI command.
- Added card name recognition and disambiguation for supported queries.
- Added direct database responses for supported card abilities and provision costs.
- Added database and in-game collection statistics.
- Separated factual GWENT responses from sarcastic general conversation.
- Fixed incorrect provision costs and the interpretation of Resilience in tested queries.
- Extended direct lookup to additional card statistics (testing in progress).

### v1.3.1 — Bug Fixes
- Fixed invisible Unicode character handling.
- Improved empty AI command detection.

### v1.3.0 — Command Improvements
- Added randomized command assistance.
- Reduced unnecessary AI requests.

### v1.2.0 — Chat Improvements
- Added colored chat messages.
- Improved AI personality and language instructions.

### v1.1.0 — Multi-Channel Support
- Added support for multiple Twitch channels.
- Added automatic channel ID lookup.

### v1.0.0 — Initial Release
- Introduced P0tatoshkaa.
- Integrated local artificial intelligence.
- Added basic chat commands.

## Development Roadmap

- [x] Local GWENT card database and keyword integration
- [x] Direct card ability and provision lookup for supported questions
- [x] Anti-hallucination safeguards for recognized GWENT queries and tested follow-ups
- [ ] Complete GWENT accuracy and multilingual testing
- [x] Exact-name priority and ambiguous partial-name handling for tested queries
- [ ] Further card name and typo recognition testing
- [ ] Dedicated `!card` command
- [ ] Automatic Balance Council database updates

- [ ] Advanced content moderation
- [ ] Additional chat commands
- [x] Short-term conversation memory
- [ ] Further general conversation memory testing
- [ ] Automatic chat greetings
- [ ] Custom personality settings
- [ ] Official website
- [ ] Management dashboard

## Creator

Developed by [M1rushkaa](https://github.com/M1rushkaa).

[![Twitch](https://img.shields.io/badge/Follow_on_Twitch-9146FF?style=for-the-badge&logo=twitch&logoColor=white)](https://www.twitch.tv/m1rushkaa)

---

Made with love, code and potatoes. 💜

© 2026 P0tatoshkaa. All rights reserved.
