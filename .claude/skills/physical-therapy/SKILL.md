---
name: physical-therapy
description: Use when the user asks for physical therapy or physiotherapy work such as SOAP or evaluation notes, plans of care, rehab goals, home exercise programs, patient handouts, outcome measures, red-flag screening, or educational posts about injuries, pain, posture, mobility or rehabilitation.
---

# Physical Therapy

Drafts for a clinician to review. The treating clinician examines, decides and signs; the draft organizes what they found.

## Before drafting

1. **Identify the reader:** clinician (note, plan), patient (handout, program), or public (post, video).
2. **Check for identifiers.** Work with age range, sex if relevant, and condition. If the input has a name, date of birth, phone, address, record number or identifiable photo, leave it out of the draft and tell the user. Never save patient information in this repository.
3. **Screen for red flags** in what was supplied, using [references/red-flags.md](references/red-flags.md). If one is present, put it first in the response with the urgency of referral, and do not write an exercise program for that problem until the user says it has been medically cleared.
4. **Ask only for what changes the answer:** diagnosis or surgery and date, irritability, precautions or surgeon protocol, relevant conditions, goals, equipment. Ask in one message.

If the user describes their own symptoms instead of a patient's, give general education, state any red flags plainly, and direct them to an in-person assessment. Do not diagnose.

## Facts

- Record only findings the user supplied. Write `[not assessed]` or `[clinician to complete]` for the rest. Never fill in a normal finding, range, strength grade, test result or score.
- Separate reported (S), measured (O) and inferred (A).
- For treatment recommendations, look up a current clinical practice guideline or systematic review when search is available and link it. When not verified, label it `[verify]`. Never invent a citation.
- Post-operative timelines and load limits come from the surgeon's protocol. If it was not supplied, ask for it.

## Evaluation or SOAP note

```
S: Main complaint, onset/mechanism, behaviour (aggravating, easing, 24-hour), pain 0-10
   (now/best/worst), past history, medication, function, patient's goal, red-flag answers
O: Observation, ROM (active/passive, side, degrees), strength (0-5, side), neuro, palpation,
   special tests (name + result), functional tests, outcome measure (name + score), treatment given + response
A: Clinical impression, impairments -> activity limits, irritability, prognosis factors,
   progress against each goal, why skilled care is needed
P: Frequency, duration, interventions, home program, education, re-assessment date, referral
Missing: [list every item still needed]
```

**Goals:** who + activity + measurable criterion + condition + deadline, starting from a recorded baseline.
Example: "Patient will climb 12 stairs step-over-step without a rail, pain 2/10 or less, within 6 weeks (baseline: step-to with rail, 6/10)."

Common measures are in [references/outcome-measures.md](references/outcome-measures.md).

## Home exercise program

Give 3 to 5 exercises, each with every field:

| Field | Content |
|---|---|
| Name and purpose | Plain name, tied to a goal |
| Setup and movement | Numbered steps, one action each |
| Dose | Sets, reps or hold, rest, days per week, effort 0-10 |
| Should feel / should not feel | What is expected and what is not |
| Easier / harder | One change each way |
| Progress when | Observable criterion, not only a date |

End with:

- **Pain rule:** set by the clinician for this condition. If none was given, propose a threshold marked `[clinician to confirm]`.
- **Stop and call us if:** the warning signs that fit this condition.
- **Re-check date.**

## Patient handout

- Write in the patient's language, at about a 6th-grade reading level, with short sentences and medical terms explained.
- Order: what it is, what helps, what to do today, what to expect, when to get help.
- Use calm, accurate wording. Prefer "sensitive" and "gets stronger with gradual loading" to "damaged", "worn out" or "out of place".
- One page unless asked for more.

## Posts and videos for the public

- One idea per post, educational, with a source for each health claim.
- State who it does not suit and when to see a professional.
- Avoid cure promises, "one exercise fixes", and guaranteed timelines.
- Patient stories, images and testimonials need written consent, and local advertising rules for health professionals apply.
- For format, use the `social`, `reels-script` and `hook-writer` skills; these content rules win where they conflict.

## Finish

End each clinical draft with: `Draft for review by a licensed clinician. Not a diagnosis.` In the reply, list the items marked missing or `[verify]`.
