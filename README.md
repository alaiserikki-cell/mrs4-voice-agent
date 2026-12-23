# Bajaj Finance EMI reminder voice agent (MRS #4)

Asha calls a borrower, verifies them, says what is due, and records a payment date or creates a payment link. A person takes over for disputes, hardship or on request.

Mesa School case study with a mock API and mock data. Not affiliated with Bajaj Finance.

**Call Asha:** https://alaiserikki-cell.github.io/mrs4-voice-agent/
**Agent ID:** `5a667e19-c2a1-4693-8bfd-12f16317a0c5` (Bolna)
**Results, 23 December 2026:** 24 of 25 cases pass in chat, 1 partial. 2 of 4 voice calls passed; the 2 failures are fixed and pass in chat
**Try it with:** loan ID LN-300301, date of birth 15 July 1990

## Files
| File | What it is |
|---|---|
| `prompt.md` | System prompt, in 12 sections |
| `welcome.txt` | First line the agent speaks |
| `tools/` | The three custom functions. The class key is replaced with `<CLASS_KEY>` |
| `hangup-prompt.txt` | Rule that ends the call after the L2 transfer line or the goodbye |
| `test-log.csv` | Eval set: 25 cases with chat and voice results kept apart |
| `Bajaj-EMI-Agent-Eval-Set.xlsx` | The same eval set as a spreadsheet |
| `one-page-note.md` | Latency, cost, business case and limits |

## Architecture
```mermaid
flowchart LR
  B[Borrower] --> S[STT: Bolna Syl] --> L[LLM: GPT-4.1 mini] --> T[TTS: ElevenLabs Turbo v2.5] --> B
  L -->|tool calls| A[Loan API]
  A --> V[verify_loan]
  A --> P[record_promise_to_pay]
  A --> K[send_payment_link]
  L -->|dispute, hardship, asks for a person| H[Says it is transferring to L2, then call ends]
```

## Setup
1. Create a Bolna agent. Paste `welcome.txt` and `prompt.md`.
2. Under Tools, add each file in `tools/` as a custom function and put your key in `api_token`.
3. On the Agent tab, turn on "Hangup using a prompt" and paste `hangup-prompt.txt`. It ends the call after the L2 transfer line or the goodbye. No live person is connected in this demo.
4. Save, then run the cases in `test-log.csv`.

## How AI was used
Claude drafted the prompt, tool JSON, test cases and deck from the brief and from a prompt structure supplied by the student.
