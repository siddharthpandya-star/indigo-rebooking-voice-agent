# One-pager: Aria, IndiGo flight rebooking voice agent

Siddharth Pandya | Section B | MRS #4 | 23 December 2026

## What is in this folder
- `prompt.md`: the full agent prompt and settings
- `tools/`: the four tool JSONs (sandbox key removed)
- `test-log.md`: 14 test cases and results

## Latency (Bolna Call History, Timeline)
- Median reply delay: [median] ms
- Worst reply delay: [worst] ms
- Where the time goes: STT [x] ms, LLM [x] ms, tool call [x] ms, TTS [x] ms
- Mitigations: short replies, a filler line before every tool call, endpointing 250 ms.

## Cost per call
Assumptions (estimates): call length 3 min, all-in cost Rs 7 per minute (replace with the Bolna cost per minute in the agent header).
- Aria: 3 min x Rs 7 = Rs 21 per call
- Human: 5 min x Rs 15 per minute = Rs 75 per call
- With 30% of calls handed to a human: Rs 21 + 0.3 x Rs 75 = Rs 43.5 per call, 42% less than human only.

## Business case (estimates)
- Buyer: IndiGo head of customer support.
- At 100,000 passenger calls a month: Rs 31.5 lakh saved a month, payback about 2 weeks on an assumed Rs 15 lakh set-up.
- Benefits beyond cost: calls passengers before they reach the airport, handles hundreds of calls in parallel, one consistent process with a human on edge cases.
- Sources: IndiGo investor relations (flights and passengers per day); VoxTurn via Tribune India (human cost per minute); Caller.digital (AI voice cost per minute). Calls per month and set-up cost are assumptions.

## Pilot
4 weeks: shadow mode, one route live (about 500 calls), three routes, review. Go if 65%+ of calls resolve without a human, zero rebooks or refunds without consent and CSAT at or above today. No-go on any write without a clear yes.
