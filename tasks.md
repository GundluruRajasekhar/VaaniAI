# Tasks: VaaniAI

## Done (prototype)
- [x] Landing/overview with problem, users, action path
- [x] Voice agent: speak or type, language detection, 4-language replies
- [x] Spoken output and interrupt (barge-in)
- [x] Retrieval over 7 sample records from 6 source types, with citations
- [x] Confirmation flow, then ticket creation (`#MT-xxxx`)
- [x] Latency, detected language and agent trace displayed
- [x] Knowledge tab with cross-language search and ticket list
- [x] Analytics tab with session stats and ROI calculator
- [x] readme.md, requirements.md, tasks.md

## To do before submission
- [ ] Open `index.html` in Chrome and run the full demo once
- [ ] Record the demo video: one interruption, one Telugu or Hinglish exchange, ideally with background noise played aloud
- [ ] Deploy (GitHub Pages or Vercel) and add the links to `readme.md`
- [ ] Export readme/links as PDF with deployed, video and MVP links if required

## Production roadmap
- [ ] Gemini Live API session (audio-to-audio) with function calling
- [ ] Vertex AI RAG Engine over real manuals, tickets, wiki; multilingual embeddings
- [ ] Real ticketing/CMMS API integration with auth and audit log
- [ ] Noise testing on a real plant floor; headset and microphone guidance
- [ ] Pilot with one plant to measure latency, completion rate, minutes saved, cost per query
- [ ] Bonus: capture spoken feedback into the knowledge base

## Demo script
1. "Machine 12 vibration zyada hai, last maintenance history batao aur service ticket create karo." → answer with sources
2. Interrupt while it speaks
3. Telugu: "Machine 12 కి vibration issue ఉంది" → Telugu reply
4. "Yes" / "avunu" → ticket created
5. Show Knowledge tab (ticket, cross-language search), then Analytics
