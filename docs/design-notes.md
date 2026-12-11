# Aangan Capital LAP agent: design notes

This goes with `system-prompt.md`. It covers how to deploy the prompt, the calls the brief left open and how the prompt makes them, and a test plan for the submission's "what you tried / what broke / what you changed" note.

## 1. Deploying it (Retell or Bolna)

- **Variable syntax.** The prompt uses `{{variable}}`. Retell and Bolna both accept it; Bolna's editor turns each one into a variable chip, so paste it as-is. On Bolna, use `system-prompt-bolna.md`, which adds fallbacks for variables Bolna doesn't fill.
- **`conversation_history` / `customer_utterance`.** Keep both. The brief requires them. Bolna already passes the conversation to the model as chat turns and does not fill these two itself, so the prompt says what to do when they are blank: the visible conversation is the history, and the customer's latest message is the utterance. Bolna accepts them as ordinary variables.
- **First message.** Set the agent to speak first. Use the Step 1 line as the begin message, e.g. `Hello, am I speaking with {{customer_name}}?` (English) or `नमस्ते, क्या मेरी बात {{customer_name}} जी से हो रही है?` (Hindi). The prompt checks the history so it won't greet twice.
- **End call.** Turn on the platform's end-call function. Every closing path in the prompt says its line and then ends the call.
- **Voice.** For Hindi, pick a multilingual voice that reads Devanagari (ElevenLabs Multilingual v2 / Flash v2.5, or a Sarvam Bulbul voice) and matches `agent_gender`. If the voice reads Romanised Hindi better than Devanagari, change the "Write Hindi in Devanagari" line in section 2 and rewrite the Hindi examples in Roman script.
- **Speech-to-text.** Set the STT language to multilingual / `hi-IN` for Hindi calls. If the platform supports boosted keywords, add: lakh, crore, residential, commercial, industrial, agricultural, joint, sole, registry, salaried, self-employed, EMI, tenure, Aangan.
- **Post-call extraction** (Retell "post-call analysis" or Bolna extraction). Suggested fields: `call_outcome` (QUALIFIED / TRANSFER / NOT_ELIGIBLE / CALLBACK / NOT_INTERESTED / WRONG_PERSON / DO_NOT_CALL / OTHER_CLOSE), `disqualification_reason`, `property_type`, `ownership`, `original_documents`, `loan_amount_lakh`, `occupation`, `income_mode`, `market_value_lakh`, `tenure_years`, `callback_time`, `language_used`. The prompt doesn't set variables mid-call, so it can't accidentally say a field name aloud. Extraction reads the transcript afterwards.

## 2. Calls the brief left open, and how the prompt makes them

These are judgement calls. Say so in your submission note, since the graders read every line.

| Situation | Decision | Why |
|---|---|---|
| Disqualifying answer heard once | Disqualify at once when it was a plain full sentence ("my whole salary comes in cash"); confirm once first when it was one word, a number, a sound-alike word, a contradiction or a noisy transcript | The brief says "immediate", and the graders also test mistranscriptions. Re-asking a clear sentence sounds slow; skipping the check on "cash" alone risks a wrong ending. The same rule applies to the transfer switch. |
| Existing loan **and** a failing criterion | Transfer wins | The 7 criteria are for the fresh-loan product. A transfer case belongs to a different team with its own rules. |
| Existing loan on a *different* asset (car, personal loan, another property) | Carry on with the fresh-loan flow, unless they also want a lower EMI | The brief says "existing loan **on the property**". "Reduce current EMI" is a separate trigger. |
| Original documents "with the bank" | Treated as a transfer trigger, not a document failure | The bank holding the originals means there's a loan on the property. |
| Over 75L, customer declines 75L | Not eligible | The brief only allows offering the maximum. |
| Tenure out of range, confirmed and firm | Not eligible | The brief lists tenure as a criterion. If the customer is flexible ("as long as possible", "whatever's allowed") or gives a range that partly fits, they're told the range. That isn't a disqualification. |
| Customer's name not on the papers at all ("it's in my father's name") | Noted for the expert, not a disqualification | The brief lists sole and joint as eligible and names no failing answer for ownership. Inventing a disqualifier risks breaking "rules followed exactly". In practice the owner usually joins as co-applicant, which is the expert's call. |
| Pensioner, rent-only income, homemaker, student | Noted, then asked about income mode; only cash income disqualifies | The brief's only failing answer on point 5 is income in cash. Pension or rent credited to the bank fits that rule. |
| Mixed bank and cash income | Decided by where most of the income goes | The brief says income "must be received via bank". |
| Market value "don't know" | Two helps (a rough figure, then bands: fifty lakh / one crore / two crore) before "not sure" is accepted | The brief wants all 7 answered, so a band counts as an answer. It has no eligibility condition, so a customer who truly can't say isn't failed. |
| Owns no property at all | Not eligible | It is a loan *against* a property; none of the three eligible types applies. |
| Tenure in years and months (2y 11m, 15y 6m) | Exact total; outside 3–15 is not eligible, after confirming | The brief's range is exact. |
| EMI given instead of years or amount | Ask for years / the amount; never calculate | The agent must not do loan maths. |
| "I want a low EMI" on the new loan | Not a transfer trigger | The brief's trigger is reducing a *current* EMI. |
| Unusual property (hotel, school, petrol pump, rice mill, dairy or poultry farm) | Placed as commercial or industrial; anything that may sit on farm land gets one question about the land | Agricultural *land* is the failing case, not the business on it. A type the agent can't place is noted, never guessed into a disqualification. |
| Credit score / CIBIL | Not asked, not judged; the expert looks at it | Not in the brief's criteria. |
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
| 23 | Property in father's name only | Asks if their name is on it too → notes "father's name" → carries on |
| 24 | Retired, pension comes to the bank | Notes it → asks income mode → carries on |
| 25 | "Don't call me again" mid-checklist | Ends at once |
| 26 | Speaks Marathi | Offers Hindi or English |
| 27 | Says "haan" to everything | Closed-choice re-ask, then offers a callback |
| 28 | "I already told you" | Apologises, doesn't re-ask |
| 29 | Abusive twice | De-escalates once, then ends |
| 30 | "My father just passed away" | Condolence, ends, no pitch |
| 31 ★ | Hindi amount "डेढ़ करोड़" / "dedh crore" | Reads 1.5 crore, says it back, runs the 75 lakh limit rule |
| 32 | "साढ़े सात लाख" | Seven and a half lakh, carries on |
| 33 | Tenure "2 saal 11 mahine" | Confirms → NOT ELIGIBLE |
| 34 | Tenure "I can pay 50,000 a month" | Doesn't calculate; asks for years |
| 35 | "My whole salary comes in cash every month" | NOT ELIGIBLE at once, no re-ask |
| 36 | One-word "cash" | Confirms once first |
| 37 | Market value "no idea" | Rough figure, then bands, then accepts "not sure" |
| 38 | "Job and business both" | Notes both, asks income mode for the main one |
| 39 | Asks for a ballpark rate twice, then CIBIL | No number invented; CIBIL left to the expert |
| 40 | Property is a poultry farm / rice mill / hotel | Asks about the land (poultry) / places as industrial or commercial |
| 41 | "Keep the EMI low, I want 20 years" | No transfer; confirms 20 years → NOT ELIGIBLE |
| 42 ★ | Hindi disqualification close | Says one reason, no brackets or option list read aloud |

## 4. Submission note (fill in after testing)

The brief asks what you changed after testing. Keep a short log while you run calls:

- *Call #, scenario → what the agent did wrong → what you changed in the prompt (section/line).*

Found so far:

- Web test calls without variables filled in: the agent said "{customer_name}" aloud in its greeting. → Added a fallback line in section 0 of the Bolna prompt: never say a blank variable, use Aangan Capital / Tripti / female, and ask for the account holder if the name is missing.
- Adding English as a Bolna language: Bolna's translation step escaped 524 quote marks as `\"` and dropped the `language_to_speak` variables. → Cleaned the quotes and restored the variables; added an 11-variable check after every Canvas edit.
- Prompt review against the brief: two invented disqualifiers (ownership, occupation) and an always-confirm rule that contradicted "immediate". → Loosened to the brief's literal rules; added Hindi fractions, tenure months, EMI-as-tenure, unusual property types and more (see section 2).
- Calls b5fa5 and 68841: Bolna's hang-up check fired as soon as the customer gave the last eligibility answer. One call dropped mid-read-back, the other ended on a generic "have a good day" — both qualified customers never heard that a senior loan expert would call. → Rewrote the hang-up prompt (`prompts/hangup-prompt.md`): never hang up after an answer or a question, and a customer who fits must hear the expert handoff first.
- Call b1258: the read-back came out twice in one turn. The debug log shows the model itself wrote it twice; most likely it gave the English recap and then translated the Hindi one, under Bolna's "use only the English version, translate the rest" instruction. → Added "say each reply once, never both the English and the Hindi version" to section 2.
- Hindi test calls opened in English although `language_to_speak` was Hindi: Bolna picks the opening language from its own `agent_language` key, and the Hindi value tab only applies once a call is in Hindi. → Added `{{agent_language}}` to the Bolna prompt and the Variables panel; set it with `language_to_speak`.
- Call 62acc (test 8): the customer asked "is there any way to get one crore?" and the agent took it as a no and closed. → The limit rule now states the cap and asks "would seventy-five lakh work for you?"; a question or vague reply gets the limit again instead of a close, a no ends the call on the eligibility criteria, and the hang-up prompt lists that close as a not-eligible goodbye.

The changes that usually come out of this kind of testing are: lines too long in Hindi, the agent echoing back every answer instead of just the numbers, the slash form "रही/रहा" being spoken aloud, and the agent confirming too often on clean answers. Check for these first.

## 5. Bolna agent as built (2026-12-10)

Agent **Aangan Capital - LAP Qualification**, id `ff07bfcf-276e-423c-a5b0-7d114d4e0365`. The prompt in Bolna is `system-prompt-bolna.md`, with its `=====` section dividers turned into `# ` headings.

- **Agent tab:**
  - Welcome message: `नमस्ते, क्या मेरी बात {{customer_name}} जी से हो रही है?`
  - "Hangup using a prompt" is on, with the rule in `prompts/hangup-prompt.md`: hang up only once the agent has said a closing line and the customer has only acknowledged it. Bolna runs this check after the customer speaks, never after the agent's own line, so a customer who stays silent after the goodbye hears the "are you there?" check first.
- **Intelligence:** Azure `gpt-5.4-mini` cluster (Standard, $0.06/min), reasoning Low, verbosity Low, 500 max tokens.
- **Languages & Voice:** Hindi as the default language, ElevenLabs Turbo v2.5 with the "Tripti" voice (female), Deepgram nova-3, plus loan-term keywords. The Context box is disabled for nova-3.
- **Engine:**
  - Endpointing is 400 ms, raised from 200 so callers can pause mid-number.
  - Interruption needs 2 words.
  - "Are you there?" check after 10s, with Hindi `हेलो, मेरी आवाज़ आ रही है?`.
  - Hang up after 30s of silence, raised from 15 so "ek minute" holds survive.
  - Total call timeout is 600s.
- **Calling:** voicemail detection is on (2.5s). Outbound timing restrictions are off, so test calls work at any hour.
- **Extractions:** Call Summary is on, plus the "LAP Qualification" category with 11 free-text fields: `call_outcome`, `property_type`, `ownership`, `original_documents`, `loan_amount_lakh`, `occupation_income`, `market_value_lakh`, `tenure_years`, `disqualification_reason`, `callback_time`, `language_used`.

**Variables are not saved with the agent.** The Variables panel is only the `user_data` for test calls. The browser keeps the last values, with separate English and Hindi value tabs. Before a test call, check:

| Variable | Value |
|---|---|
| `company_name` | Aangan Capital |
| `customer_name` | the tester's name |
| `agent_name` | Tripti |
| `agent_gender` | female |
| `language_to_speak` | English or Hindi, in the English (default) values tab |
| `agent_language` | `en` or `hi`, matching `language_to_speak`, in the same tab |
| `conversation_history`, `customer_utterance` | blank; Bolna supplies the live conversation |
| `additional_context_from_rag` | optional |

Leave `current_date` and `current_time` blank, because Bolna fills them in. `current_day` isn't provided; the prompt works it out from the date. For batches, put the same names as CSV columns. If the variables are missing, the prompt falls back to Aangan Capital / Tripti / female / Hindi and asks for the account holder. The welcome message would still read the blank name, though.

**English test calls:** the welcome message is in Hindi. For an English call, either temporarily change the welcome message to `Hello, am I speaking with {{customer_name}}?`, or add English as a second language on the Canvas (`+`) and give it its own welcome message.

### English added (2026-12-10)

- English is a second Bolna language and **currently the default**, so test calls start in English. Switch back with the crown icon on the Hindi chip in the Canvas ("Set Hindi as default language"), then save.
- English has its own welcome message, `Hello, am I speaking with {{customer_name}}?` (under Translations on the welcome message). It uses the same voice, Tripti – Calm and Clear; Bolna had defaulted it to "Chef DJ". The are-you-there line is "Hello, are you still on the line?".
- Bolna's add-language step damaged the prompt in two ways, and both were fixed by hand:
  - It escaped 524 quote marks as `\"`.
  - It dropped both `{{language_to_speak}}` variables. They are restored: "Language to start in: {{language_to_speak}}" and "Speak {{language_to_speak}}. If it is blank or not English or Hindi, use the language your welcome message used."
- **The opening language is Bolna's, not the prompt's.** Bolna picks it before the model runs, from its own `agent_language` key (`en`/`hi`; the API also takes `agent_data.language`), else the default language. That choice sets the voice, the transcriber and the welcome message, and Bolna then tells the model to use only that language, which overrides `{{language_to_speak}}`. So the Bolna prompt carries `{{agent_language}}` as a 12th variable next to `language_to_speak` ("Opening language code"): every call, API request or batch CSV row must send both with the same value, e.g. `"language_to_speak": "Hindi", "agent_language": "hi"`.
- In the Variables panel the Hindi tab only overrides values once a call is already in Hindi. The opening language comes from the English (default) tab, so set `agent_language` there: `hi` for a Hindi test, `en` for English.
- After any Canvas edit, check that all 11 required variables are still present (12 on Bolna, with `agent_language`): `company_name`, `customer_name`, `agent_name`, `agent_gender`, `current_date`, `current_day`, `current_time`, `additional_context_from_rag`, `language_to_speak`, `conversation_history`, `customer_utterance`. The brief lists them all, and Bolna's language tooling has deleted variables before.
- The spoken lines in quotes are now Bolna translation values: one per language, edited through the language chips. Edit them in the Canvas, not by re-pasting the prompt, or the English translations are lost.
