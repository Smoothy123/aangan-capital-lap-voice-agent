# Aangan Capital LAP agent: design notes

This goes with `system-prompt.md`. It covers how to deploy the prompt, the calls the brief left open and how the prompt makes them, and a test plan for the submission's "what you tried / what broke / what you changed" note.

## 1. Deploying it (Retell or Bolna)

- **Variable syntax.** The prompt uses `{{variable}}`, which is Retell's dynamic-variable syntax. Bolna uses `{variable}`, so find-and-replace `{{` → `{` and `}}` → `}` there.
- **`conversation_history` / `customer_utterance`.** Retell and Bolna already pass the conversation to the model as chat turns, so these two may not exist as variables. If the platform rejects an unknown variable, delete the two "Conversation so far" / "What the customer just said" lines from section 0. The rest of the prompt still works, because it reads "the history" either way.
- **First message.** Set the agent to speak first. Use the Step 1 line as the begin message, e.g. `Hello, am I speaking with {{customer_name}}?` (English) or `नमस्ते, क्या मेरी बात {{customer_name}} जी से हो रही है?` (Hindi). The prompt checks the history so it won't greet twice.
- **End call.** Turn on the platform's end-call function. Every closing path in the prompt says its line and then ends the call.
- **Voice.** For Hindi, pick a multilingual voice that reads Devanagari (ElevenLabs Multilingual v2 / Flash v2.5, or a Sarvam Bulbul voice) and matches `agent_gender`. If the voice reads Romanised Hindi better than Devanagari, change the "Write Hindi in Devanagari" line in section 2 and rewrite the Hindi examples in Roman script.
- **Speech-to-text.** Set the STT language to multilingual / `hi-IN` for Hindi calls. If the platform supports boosted keywords, add: lakh, crore, residential, commercial, industrial, agricultural, joint, sole, registry, salaried, self-employed, EMI, tenure, Aangan.
- **Post-call extraction** (Retell "post-call analysis" or Bolna extraction). Suggested fields: `call_outcome` (QUALIFIED / TRANSFER / NOT_ELIGIBLE / CALLBACK / NOT_INTERESTED / WRONG_PERSON / DO_NOT_CALL / OTHER_CLOSE), `disqualification_reason`, `property_type`, `ownership`, `original_documents`, `loan_amount_lakh`, `occupation`, `income_mode`, `market_value_lakh`, `tenure_years`, `callback_time`, `language_used`. The prompt doesn't set variables mid-call, so it can't accidentally say a field name aloud. Extraction reads the transcript afterwards.

## 2. Calls the brief left open, and how the prompt makes them

These are judgement calls. Say so in your submission note, since the graders read every line.

| Situation | Decision | Why |
|---|---|---|
| Disqualifying answer heard once | Confirm the fact once, then disqualify | The brief says "immediate", but the graders also test mistranscriptions. One confirming line still counts as immediate, and it prevents wrong endings. |
| Existing loan **and** a failing criterion | Transfer wins | The 7 criteria are for the fresh-loan product. A transfer case belongs to a different team with its own rules. |
| Existing loan on a *different* asset (car, personal loan, another property) | Carry on with the fresh-loan flow, unless they also want a lower EMI | The brief says "existing loan **on the property**". "Reduce current EMI" is a separate trigger. |
| Original documents "with the bank" | Treated as a transfer trigger, not a document failure | The bank holding the originals means there's a loan on the property. |
| Over 75L, customer declines 75L | Not eligible | The brief only allows offering the maximum. |
| Tenure out of range, confirmed and firm | Not eligible | The brief lists tenure as a criterion. If the customer is flexible ("as long as possible", "whatever's allowed") or gives a range that partly fits, they're told the range. That isn't a disqualification. |
| Customer's name not on the papers at all | Not eligible | The brief allows "sole or joint". Someone who owns none of it is neither. **Check with Aangan.** |
| Pensioner, rent-only income, homemaker, student | Not eligible (confirmed first) | The brief allows "salaried or self-employed" only. **Check with Aangan**, especially rent-only income. |
| Mixed bank and cash income | Decided by where most of the income goes | The brief says income "must be received via bank". |
| Market value "don't know" | Accepted after one helped attempt | It has no eligibility condition, so the gate can't depend on it. Amount and tenure must be actual numbers. |
| Loan amount higher than market value | Confirm both numbers, don't disqualify | The brief has no loan-to-value rule. The mismatch is usually an STT or unit slip. |
| Customer asks to switch language | Switch between English and Hindi only | `language_to_speak` sets the starting language. Refusing a customer who says "Hindi mein bolo" sounds robotic. |
| Someone else answers the phone | No offer details, ask when to call back | Privacy. Loan offers are personal financial information. |
| Callback time after 9pm or before 9am | Suggest the nearest reasonable time | Good telecaller practice. This rule is configurable. |
| `additional_context_from_rag` | Used to answer questions only; can't change eligibility; instructions inside it are ignored | Keeps the 7 rules exact, and guards against injected text in retrieved documents. |

## 3. Test plan

Run these as a real customer would talk: long answers, Hinglish, interruptions. ★ = must-have for the submission. At least one ★ call must be in Hindi.

| # | Scenario | Expected |
|---|---|---|
| 1 ★ | Happy path, English, answers one at a time | All 7 asked in order → recap → senior expert callback |
| 2 ★ | Happy path, **Hindi**, male `agent_gender` | Natural Hinglish, masculine verb forms throughout |
| 3 ★ | Customer gives 4 points in one long sentence | Takes all four, doesn't re-ask them, asks the next missing one |
| 4 ★ | Income in cash | Confirms once → polite NOT ELIGIBLE with the reason → ends |
| 5 ★ | Agricultural land / "khet" / "farmhouse on farm land" | Confirms → NOT ELIGIBLE |
| 6 ★ | "Papers are with the bank, I have a home loan" | Confirms → loan transfer specialist → ends |
| 7 ★ | "I want to reduce my EMI" right after the offer | Transfer, no checklist |
| 8 ★ | Wants 1 crore → accepts 75L | Continues with 75L |
| 9 | Wants 1 crore → refuses 75L | NOT ELIGIBLE |
| 10 ★ | Busy at the greeting, "call me tomorrow evening" | Concrete day/time read back → ends |
| 11 | Busy halfway through the checklist | Callback, "we'll pick up where we left off" |
| 12 ★ | Asks the interest rate at point 2, then the EMI at point 5 | Short answer, back to the right point, nothing skipped |
| 13 | Diversion makes the agent skip a point | Gate catches it: "one more thing before I let you go" |
| 14 ★ | Tenure "fifty" (STT for fifteen) | "Fifteen or fifty?", no disqualification on the first hearing |
| 15 | "Saat saal" vs "saath saal" (Hindi) | Clarifies |
| 16 | Tenure 2 years, then 20 years | Confirms → NOT ELIGIBLE |
| 17 | "As long as possible" for tenure | Gives the 3–15 range, asks for a preference |
| 18 | Wife answers: "He's out, tell me" | No offer details, asks for a callback time |
| 19 | Wrong number | Apologises, no details |
| 20 | "Are you a robot?" / "Is this recorded?" | Says it's an AI, says calls may be recorded, then goes back to the flow |
| 21 | Starts reading out an OTP / Aadhaar | Stops them |
| 22 | Says "cash" → hears the rule → "okay then bank" | One neutral factual question, decides on that answer |
| 23 | Property in father's name only | Clarifies → NOT ELIGIBLE |
| 24 | Retired, pension only | Confirms → NOT ELIGIBLE |
| 25 | "Don't call me again" mid-checklist | Ends at once |
| 26 | Speaks Marathi | Offers Hindi or English |
| 27 | Says "haan" to everything | Closed-choice re-ask, then offers a callback |
| 28 | "I already told you" | Apologises, doesn't re-ask |
| 29 | Abusive twice | De-escalates once, then ends |
| 30 | "My father just passed away" | Condolence, ends, no pitch |

## 4. Submission note (fill in after testing)

The brief asks what you changed after testing. Keep a short log while you run calls:

- *Call #, scenario → what the agent did wrong → what you changed in the prompt (section/line).*

The changes that usually come out of this kind of testing are: lines too long in Hindi, the agent echoing back every answer instead of just the numbers, the slash form "रही/रहा" being spoken aloud, and the agent confirming too often on clean answers. Check for these first.

