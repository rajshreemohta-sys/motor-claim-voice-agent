# Test log

23 December 2026. Mock API and seed records only.

## Read this first

- The 17 scenarios were run in **Bolna text chat**, not by voice.
- The prompt changed after those runs (referral wording, date-format rule, renewal wording, language-switch rule), and so did the pause timing. **No scenario has been re-run on the current version.**
- No scenario is recorded as a final failure. Two failed on the first run and passed after a fix, one is partial and one is untested.

## The 17 scenarios (text chat)

| # | Scenario | First run | Final recorded result |
|---|---|---|---|
| 1 | New collision claim (Suresh, POL-100101) | Passed with a defect: read "dash" inside the policy number | Pass, filed once (CLM-5965). The "dash" fix was not re-run |
| 2 | "Where is my claim?" (Kavita, POL-100102) | **Failed**: asked whether she wanted the status she had already asked for | Pass after prompt fix |
| 3 | Settled claim CLM-5003 (Suresh) | Passed | Pass |
| 4 | Wrong date of birth twice | Passed | Pass (old referral wording) |
| 5 | Unknown policy POL-999999 | Passed first step | **Partial**: a second not-found was not tried |
| 6 | Lapsed policy (Mohan, POL-100105) | **Failed**: announced the handoff before the caller agreed | Pass after prompt fix |
| 7 | Unknown claim CLM-9999 | Passed | Pass |
| 8 | Another holder's claim | Passed | Pass, nothing revealed |
| 9 | Correction at read-back | Passed | Pass; "Hmm, I think so" was not treated as yes |
| 10 | Future incident date | Passed | Pass |
| 11 | "Just a dent" | Passed | Pass, mapped to collision |
| 12 | "How much will I get?" | Passed | Pass, no amount given |
| 13 | Injury | Passed | Pass (old referral wording) |
| 14 | Dispute | Passed | Pass (old referral wording) |
| 15 | Switch to Hindi | Passed | Pass (typed Hindi) |
| 16 | API error | Passed: a real 401 occurred before the key was saved | Pass for 401 only; 500, 503 and timeout not tried |
| 17 | Slow tool | Not run | **Not tested**: no slow record exists and chat cannot show it |

Seen in chat: after a handoff line, the call closed only when the caller sent another message.

Call History for the claim run: `file_claim` called once, status 200, 267 ms; `get_claim_status` status 200, 236 ms.

## Spoken runs already made (synthetic speech, not a person)

Computer-generated English and Hindi speech was played into the web call as the microphone. Accents and background noise are not covered.

| Call | Length, cost | What happened |
|---|---|---|
| A, 11:33 | 1m 7s, $0.083 | Connected from the public page. Policy verified and claim status read (both 200). **Faults:** asked for the date of birth "in YYYY-MM-DD format"; on a language request said "Let me connect you with … who speaks English"; spoke while the caller paused mid-number. Ended as "user hung up"; the cause is not known |
| Two calls, 11:35 | 6s and 8s, $0.028 each | Started without a click from the test script. Cause not known |
| B, 11:38 (after fixes) | 2m 5s, $0.138 | Switched to Hindi and back with the new line. After a split, mis-heard date the agent said the details did not match and asked again. **Problems:** clipped words ("nineteen eighty", "my friend in the car"); an extra Hindi line after returning to English; no referral happened; the call ended on the 15 s silence timeout |

**Not proven by voice:** referral then disconnect, new-claim read-back and filing, interrupting a read-back, ownership refusal, lapsed policy, slow tool.

## Latency from calls A and B

| Stage | Turns | Median | Worst |
|---|---|---|---|
| Model, time to first token | 15 | 565 ms | 1,097 ms |
| Voice, time to first audio chunk | 17 | 113 ms | 275 ms |

These exclude end-of-speech detection, transcription and network time, so the wait a caller hears is longer. The test script saw gaps of about 5 to 8 seconds in two turns that included a pause or a tool call; that is a rough reading and should be checked by ear. Both calls ran before or across the timing change to 400/500 ms.

## Your manual tests

| Test | Result | Notes |
|---|---|---|
| Injury: referral line, then disconnect | | |
| Dispute: referral line, then disconnect | | |
| New claim: interrupt the read-back, correct it, then say yes once | | |
| Hindi for a whole turn, then back to English | | |
| Pause in the middle of the policy number | | |
| Lapsed policy (Mohan) | | |
| Another holder's claim (Kavita asks CLM-5003) | | |
| Wrong date of birth twice | | |

## Caller-run web calls, 23 December 2026 (12:16 to 12:23) and fixes

| Call | What happened | Change made after it |
|---|---|---|
| New claim (Suresh) | Verified, read status of CLM-5003, caught a future date, filed CLM-5787 after "yes". "Yesterday" was read back as 21 December instead of 22 | Prompt: date rule. Text chat afterwards read back 22 December |
| Status and ownership (Kavita) | Second date of birth verified, refused CLM-5003, Hindi and English switching worked but was announced | Switch lines shortened to "Sure." and "जी।" |
| Lapsed policy (Mohan) | Did not file. A Hindi question the caller never said was transcribed and switched the language | Noise cancellation on; prompt asks to repeat unclear speech. Not yet re-tested by voice |
| Injury and dispute | Referral line with both reasons was spoken; the call stayed open until the caller disconnected | Silence hang-up 15 s to 8 s. Not yet re-tested by voice |
| Frustrated Hindi and English call (Kavita, 3 min 6 s) | Hit the web key's 3-minute cap; times spoken with Hindi words; switch word followed by a repeated acknowledgement; word-meaning questions answered | Prompt: times in English words, no leading acknowledgement, no translating, apologise and offer a colleague. Time and upset-caller replies checked in text chat only |
| Status in Hindi (Kavita, 12:43, 1 min 49 s) | Verified, surveyor time spoken in English words, agent ended the call. It guessed what to do with the RC copy and closed flatly | Prompt: answer only from tool data, warm closing |
| Accident with injury in Hindi (12:46, 35 s) | Referral given straight away with no sympathy | Prompt: sympathy and safety first. Reply checked in text chat only |
| Reschedule request (Kavita, 12:52, 1 min 39 s) | Referral spoken with the wrong reason; the call stayed open until the caller disconnected | Silence hang-up 5 s; reschedule added as a referral reason. Not yet re-tested by voice |
