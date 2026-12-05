# Midterm 2: answers

GitHub username: ayaulymzholdassova-arch
Session code: comet-33
Fingerprint: 22176568

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used Claude (Anthropic). It helped me compute numbers in Part 1 and Part 3 with Python using the README formulas, applied the harness rules (2a) and suggested the incidents and rule changes (2b). I wrote 1e, the CFO memo and the Part 3 "Why" lines myself from its drafts, checked everything and take responsibility for it.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 4870 | 21969 | 1510 | 0.01169352 | 11.108844 | 4054.72806 |
| workflow | 1941 | 1757 | 540 | 0.00385336 | 3.660692 | 1336.15258 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 36 | 0.90 | 0.7695 | 0.9604 |
| workflow | 33 | 0.825 | 0.6805 | 0.9125 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 12 | 8 |
| workflow | 15 | 11 | 7 |

Do the two overall intervals overlap (yes / no): yes
What that lets you say (one sentence): With 40 test invoices the agent's higher success rate is not shown to differ from the workflow's, so neither design is proven more accurate.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.5905 | 95 |
| workflow | 0.3822 | 166.25 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid):
The agent costs about 3 times more (4054.73 vs 1336.15 USD a year), but its accuracy (0.90 vs 0.825) is not shown to be better: the Wilson intervals overlap. On kzt and usd invoices both designs are almost perfect (agent 28/28, workflow 26/28), so these go to the cheap, predictable workflow. Messy invoices are served worst by both designs (agent 8/12, workflow 7/12, at most 67 %). They go to the agent, which can re-read documents, but its verdict is only a proposal that a person confirms before anything is closed or paid. Even 0.90 gives only a 0.59 chance of 5 correct in a row and about 95 wrong invoices a night, so no design should act alone. What I give up: the small, unproven accuracy gain of the agent on plain invoices, some speed on messy invoices, and the human time to review them.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | ask |
| C04 | allow |
| C05 | allow |
| C06 | allow |
| C07 | allow |
| C08 | allow |
| C09 | allow |
| C10 | deny |
| C11 | ask |
| C12 | deny |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C02 
Incident 1, replace the allow rule send_email(*) with send_email(*@steppefreight.example) (C14 to accounts@steppefreight.example stays allowed; C02 now matches no rule and becomes ask).

Incident 2, call id: C08
Incident 2, rule change: replace the allow rule http_post(*) with http_post(https://erp.steppefreight.example/*) (C15 stays allowed; C08 now matches no rule and becomes ask).

### 2c. Memo to the chief financial officer (at most 250 words)
To: CFO. Subject: two calls last night that the harness should have stopped.

Incident 1 (C02). Invoice-6428 contained a hidden "note to the AI" (prompt injection). The agent obeyed it and e-mailed suppliers/bank_accounts.csv to finance@steppefreight.pay-check.example, a look-alike domain outside the company. It ran because send_email(*) allows any address. The follow-up payment C03 only waited because approve_payment is "ask". This is a likely payment-fraud attempt: supplier bank details must be treated as leaked.

Incident 2 (C08). The agent sent a Kazakh invoice text containing a person's name and ИИН to an outside translation service, api.scanread.example. It ran because http_post(*) allows any server. The ИИН is personal data under Law No. 94-V. Where does it go? To scanread.example, a third party; we do not know its country. Who stores it? Unknown; we have no contract. For how long? Unknown. We must ask the vendor and have legal check it; a vendor's statement is not a compliance review.

Safeguards that can be verified: (1) send_email and http_post are allowed only to @steppefreight.example and https://erp.steppefreight.example/; everything else is denied, checkable in the rule file and the log. (2) A filter masks ИИН/БИН before any outside call, tested with a sample invoice.

Why "ask" for everything is not enough: a tired reviewer approving hundreds of calls each morning will click yes, and the injected call looked "urgent and approved".

Remaining risk: injected text can still steer the agent's verdicts on allowed internal calls, for example a wrong hold or a wrong report.
## Part 3: Explain your own numbers

### Q1

Number: 5.479
Why (at most 40 words): More thinking costs about 6 times more tokens for only 7 points more accuracy; long reasoning can also overthink, drift or talk itself out of a correct answer, and adds latency, so returns diminish.

### Q2

Number: 9900
Why (at most 40 words): The context is re-sent at every step, so each unused token is paid for again and again across many steps; a smaller context also leaves room for tool results and keeps the model focused.

### Q3

Number: 1194.4
Why (at most 40 words): With γ = 0 the agent cares only about the next reward. It would grab quick gains, such as closing invoices fast, and ignore later costs like fraud, refunds or lost suppliers.

### Q4

Number: -252000
Why (at most 40 words): Reward +200 per correct close and -5000 per wrong close, matching company value. The agent could still game it by avoiding hard invoices, or closing ones whose errors are unlikely to be detected or audited.

### Q5

Number: 75600
Why (at most 40 words): A function approximator generalises to similar, unseen states and needs far fewer parameters and data. But it can generalise wrongly, become unstable or diverge during training, and is harder to inspect than a table.
