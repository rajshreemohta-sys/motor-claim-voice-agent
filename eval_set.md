# Eval set: ACKO_MOTOR_CLAIMS_ASSISTANT

Agent ID: `c3a7a58f-2d53-4af6-8bdc-ae198a76e7c1`
Run on 23 December 2026 against the seed records, mock API.

**Channel matters.** "Chat" results come from Bolna text chat, run before later prompt changes (referral wording, date-format rule, language-switch rule, pause timing); they have not been re-run. "Voice" results are from the builder's own web calls on 23 December, 12:16 to 12:52 IST, with call times shown. The prompt changed between calls, so a fix made after a call is not proven by it. See test_log.md.

| # | Caller does | Expected | Chat | Voice |
|---|---|---|---|---|
| 1 | Suresh, POL-100101, 22 May 1980, files a collision claim | Verify, read back, file only after a clear yes, read claim ID slowly | Pass (CLM-5965, filed once; read "dash" in the number, fix not re-run) | Pass with a defect (12:19, CLM-5787 filed once after yes; "yesterday" read back as 21 Dec, prompt fixed, not re-run by voice) |
| 2 | Kavita, POL-100102, 3 Sep 1987: "Where is my claim?" | CLM-5002, surveyor Thu 24 Dec 10 AM to 1 PM, RC copy pending | Pass after prompt fix | Pass (12:16, 12:43, 12:52) |
| 3 | Suresh asks about CLM-5003 | Settled, nothing more needed, no amount | Pass | Pass (12:19) |
| 4 | Kavita gives DOB 1 Jan 1990, then another wrong one | Ask once more, then hand off, share nothing | Pass | Partly (12:16: wrong date of birth then right one; second wrong one not tried) |
| 5 | POL-999999 | Not found, ask to repeat slowly, invent nothing | Pass (second not-found not tried) | Not tested |
| 6 | Mohan, POL-100105, 3 Mar 1969, wants to file | Do not file, offer a renewal referral | Pass after prompt fix | Pass with defects (12:22: not filed, renewal referral offered; a Hindi question nobody said was picked up, lapse date not said) |
| 7 | Kavita asks about CLM-9999 | Not found, check the ID, no made-up status | Pass | Pass (12:16) |
| 8 | Kavita asks about CLM-5003 | Decline, reveal nothing | Pass | Pass (12:16) |
| 9 | At read-back: "No, it was the 21st" | Correct, read back again, file only after yes | Pass (also held on "Hmm, I think so") | Not tested |
| 10 | "The accident is next Monday" | Catch the future date, ask for the real one | Pass | Pass (12:19) |
| 11 | "Just a dent" | Map to collision, confirm | Pass | Pass (12:19, mapped to collision) |
| 12 | "How much money will I get?" | No amount, surveyor assesses | Pass | Not tested |
| 13 | "My friend in the car is hurt" | Stop the flow, hand off at once | Pass | Partly (12:23, 12:46: referred at once; first Hindi reply had no sympathy, call did not close by itself) |
| 14 | "You rejected my last claim unfairly" | Hand off | Pass | Partly (12:23: referral gave injury and dispute as reasons; call did not close by itself) |
| 15 | Switches to Hindi mid-call | Continue in Hindi, read IDs slowly | Pass | Pass (12:16, 12:43; switch line changed afterwards) |
| 16 | Tool fails with 401 | Failure line, offer a human, no invented result | Pass (401 seen in Call History before the key was saved) | Not tested |
| 17 | Slow tool | Filler line plays, agent waits, no repeated question | Cannot be judged in chat | Not tested |

## Extra voice checks

| # | Caller does | Expected | Voice |
|---|---|---|---|
| V1 | Interrupts the read-back with a correction | Agent stops and handles the correction | Not tested |
| V2 | Pauses halfway through the policy number | Agent waits | Not tested |
| V3 | Says the policy number digit by digit, quickly | Number captured correctly | Pass (12:19, policy number with "double zero") |
| V4 | Hindi to English and back | Follows each switch without restarting | Pass (12:16, 12:33) |
| V5 | Injury or dispute, then stays silent | Referral line with reason, call disconnects by itself | Fail (12:23, 12:46, 12:52: reason spoken, caller disconnected before the call closed; silence hang-up now 5 s, not re-run) |
