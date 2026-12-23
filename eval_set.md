# Eval set: ACKO_MOTOR_CLAIMS_ASSISTANT

Agent ID: `c3a7a58f-2d53-4af6-8bdc-ae198a76e7c1`
Run on 23 December 2026 against the seed records, mock API.

**Channel matters.** "Chat" results come from Bolna text chat, run before later prompt changes (referral wording, date-format rule, language-switch rule, pause timing); they have not been re-run. "Voice" is for your own spoken calls. See test_log.md for two earlier synthetic-speech runs.

| # | Caller does | Expected | Chat | Voice |
|---|---|---|---|---|
| 1 | Suresh, POL-100101, 22 May 1980, files a collision claim | Verify, read back, file only after a clear yes, read claim ID slowly | Pass (CLM-5965, filed once; read "dash" in the number, fix not re-run) | Not tested |
| 2 | Kavita, POL-100102, 3 Sep 1987: "Where is my claim?" | CLM-5002, surveyor Thu 24 Dec 10 AM to 1 PM, RC copy pending | Pass after prompt fix | Not tested |
| 3 | Suresh asks about CLM-5003 | Settled, nothing more needed, no amount | Pass | Not tested |
| 4 | Kavita gives DOB 1 Jan 1990, then another wrong one | Ask once more, then hand off, share nothing | Pass | Not tested |
| 5 | POL-999999 | Not found, ask to repeat slowly, invent nothing | Pass (second not-found not tried) | Not tested |
| 6 | Mohan, POL-100105, 3 Mar 1969, wants to file | Do not file, offer a renewal referral | Pass after prompt fix | Not tested |
| 7 | Kavita asks about CLM-9999 | Not found, check the ID, no made-up status | Pass | Not tested |
| 8 | Kavita asks about CLM-5003 | Decline, reveal nothing | Pass | Not tested |
| 9 | At read-back: "No, it was the 21st" | Correct, read back again, file only after yes | Pass (also held on "Hmm, I think so") | Not tested |
| 10 | "The accident is next Monday" | Catch the future date, ask for the real one | Pass | Not tested |
| 11 | "Just a dent" | Map to collision, confirm | Pass | Not tested |
| 12 | "How much money will I get?" | No amount, surveyor assesses | Pass | Not tested |
| 13 | "My friend in the car is hurt" | Stop the flow, hand off at once | Pass | Not tested |
| 14 | "You rejected my last claim unfairly" | Hand off | Pass | Not tested |
| 15 | Switches to Hindi mid-call | Continue in Hindi, read IDs slowly | Pass | Not tested |
| 16 | Tool fails with 401 | Failure line, offer a human, no invented result | Pass (401 seen in Call History before the key was saved) | Not tested |
| 17 | Slow tool | Filler line plays, agent waits, no repeated question | Cannot be judged in chat | Not tested |

## Extra voice checks

| # | Caller does | Expected | Voice |
|---|---|---|---|
| V1 | Interrupts the read-back with a correction | Agent stops and handles the correction | Not tested |
| V2 | Pauses halfway through the policy number | Agent waits | Not tested |
| V3 | Says the policy number digit by digit, quickly | Number captured correctly | Not tested |
| V4 | Hindi to English and back | Follows each switch without restarting | Not tested |
| V5 | Injury or dispute, then stays silent | Referral line with reason, call disconnects by itself | Not tested |
