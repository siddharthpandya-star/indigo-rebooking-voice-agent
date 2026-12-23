# One-pager: Aria, IndiGo flight rebooking voice agent

Siddharth Pandya | Section B | MRS #4 | 23 December 2026

## The idea
When an IndiGo flight is cancelled, Aria calls each passenger first. She verifies the booking (PNR and last name), explains the cancellation, offers up to three flights with free seats, then rebooks one after a clear yes, or gives a full refund if the passenger declines all options. If she cannot verify the passenger, or the passenger asks for a person, she points them to IndiGo customer support and ends politely.

## Stack
Bolna cascaded engine: Deepgram (speech to text), Bolna-hosted Gemma 4 26B (language model), ElevenLabs Turbo v2.5 (text to speech). Four custom tools on the Mesa sandbox API.

## Latency (Bolna execution log of one full web call, 5 turns)
- Time from end of caller speech to first Aria audio: median 441 ms, worst 508 ms.
- Where the time goes: language model about 160 to 400 ms (up to 0.8 s on a long reply), text to speech first audio about 80 to 130 ms, each API call about 0.55 s.
- A turn with a tool call answers in about 3.7 s (refund) or 6.0 s (verification then flight options, two chained tools). A filler line plays at about 0.3 s, so the longest silence after a filler was about 1.2 s.
- Bolna waits about 2 s between the model choosing a tool and calling it, while the filler line plays. This is the biggest delay on tool turns.

## Cost per call
- Aria: $0.11 average per call over 14 Bolna calls (about 1 min 43 s each, test calls included), about Rs 10 at an assumed Rs 90 per US dollar.
- Human agent (estimate): 5 minutes at Rs 15 per minute, about Rs 75 per call.
- If 30% of calls still need a human: Rs 10 + 0.3 x Rs 75 = Rs 32.5 per call, 57% less than human only.

## Business case (estimates)
- Buyer: IndiGo head of customer support.
- At 100,000 passenger calls a month: Rs 42.5 lakh saved a month, payback about 2 weeks on an assumed Rs 15 lakh set-up.
- Beyond cost: calls passengers before they reach the airport, handles many calls in parallel, one consistent process, with a human team for the calls she cannot resolve.
- Sources: IndiGo investor relations (flights and passengers per day); VoxTurn via Tribune India (human cost per minute). Calls per month, set-up cost and the exchange rate are assumptions.

## Pilot
4 weeks: shadow mode, one route live (about 500 calls), three routes, review. Go if 65% or more of calls resolve without a human, there are zero rebooks or refunds without consent, and CSAT is at or above today. No-go on any write without a clear yes.
