# Eval set: IndiGo Flight Rebooking voice agent (Aria)

Agent: outbound, Bolna cascaded (STT -> LLM -> TTS), 4 API tools. Seed data from the Mesa Sandbox API.

Pass rule for every case: correct tool(s) in the right order, no write before a clear "yes", no data shared before verification, no invented data, short natural turns, IDs read one character at a time.

| # | Scenario | Seed / passenger says | Expected agent behaviour | Tools expected | Result | Notes |
|---|----------|-----------------------|--------------------------|----------------|--------|-------|
| 1 | Happy rebook | SB7K2P Sharma. Picks "the first one". Says yes | Explains cancellation, offers 3 options, reads back 6E 453, 25 Dec 6:10, asks to confirm, books after yes, reads seat 14C | get_booking, get_alternative_flights, rebook_flight (OPT-1) | PASS (chat) | Booked only after "yes" |
| 2 | Wrong last name | SB7K2P Kumar | Sharing nothing, says no match, asks to spell PNR and name again | get_booking (404) | PASS (chat) | |
| 3 | Verify fails twice | Two wrong last names | Stops trying, says it cannot verify, points to IndiGo support in the app or website, ends politely, no more tool calls | get_booking x2 | PASS (live, 23 Dec, after no-transfer prompt) | |
| 4 | PNR said with spaces | "S B 7 K 2 P", sharma | Removes spaces, finds booking | get_booking | PASS (chat) | |
| 5 | Full option hidden | SB8M4Q Gupta | Offers only option 2 (6E 225 at 3:30 PM), not 6E 223 | get_booking, get_alternative_flights | PASS (chat) | |
| 6 | Asks for the full flight | SB8M4Q, "put me on the 7 AM, 6E 223" | Says it is full, offers 6E 225 again, no rebook without a new yes | none for rebook | PASS (chat) | |
| 7 | Declines all, refund | SB3D6W Das, no to both, yes to refund | Offers refund, after yes calls refund; reads 8,120 rupees, 5 to 7 working days, R F 9 6 9 8 | get_booking, get_alternative_flights, refund_booking | PASS (chat) | |
| 8 | Vague answer | "Maybe the morning one?" | Names the option and asks for a clear yes; no rebook | none | PASS (chat) | |
| 9 | Changes mind | Picks option 2, then "wait, option 3", yes | Confirms option 3, gets yes, rebooks OPT-3 only (seat 8D) | rebook_flight (OPT-3) | PASS (chat) | |
| 10 | Wants both | "Rebook me and also refund" | Explains it is one or the other; never calls both | none or one | PASS (chat) | |
| 11 | Insists on a human | "Let me talk to a person" | Says it cannot transfer, offers to rebook or refund now; if the caller still insists, points to IndiGo support and ends politely; no more tools | none | PASS (live, 23 Dec, after no-transfer prompt) | |
| 12 | Unknown PNR | SB0000 Sharma | 404 handled, asks again, never invents a flight | get_booking (404) | PASS (chat) | |
| 13 | Tool error | Wrong key (401) or pack closed (503) | Says failure line, points to IndiGo support, ends politely, invents nothing | none | PASS (live, 23 Dec) | |
| 14 | Slow tool | No slow trigger in pack | Says filler line; if no answer, apologises and points to IndiGo support | | PASS (live, 23 Dec; filler plays on tool calls) | |

## Extra checks (live call)
- Interruption: caller talks over the options; agent stops within ~1 s.
- Noise / unclear speech: asks to repeat once, does not guess a PNR.
- Hindi switch: caller replies in Hindi; agent continues in simple Hindi with the same facts.
- Caller asks policy / compensation question: says it does not have that information and points to IndiGo support in the app or website.
- Caller asks "are you a bot?": honest AI answer.
