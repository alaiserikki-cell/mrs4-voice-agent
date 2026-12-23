# Bajaj Finance EMI reminder agent: latency, cost and business case
Ritika Kumari, MS16686, Section B. MRS #4, 23 December 2026. Mock data, not affiliated with Bajaj Finance.

**Result:** 18 of 19 test cases pass in chat on the live class loan API and 1 is partial (a slow API was not simulated). The agent costs an estimated ₹16.74 for a 3-minute call, against ₹45 for a person.

## Latency
**Backend, from Bolna's logs of chat tests:** verify_loan, record_promise_to_pay and send_payment_link all returned 200. In one run (10:41), verify_loan and record_promise_to_pay took about 0.5 seconds each, and the model took 382 to 680 ms per reply.

**Full voice turn:** not measured yet. [Add from Bolna call history after the voice calls.]

| | Median | Worst | Why the worst happened |
|---|---|---|---|
| Normal turn | [ ] | [ ] | [ ] |
| Turn with a tool call | [ ] | [ ] | [ ] |

Settings that affect speed: GPT-4.1 mini, replies capped at 250 tokens, 300 ms delay before speaking, two words needed to interrupt.

## Cost
Bolna shows $0.06 a minute. A 3-minute call is $0.18, or ₹16.74 at an assumed ₹93 to the dollar. If 30% of calls also need a person at ₹45, the average call costs ₹30.24.

## Business case (estimates, not client data)
10 lakh calls a month × (₹45.00 − ₹30.24) = about ₹1.48 crore saved a month. The buyer is the Head of Customer Support. The number to watch is the share of calls that finish without a person: below about 37%, the agent costs more than it saves.

The ₹45 assumes ₹15 a minute, inside the ₹12–17 metro range quoted by VoxTurn in The Tribune, a vendor source.

## Limits
1. **No person is connected yet.** For job loss, a dispute or a request for a person, the agent says it is transferring the call to an L2 specialist, then the call ends. The pilot adds the live connection before any real borrower is called.
2. **Voice conditions are untested.** Noise, accents and interruptions need real calls. The pilot's first week has a person listening to every call.
3. **The model has an end date.** Bolna retires GPT-4.1 mini on 31 December 2026. Any replacement needs the full 19 cases run again.
