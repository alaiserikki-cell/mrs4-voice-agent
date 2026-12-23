# Bajaj Finance EMI reminder agent: latency, cost and business case
Ritika Kumari, MS16686, Section B. MRS #4, 23 December 2026. Mock data, not affiliated with Bajaj Finance.

**Result:** 24 of 25 test cases pass in chat on the live class loan API and 1 is partial (a slow API was not simulated). By voice, 2 of 4 web calls passed. The other 2 failed on a misheard loan ID and on "twenty-seventh"; both are fixed and pass in chat. The agent costs an estimated ₹16.74 for a 3-minute call, against ₹45 for a person.

## Latency
**Backend, from Bolna's logs of chat tests:** verify_loan, record_promise_to_pay and send_payment_link all returned 200. In one run (10:41), verify_loan and record_promise_to_pay took about 0.5 seconds each, and the model took 382 to 680 ms per reply.

**Voice turns, from Bolna's logs of 4 web calls on 23 December:** measured from the finished transcript of what the caller said to the first audio of the reply. It leaves out the time taken to detect that the caller has stopped speaking.

| | Median | Worst | Why the worst happened |
|---|---|---|---|
| Normal turn (26 turns) | 398 ms | 870 ms | The model took longer on the turn that first states the EMI |
| Turn with a loan lookup, last 2 calls | 3.1 s | 3.1 s | Lookup plus a second model reply. "One moment, please" plays after about 0.3 s |

In the first two calls, turns with a tool took 4.4 to 4.8 s. A shorter filler line cut that to 3.1 s.

Settings that affect speed: GPT-4.1 mini, replies capped at 250 tokens, 600 ms delay before speaking (300 ms in the first two calls; raised so she stops cutting in while someone reads out an ID), two words needed to interrupt.

## Cost
Bolna shows $0.06 a minute. A 3-minute call is $0.18, or ₹16.74 at an assumed ₹93 to the dollar. If 30% of calls also need a person at ₹45, the average call costs ₹30.24.

## Business case (estimates, not client data)
10 lakh calls a month × (₹45.00 − ₹30.24) = about ₹1.48 crore saved a month. The buyer is the Head of Customer Support. The number to watch is the share of calls that finish without a person: below about 37%, the agent costs more than it saves.

The ₹45 assumes ₹15 a minute, inside the ₹12–17 metro range quoted by VoxTurn in The Tribune, a vendor source.

## Limits
1. **No person is connected yet.** For job loss, a dispute or a request for a person, the agent says it is transferring the call to an L2 specialist, then the call ends. The pilot adds the live connection before any real borrower is called.
2. **Voice is only lightly tested.** Four web calls. Noise, strong accents and interruptions need real calls. In one chat run the agent also said a name that was not in the loan record; the rule was tightened and the next runs were right. The pilot's first week has a person listening to every call.
3. **The model has an end date.** Bolna retires GPT-4.1 mini on 31 December 2026. Any replacement needs the full 25 cases run again.
