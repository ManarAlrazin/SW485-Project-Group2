# Example Outputs - Template 1: Decision Card (`T1_decision_card`)

Model answers for the four test cases, copied from `Generative_AI/test_results/test_results.csv`.
Model: `openai/gpt-oss-120b` on Groq (temperature 0.2). Prompt: `Generative_AI/prompts/T1_decision_card.txt`.

## high_row651

**Input:** p=0.635, High, Segment 4 (50%), top drivers: City development index: 0.62 (below average, average 0.83), Company information: missing

**Words:** 26 | **Flesch-Kincaid grade:** 9.64 | **Keyword alignment:** 0.14

**Output:**

High risk; HR should act now.  
City development index low (0.62) and missing company information are the strongest risk drivers.  
Initiate outreach to discuss retention opportunities.

---

## elevated_row242

**Input:** p=0.553, Elevated, Segment 3 (14%), top drivers: Company information: missing, Company size: unknown

**Words:** 28 | **Flesch-Kincaid grade:** 10.81 | **Keyword alignment:** 0.00

**Output:**

Elevated risk; HR should act now.  
Missing company information and unknown company size are the strongest risk drivers.  
Initiate a follow-up to collect company details and size information.

---

## low_row1668

**Input:** p=0.093, Low, Segment 3 (14%), top drivers: City development index: 0.88 (above average, average 0.83), Company information: provided

**Words:** 30 | **Flesch-Kincaid grade:** 12.70 | **Keyword alignment:** 0.14

**Output:**

Decision: Low risk; continue monitoring.  
Why: High city development index and provided company information lower the risk.  
Action: Schedule a quarterly check-in to review any changes in the candidate’s situation.

---

## borderline_row817

**Input:** p=0.319, Low, Segment 1 (30%), top drivers: Company information: missing, City development index: 0.80 (below average, average 0.83)

**Words:** 31 | **Flesch-Kincaid grade:** 13.94 | **Keyword alignment:** 0.00

**Output:**

Decision: Low risk; continue monitoring.  
Why: Missing company information raises risk while a below-average city development index lowers it.  
Action: Request the candidate’s current company details to fill the missing information.

---
