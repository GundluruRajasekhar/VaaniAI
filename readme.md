# VaaniAI: Voice-Powered Enterprise Knowledge & Decision Agent

**Industry:** Manufacturing & Field Operations
**Challenge:** Real-time voice-to-voice agent (Gemini Live API) that answers from enterprise knowledge and acts on it.

## Problem
Plant operators, maintenance engineers and field technicians lose 15-30 minutes searching manuals, SOPs, tickets and inventory before acting. Much of that knowledge is in English, while workers think and speak in Hindi, Telugu, Tamil or mixed Hinglish. They cannot stop to type.

## Solution
Speak a request such as *"Machine 12 vibration zyada hai, last maintenance history batao aur service ticket create karo."* VaaniAI:
1. Detects the language (Hinglish, Hindi, Telugu, Tamil, English)
2. Retrieves from manuals, tickets, service history, inventory, SOPs and wiki, including sources in another language
3. Speaks a grounded answer in the user's language and cites sources
4. Reads back the action and asks for spoken confirmation
5. Creates the maintenance ticket

## Files
| File | Purpose |
|---|---|
| `index.html` | Complete working prototype: Overview, Voice Agent, Knowledge, Analytics tabs |
| `requirements.md` | Functional and non-functional requirements, architecture, metrics |
| `tasks.md` | Task checklist, demo script, submission checklist |
| `readme.md` | This file |

## Run
Open `index.html` in Chrome (needed for speech recognition). No build, no server, no API key. If the microphone is unavailable, type or tap the example buttons.

## Demo (3-5 minutes)
1. Voice Agent tab → say or tap the Hinglish example. Note the latency, language, trace and cited sources.
2. Press **Interrupt** (or the mic) while the agent is speaking to show barge-in.
3. Say "yes" / "avunu". A ticket like `#MT-4582` is created.
4. Knowledge tab: see the ticket and run a cross-language search ("వైబ్రేషన్").
5. Analytics tab: session stats and the ROI calculator.

## What is real vs mocked
- **Working in browser:** language detection, multilingual replies, spoken output, confirmation flow, interruption, ticket creation (saved in the browser), latency display, ROI calculator.
- **Mocked:** the knowledge base (7 sample records), the ticket API, and the speech pipeline. The prototype uses browser speech recognition and synthesis, not Gemini audio-to-audio.
- **Production path:** replace `respond()` in `index.html` with a Gemini Live API session on Google Cloud, expose `search_knowledge` and `create_ticket` as function calls, and back retrieval with Vertex AI RAG Engine.
- KPI targets (latency, completion, time saved) are planning assumptions, not measured results.

## Commercial viability
Illustrative default: 200 workers × 6 queries/day × 10 minutes saved at ₹300/hour against ₹8/query gives roughly ₹3.1 lakh monthly savings against ₹2.5k cost. Editable in the Analytics tab. Assumptions must be validated in a pilot.

## Links
- Deployed link: _add here_
- Video link: _add here_
- MVP link: _add here_
