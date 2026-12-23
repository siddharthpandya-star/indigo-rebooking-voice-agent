# Aria: IndiGo flight rebooking voice agent

Outbound voice agent (Bolna) that calls a passenger whose flight is cancelled, verifies PNR + last name, explains the cancellation, offers up to 3 flights with free seats, then rebooks one (after a clear yes) or refunds if all are declined, or transfers to a human.

Case study with mock API and mock data. Not affiliated with or endorsed by IndiGo.

- **Bolna agent ID:** see submission form
- **Author:** Siddharth Pandya, Section B, Mesa School MRS #4, 23 December 2026

## Architecture
```mermaid
flowchart LR
  P[Passenger phone / web call] --> STT[STT: Deepgram nova-3]
  STT --> LLM[LLM: Gemma 4 26B, Bolna-hosted]
  LLM --> TTS[TTS: ElevenLabs Turbo v2.5]
  TTS --> P
  LLM -->|custom functions| API[Mesa Sandbox API]
  API -->|message + data| LLM
  LLM -->|human needed| T[Bolna Transfer Call]
  subgraph Bolna
    STT
    LLM
    TTS
    T
  end
```

## Call flow
Intro -> ask PNR + last name -> `get_booking` (verify) -> explain cancellation -> `get_alternative_flights` -> passenger picks and says yes -> `rebook_flight` -> read back flight, date, time, seat -> close.
Branches: wrong details twice -> transfer; option full (409) -> offer the others; declines all -> full refund after a yes (`refund_booking`); asks for a person -> Transfer Call. Never both rebook and refund.

## Files
- `prompt.md`: welcome message, hangup prompt, full prompt, settings, Transfer Call config
- `tools/`: the four Bolna custom-function JSONs (sandbox key replaced by `<MESA_SANDBOX_KEY>`)
- `test-log.md`: 14 test cases with results
- `one-pager.md`: latency, cost per call, business case

## Setup
1. Bolna Agent Studio: Build from scratch. Paste welcome message, prompt sections and hangup prompt from `prompt.md`. Apply the settings listed there.
2. Tools tab: Custom Function, Write manually. Paste each file from `tools/` and replace `<MESA_SANDBOX_KEY>` with the class key.
3. Tools tab: add Transfer Call with the description and message from `prompt.md`.
4. Save agent. Test in Chat with agent, then Web Call.

## Guardrails
No write without a clear yes after read-back. Verify first, share nothing before. Speak only tool results. Failure line and human transfer on tool errors, no retry on writes. Honest AI disclosure.

## Limits
Mock API only. Compensation rules are not modelled. Tool-error and slow-tool behaviour depends on the prompt failure line, since the pack has no slow trigger.
