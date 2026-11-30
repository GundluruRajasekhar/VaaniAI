# Requirements: VaaniAI

## 1. Target user and setting
- **Users:** plant operators, maintenance engineers, field technicians, regional supervisors
- **Setting:** plant floor, field sites, vehicles: noisy, hands busy, keyboard impractical
- **Friction:** 15-30 minutes of searching across manuals, SOPs, tickets and inventory before acting

## 2. Functional requirements
| ID | Requirement | Prototype status |
|---|---|---|
| F1 | Voice as primary input, with spoken replies | Browser speech APIs |
| F2 | Natural turn-taking and mid-speech interruption | Interrupt button and mic barge-in |
| F3 | English, Hindi, Telugu, Tamil and code-switched (Hinglish) input | Script and keyword detection |
| F4 | Reply in the user's language | 4 languages |
| F5 | Cross-language retrieval (Telugu wiki, Hindi SOP, English manuals) | Sample records, searchable |
| F6 | Multi-source knowledge: manuals, tickets, service history, inventory, SOPs, wiki | 6 sources shown |
| F7 | Synthesised answer with source citations | Source IDs listed |
| F8 | Spoken read-back and confirmation before any action | Yes/no flow |
| F9 | Real backend action: create maintenance ticket | Mock, stored in browser |
| F10 | Visible response latency | Shown per response |
| F11 | Noise resilience in field conditions | Not in prototype; production via Gemini Live native audio, headset mics and noise suppression |
| F12 | Bonus: capture spoken feedback into the knowledge base | Not built |

## 3. Non-functional requirements
- Target response under 1.5 s (assumption to validate)
- No API key or server needed for the demo
- Works offline in Chrome apart from speech recognition, which may use the browser's speech service
- Responsive layout; no external dependencies

## 4. Architecture (production)
Voice → Gemini Live API (audio-to-audio) → language ID → cross-language embeddings → Vertex AI RAG Engine (PDFs, tickets, wiki, inventory) → grounded answer with citations → spoken confirmation → action layer (Ticket, Inventory, Work Order APIs) → execution.

Safety: every write action needs spoken confirmation; answers cite sources; low-confidence answers should say so and offer escalation.

## 5. Success metrics
| Metric | Target (assumption) |
|---|---|
| Response latency | < 1.5 s |
| Task completion rate | ≥ 90% |
| Search-time reduction | ~65% |
| Cost per resolved query | ~₹8 |
| Language coverage | 4 languages at launch |

Measure all of these in a pilot before claiming them.

## 6. Out of scope for the prototype
Real Gemini Live audio streaming, real RAG, real ticketing integration, authentication, acoustic noise testing.
