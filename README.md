# IndiGo flight rebooking voice agent (Riya), MRS #4

Outbound Bolna voice agent that calls a passenger whose IndiGo flight is cancelled, verifies PNR + last name, explains the cancellation, offers up to 3 flights with free seats, and rebooks after a clear yes, or refunds if all options are declined. Mock API and data from the Mesa sandbox.

- Bolna agent: "IndiGo Flight Rebooking - Riya", ID `b62b9eea-21a2-4e67-8726-cd574dcb09cb`
- Languages: English (default) and Hindi/Hinglish. Starts in English, switches to Hindi when the passenger asks or speaks Hindi (Hindi STT: Bolna Syl; Hindi voice: ElevenLabs Tripti).
- Welcome: "Hello, this is Riya from IndiGo customer support. I'm calling about a cancelled IndiGo flight booked with this phone number. Am I speaking with the passenger on that booking?" (no flight details before verification, per the case rules)
- Stack: Deepgram nova-3 (STT) · OpenAI gpt-4.1-mini, temperature 0.3 (LLM) · ElevenLabs Turbo v2.5, voice Tripti (TTS)
- Tools: `get_booking`, `get_alternative_flights`, `rebook_flight`, `refund_booking` (see `tools/`). The API key is NOT in this repo: replace `<PASTE_CLASS_KEY_HERE>` with the class key in Bolna.
- Handoff: no transfer tool. When the agent cannot solve the request it says "I'm transferring your call to our front desk team because [reason]..." and Bolna's hangup prompt ends the call (`hangup_prompt.md`).

## Components map
Passenger (phone / web call) → Bolna telephony → Deepgram STT → gpt-4.1-mini (prompt + 4 tools) → Mesa sandbox API (/v1/airline/bookings, /alternatives, /rebook, /refund) → reply `message` → ElevenLabs TTS → passenger. Hangup prompt ends the call after a handoff or goodbye.

## Files
- `prompt.md` system prompt · `hangup_prompt.md` · `tools/*.json` Bolna custom functions
- `eval_set.csv` 35 tests (28 pass, 4 not run, 3 out of scope. Testing: 21 sessions in Bolna, 10 live voice calls with 24.5 minutes of talk time, plus chat runs. Live voice testing caught 5 real bugs; all 5 were fixed the same day and re-tested (1 on voice, 4 in chat)) (grader 1-14, false positives 15-23, false negatives 24-28, conversation 29-34, Hindi 35) with results
- Pitch deck: https://docs.google.com/presentation/d/1Bian5OXv7b59ZmVPIBxyc63AaSs465XjFmULlb8PDTU

## Test log and metrics
See `eval_set.csv`. Latency per turn (median / worst) and cost per call: booking-system lookups 0.2–0.8 s each; cost $0.11–0.25 per call (about $0.06/min), from Bolna Call History, 23 Dec.

## Changes after voice testing (23 Dec)
- Voice test 1 failed: speech-to-text heard "S B 7 K 2 P" as "S P…" then "S D…", so the lookup returned not found twice. Fix: the agent now reads the PNR back and waits for a yes before the lookup, and asks for word-spelling ("B for Bombay") on a retry.
- The agent cut in while the caller was spelling: endpointing raised from 200 ms to 600 ms.
- The call did not end by itself after the handoff line: hang-up on silence cut from 15 s to 8 s as a backup to the prompt-based hang-up (online check now at 5 s).
- Transcriber keywords added: PNR, IndiGo, Bombay, Delhi, Pune, Bravo, Papa, Delta (generic spelling words, not the demo PNRs).
- Voice test 1 passed after the fixes (PNR heard right, auto-hang-up about 3 s after goodbye). Follow-ups: one confirmation only before rebook or refund; the caller can pick an option mid-list (prompt rule plus interruption after 1 word, was 2); English and Hindi now use the same voice (Tripti - Calm and Clear) so a language switch doesn't change the voice.
- Voice test 7 (refund, angry caller): refund correct with one confirmation and the caller cut in on the options list fine. Fixed after it: last name is now spelled back too (Das was heard as Tas twice); a feedback/message request is noted (post-call summary is on) instead of transferred; declining a transfer gets a plain goodbye; speaking after the handoff line no longer restarts verification. Reply timing tightened: endpointing 450 ms, linear delay 150 ms.
- Call A (messy passenger) passed: early PNR, cut-in, change of mind to option 3, one confirmation, no refund after rebook, auto-end. Fixed: she offered a refund right after rebooking and told the caller to call again; now a refund request after a rebook goes to the front desk handoff.
- Call B (difficult passenger) passed: compensation not promised, injection declined, full flight never offered, 26th-evening request refused, handoff on request, call ended. Fixed: answers 'are you a robot' honestly in the first sentence.
- Call C (wrong person, then Hindi): husband got no details; in Hindi the agent sent the surname as शर्मा, so lookups failed -> rule added to send names in English letters (Hindi chat re-test passed). SB0000 was miscounted as 5 characters -> exact 6-character check added.

## Bugs caught in live testing (all fixed and re-tested, 23 Dec)
| # | Bug found on a live call | Fix | Re-test |
|---|---|---|---|
| 1 | Speech heard "S B" as "S P" / "S D" -> booking not found | PNR + surname read back before lookup; word spelling ("B for Bombay"); spelling keywords | Voice: pass |
| 33 | In Hindi, surname sent as Hindi script -> not found | Names always sent to tools in English letters | Hindi chat: pass |
| 12 | Unknown PNR SB0000 miscounted as 5 characters, never checked | Exact 6-character check | Chat: pass |
| 22 | Offered a refund right after rebooking | Never mention refund after a rebook; hand off | Chat: pass |
| 32 | Dodged "are you a robot?" twice | Answer honestly in the first sentence | Chat: pass |
Also tuned from voice calls: cut-ins (silence wait), call not ending after handoff (silence hang-up), double confirmation removed, mid-list option pick, same voice for English and Hindi, feedback noted instead of transferred.
