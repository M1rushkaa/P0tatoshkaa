# 🥔 P0tatoshkaa

### Your favorite sarcastic AI-powered Twitch chatbot.

![Version](https://img.shields.io/badge/version-2.0.1-blueviolet?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Twitch](https://img.shields.io/badge/Twitch-9146FF?style=for-the-badge&logo=twitch&logoColor=white)
![Status](https://img.shields.io/badge/Development-Active-success?style=for-the-badge)

---

## About

P0tatoshkaa is a custom, locally powered AI Twitch chatbot designed to make chat useful, interactive and entertaining. It combines practical answers, playful sarcasm and a dedicated factual GWENT mode.

Current version: **2.0.1 — Natural Conversation & Accuracy Update**. Version 2.0.0 introduced the first non-beta release of the GWENT integration.

## Features

- General AI conversations, explanations and practical advice with optional sarcasm and humor.
- English-first communication with multilingual capabilities.
- Separate general AI and factual GWENT modes.
- Case-insensitive bot mentions, shared with the general AI command.
- Multi-channel support, colored chat messages and randomized command assistance.
- Local Qwen3 8B inference with startup preloading and a 30-minute model keep-alive.
- Short-term, per-viewer and per-channel conversation memory.
- Local GWENT card and keyword database with automatic updates.
- Smart card and keyword search, typo suggestions and variant disambiguation.
- Direct database answers for supported GWENT queries and anti-hallucination safeguards.
- Input and output safety filtering, with playful safe responses to blocked requests.
- Command cooldown to reduce spam.

## Commands

| Command | Description |
|---------|-------------|
| `!ai <message>` | Ask a general question or chat with P0tatoshkaa |
| `@p0tatoshkaa <message>` | Alternative to !ai; capitalization does not matter |
| `!gwent <question>` | Ask about GWENT cards, statistics or mechanics without sarcasm |
| `!ai` / `!gwent` | Receive randomized command assistance with usage examples |

The original test command `!ahoj` has been removed. General AI mode can discuss GWENT as a game, including opinions and comparisons. Recognized requests for specific card facts are directed to `!gwent`.

## GWENT Integration

P0tatoshkaa uses a local GWENT.ONE database for card information instead of relying solely on AI-generated knowledge.

- Direct card ability, power, provision, armor, rarity, faction, type and Gold/Bronze lookups for supported queries.
- Exact card names take priority; ambiguous, shortened or misspelled names can prompt a selection.
- Fuzzy search for card names and gameplay keywords, including shortened names.
- Natural-language confirmation, rejection and variant selection for suggested matches. Common confirmations are handled directly; more complex formulations can be interpreted by Qwen3, with card selection and factual data constrained to database matches.
- Improved handling of omitted apostrophes, misspellings within sentences and follow-up card names.
- Repeated or unclear selection requests preserve the pending candidates and original question instead of silently discarding them.
- Variant discovery and counting from database matches rather than model guesses.
- Context-aware questions about the last discussed card and selection of another variant.
- Preservation of the requested statistic when a user selects a suggested card variant.
- Explicit not-found responses or requests for clarification when verified information is unavailable.
- The initial 14.10.0 snapshot contained 1,381 card records (including non-collectible records) and 83 recognized keywords. These counts may change with updates.
- Historical in-game collection snapshot: 1,558 card copies, including duplicate Bronze copies; this is not a count of unique database records.

### Automatic database updates

- Checks for a newer database at startup and every six hours while running.
- Validates downloaded data before replacing the local database and reloads it without restarting the bot.
- Preserves the previous working database if a download or validation fails.
- Saves database backups and JSON change logs for power and provision changes.

The developer observed a successful live update from **14.10.0 to 14.12.0**, reporting 68 power/provision changes, followed by a successful no-new-version check. Future updates depend on the availability and compatibility of the GWENT.ONE API.

Card data source: [GWENT.ONE API](https://api.gwent.one/). The database is stored locally and is not distributed in this repository. This is an unofficial fan project, not affiliated with CD Projekt RED.

### Example questions

- `!gwent what does Heatwave do?`
- `!gwent how many provisions?`
- `!gwent what is asimilate?` → confirm with `!gwent yes` or a natural affirmation
- `!gwent how many provision has velgefotz` → select the intended Vilgefortz variant
- `!gwent how many Vilgefortz cards are there?`
- `!gwent what is Potato Peeler?` (unknown-card lookup)
- `!ai why is the sky blue?`
- `@P0tatoshkaa tell me a joke`

### Conversation Memory

- Up to 10 recent question-and-answer pairs per session, separated by viewer, Twitch channel and mode.
- `!ai` and bot mentions share general conversation memory; `!gwent` has separate memory.
- Sessions expire after 30 minutes of inactivity.
- Remembers the last discussed GWENT card for supported follow-up questions.
- Memory is kept in RAM and cleared when the bot restarts.

## Technology Stack

- Python
- TwitchIO
- Twitch EventSub
- Ollama
- Qwen3 8B
- GWENT.ONE API

## Testing and Limitations

Version 2.0.0 was reported to pass 48 automated tests on simulated data; the revised 2.0.1 package was reported to pass 82. In live Twitch testing of the revised 2.0.1, repeating a misspelled Vilgefortz query preserved both candidates, `just vilgefortz` selected the base card, the subsequent provision question returned 9, and `yea this` confirmed Korathi Heatwave. General GWENT discussion and redirection of specific card questions were also tested during the 2.0.1 development cycle. The developer also tested the bot live on Twitch, including general factual answers, arithmetic, shared AI/mention context, misspelled card and keyword lookups, variant selection and counting, unknown-card handling, database updates and two attempts to elicit racial slurs.

General AI answers are generated locally without live web browsing and may be inaccurate or outdated. GWENT safeguards, fuzzy matching and safety filters reduce errors and harmful output but cannot guarantee perfect accuracy or moderation. Some ambiguous follow-ups may return a card description rather than the intended statistic. Natural-language intent classification can misinterpret a reply, and successful live examples do not establish that all formulations will work. English is preferred; multilingual behavior has not been exhaustively tested.

## Changelog

### v2.0.1 — Natural Conversation & Accuracy Update
- Allowed general AI discussion of GWENT, including opinions, recommendations and game comparisons, while preserving the dedicated factual command for recognized card queries.
- Improved card name normalization, including missing apostrophes, conversational wording and typos within questions.
- Added flexible confirmation and rejection, with Qwen3-assisted semantic interpretation of more complex replies and variant selections.
- Kept card selection constrained to database candidates and card facts grounded in the database.
- Fixed loss of pending card choices when a user repeats a misspelled query; preserved the original question during selection.
- Preserved automatic database updates, separate conversation memory and safety filters.
- Consolidated iterative fixes into one version. Selected regression cases were tested live in Twitch chat; 82 automated tests were reported on simulated data.

### v2.0.0 — The GWENT Update
- Finalized the dedicated GWENT mode and general AI mode.
- Prioritized useful, substantive AI answers over forced jokes; retained playful sarcasm.
- Added repeated-answer detection and retry behavior, increased the general AI reply limit to 300 characters and removed Markdown emphasis markers.
- Added database-driven fuzzy search for shortened and misspelled card names and gameplay keywords.
- Added variant discovery, counting, selection and support for questions about another variant.
- Fixed singular/plural provision query handling and retained the requested statistic during variant selection.
- Preserved automatic database updates, backups, JSON change logs, memory and safety filters.
- Verified selected regression cases and safety checks in live Twitch chat.

### v2.0.0-beta.5 — Stability & Startup Update
- Improved separation of general AI and GWENT conversation.
- Restored explicit not-found responses, typo suggestions and confirmation.
- Added Qwen3 startup preloading and a 30-minute model keep-alive.
- Preserved automatic database updates and safety filtering.

### v2.0.0-beta.4 — Dual Mode & Safety Update
- Added dedicated `!gwent` command and case-insensitive bot mentions for general conversation.
- Removed the test greeting command `!ahoj`.
- Separated general AI and GWENT conversation memory.
- Added randomized GWENT command assistance with examples.
- Added input/output safety filters and cooldown protection.
- Implemented automatic GWENT database checks, backups and JSON change logs.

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

- [x] Local GWENT database and keyword integration
- [x] Direct card ability and statistic lookup for supported questions
- [x] Dedicated `!gwent` mode and case-insensitive mentions
- [x] Automatic Balance Council database updates
- [x] Short-term conversation memory with separate modes
- [x] Smart typo suggestions and variant disambiguation
- [x] Basic safety filtering and anti-hallucination safeguards
- [x] Startup model preloading
- [ ] Continued accuracy, multilingual and moderation testing
- [ ] Additional chat commands and custom personality settings
- [ ] Automatic chat greetings
- [ ] Official website
- [ ] Management dashboard

## Creator

Developed by [M1rushkaa](https://github.com/M1rushkaa).

[![Twitch](https://img.shields.io/badge/Follow_on_Twitch-9146FF?style=for-the-badge&logo=twitch&logoColor=white)](https://www.twitch.tv/m1rushkaa)

---

Made with love, code and potatoes. 💜

© 2026 P0tatoshkaa. All rights reserved.
