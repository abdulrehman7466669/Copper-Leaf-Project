# Step 01: model choices

Date: 30 December 2026

## What my app shows today

From my screenshot of the menu:

- Models: Opus 5.6, Sonnet 5.6, Fable 5.2 (requires usage credits), Haiku 5.5. There is also a "More models" menu, not opened.
- Effort settings, shown with Opus 5.6 selected: Low, Medium (recommended), High, Extra, Max (5× or more usage)
- The menu's note on effort: "Higher effort means more thorough responses, but takes longer and uses your limits faster."

## My choices

| Job | Model | Effort | Why (one line) |
|---|---|---|---|
| Matching payments | Opus 5.6 | Medium | If a payment is matched to the wrong invoice, one customer gets chased for money they paid and another looks paid when they are not. I would notice by comparing the customer name, invoice number and amount, and anything that doesn't fit goes to unallocated, not a guess (policy 8.1). |
| Month-end report | Opus 5.6 | Medium | Many figures must agree and management relies on them. I would check the totals myself in Excel, as I did in row 9. |
| Drafting a reminder | Haiku 5.5 | Low | It is short and simple, and a person reads and sends every reminder (policy 5.3), so a mistake can be caught before it goes out. |
| Summarising a customer email | Haiku 5.5 | Low | The email is short, so I can check the summary against it in a minute. |
| Decision note for Amira | Opus 5.6 | High | It needs judgement, and a mistake could lead to a wrong decision. It is not a daily job, so the extra time and usage are worth it. I would check every quote in the policy. |

## Tested

My Harbourline runs, from `field-notes.md`, rows 11 to 13. These runs were not independent, because they shared one chat. I did not repeat the test.

| Setting | Time | Right? | Sections right? | What it left out or added |
|---|---|---|---|---|
| Run 1: haiku 5.5, low effort | 1s | Yes on the policy | I found its quotes in 4.1 to 4.4 | It added that the end-of-November promise has passed, and an extra paragraph correcting itself |
| Run 2 (Retry): opus 5.6, medium effort | 2s | Yes on the policy | I found its quotes in 4.1 to 4.4 | It added a "62 days overdue" calculation from today's date |
| Run 3 (Retry): haiku 5.5, low effort | 2s | Yes on the policy | I found its quotes | It left out the opening words of 4.1 and did not mention the 10 percent condition in line 1. It added an extra paragraph |

**Which of the five jobs the cheaper setting is good enough for:**

Probably drafting a reminder and summarising a customer email, because I can check both quickly. My Harbourline runs quoted the policy correctly, but they shared one chat, so they are not a fair test of Haiku on its own. I did not repeat the test.

**What always picking the strongest would cost Copperleaf:**

It would use up our limits faster and take longer. My menu says higher effort "takes longer and uses your limits faster", Max uses 5 times or more, and Fable 5.2 needs extra usage credits. For a short reminder that a person checks anyway, we would pay more for little benefit.
