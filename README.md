# 🥔 P0tatoshkaa

### Your favorite sarcastic AI-powered Twitch chatbot.

![Version](https://img.shields.io/badge/version-2.0.0--beta.1-blueviolet?style=for-the-badge)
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
- Card name disambiguation for supported queries.
- Separate factual GWENT responses and playful general conversation.
- In-game collection statistics from a verified collection snapshot (1,558 card copies, including duplicate Bronze copies).

Current database snapshot: **14.10.0**. Automatic Balance Council updates are not implemented yet. Complex questions and AI-generated translations may still contain inaccuracies. This is an unofficial fan project, not affiliated with CD Projekt RED.

Card data source: [GWENT.ONE API](https://api.gwent.one/). The database is stored locally and is not distributed in this repository.

### Example questions

- `!ai what does Heatwave do?`
- `!ai how many provisions is Renfri?`
- `!ai what is Resilience?`
- `!ai what does Vilgefortz Renegade do?`

## Technology Stack

- Python
- TwitchIO
- Twitch EventSub
- Ollama
- Qwen3 8B

## Changelog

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
- [ ] Complete GWENT accuracy and multilingual testing
- [ ] Consistent card name disambiguation across query types
- [ ] Dedicated `!card` command
- [ ] Automatic Balance Council database updates

- [ ] Advanced content moderation
- [ ] Additional chat commands
- [ ] Conversation memory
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
