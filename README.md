# Aangan Capital LAP Voice Agent

A system prompt for an AI voice agent that qualifies leads for Aangan Capital's Loan Against Property (LAP) offer. It was built and tested on [Bolna](https://www.bolna.ai).

The agent calls existing customers and verifies who it is speaking to. It presents a pre-approved LAP offer of up to 75 lakh and collects 7 eligibility points. Each call then ends in one of three ways: the customer doesn't qualify, the call is routed to a loan-transfer specialist, or a senior loan expert will call back.

## Repository layout

```
.
├── README.md
├── prompts/
│   ├── system-prompt.md         # the system prompt (platform-neutral)
│   ├── system-prompt-bolna.md   # the same prompt as deployed on Bolna
│   └── hangup-prompt.md         # Bolna's "Hangup using a prompt" rule
└── docs/
    └── design-notes.md          # judgement calls, Bolna settings, test plan, testing log
```

`system-prompt-bolna.md` is the same prompt with four Bolna-specific additions:
- it says what to do when `conversation_history` or `customer_utterance` is blank, because Bolna passes the conversation as chat turns;
- it never reads out a blank variable;
- when `language_to_speak` is blank, it uses the language of the welcome message.
- it adds `{{agent_language}}` (`en`/`hi`), the key Bolna reads to pick the language a call opens in. Send it with the same value as `language_to_speak`.

## What the agent does

1. **Greeting:** verifies the customer. Handles busy customers (books a concrete callback time), wrong numbers, and someone else answering (shares no details).
2. **Offer:** presents the pre-approved offer of up to 75 lakh, honestly and without pressure.
3. **Checklist:** collects 7 points in order, one question at a time. If the customer gives a point early or out of order, the agent never asks for it again:
   - property type
   - ownership
   - original documents
   - loan amount
   - occupation and income mode
   - market value
   - tenure
4. **Rules from the brief, applied exactly:**
   - **Not eligible:** agricultural land, no property, no original documents, income in cash, or a tenure outside 3 to 15 years. The agent ends the call at once when the answer was clear. It confirms first when the answer may have been misheard.
   - **Above 75 lakh:** the agent explains the limit and offers 75 lakh.
   - **Existing loan on the property, or wants to reduce a current EMI:** a loan-transfer specialist will call, and the call ends.
   - **All 7 answered and eligible:** a short recap, then a senior loan expert will call back with exact rates. The agent first goes back for any point it skipped.
5. **Imperfect transcripts:** the agent handles common speech-to-text errors:
   - English sound-alikes: lakh/lack, crore/core, cash/catch
   - Hindi number pairs: सात/साठ, पंद्रह/पचास
   - Hindi fractions: सवा, डेढ़, ढाई, साढ़े, पौने
   - Hindi written in Roman letters
   - background speech
6. **Sounds like a person:** short turns and natural Hinglish banking vocabulary. Its Hindi verb forms always match `agent_gender`, and it never addresses the customer as sir or ma'am.

## Variables

All variables from the brief are used:

| Variable | Used for |
|---|---|
| `company_name`, `agent_name`, `agent_gender` | Who the agent is; gender sets every Hindi verb form about itself |
| `customer_name` | Identity check, greeting and close |
| `current_date`, `current_day`, `current_time` | Greeting by time of day; turning "tomorrow evening" into a callback time |
| `additional_context_from_rag` | Answers product questions; can never change an eligibility rule |
| `language_to_speak` | The language to use (English or Hindi) |
| `conversation_history`, `customer_utterance` | Memory of the call and the latest (possibly mis-transcribed) customer turn |

## Deploying on Bolna

Paste `prompts/system-prompt-bolna.md` into the agent's Canvas. Bolna turns each `{{variable}}` into a variable chip. The voice, transcriber, call settings and extraction fields used for testing are listed in `docs/design-notes.md`, section 5.

## Testing

`docs/design-notes.md` section 3 lists the 42 test scenarios. Section 4 logs what broke in testing and what changed in the prompt because of it.
