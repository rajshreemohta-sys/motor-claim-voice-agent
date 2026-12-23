# Motor claims voice agent: technical summary

**What it does.** A caller in English or Hindi verifies a motor policy, then files a new claim or hears the status of one. Injuries, disputes and failed verification are referred to a colleague and the call ends. There is no live transfer and no callback booking.

**Try it.** https://mrs-motor-claim-voice-demo.vercel.app (student prototype, mock data, not an Acko service)
**Agent ID.** `c3a7a58f-2d53-4af6-8bdc-ae198a76e7c1`

## How it works

Browser call widget → Bolna (speech-to-text → gpt-5.4-mini → text-to-speech) → three mock API tools: `verify_policy`, `get_claim_status`, `file_claim`.

## Safeguards (written in the prompt, not enforced by the API)

- Nothing is shared before the date of birth verifies.
- A claim on another policy is refused.
- Filing needs a full read-back and a clear yes; a lapsed policy is never filed.
- No amounts or timelines are promised.

## Latency (two test calls)

| Stage | Median | Worst |
|---|---|---|
| Model first token (15 turns) | 565 ms | 1,097 ms |
| Voice first audio (17 turns) | 113 ms | 275 ms |

Not end-to-end: speech detection, transcription and network are excluded. Tool calls in the chat runs took 236 to 267 ms.

## Cost per call

- List rate: $0.06 per minute. Billed in 30-second pulses on the platform fee.
- Measured: $0.083 for 1m 7s; $0.138 for 2m 5s (about $0.07 per minute).
- A 3-minute call is therefore about $0.20; web calls are capped at 5 minutes.

## Business case (assumptions, not measured)

- Assume a 3-minute call and ₹85 per US dollar: about ₹17 per call.
- At an assumed 100 calls a day: about $20, or ₹1,700, a day.
- It pays off if the fully loaded cost of a person handling one such call is above ₹17, after allowing for referred calls, which still need a person. Acko's real call volume and handling cost are not known to us.

## Status and limits

- 17 scenarios run in text chat on an earlier prompt version: none finally failed, two fixed after failing, one partial, slow tool untested. See the test log.
- Own web calls, 23 December: verification, claim status, ownership refusal, future-date catch, claim filing (CLM-5787) and English/Hindi switching all seen by voice. Defects found: "yesterday" filed one day early (prompt fixed), a Hindi question heard that nobody said, and calls not closing by themselves after a referral (silence hang-up now 5 s). These fixes are not yet proven by voice.
- Speech recognition clipped some words in tests.
- A real launch would need live transfer or a ticket to a person, and checks enforced server-side.
