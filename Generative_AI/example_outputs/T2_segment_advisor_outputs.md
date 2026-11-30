# Example Outputs - Template 2: Segment-Aware Advisor (`T2_segment_advisor`)

Model answers for the four test cases, copied from `Generative_AI/test_results/test_results.csv`.
Model: `openai/gpt-oss-120b` on Groq (temperature 0.2). Prompt: `Generative_AI/prompts/T2_segment_advisor.txt`.

## high_row651

**Input:** p=0.635, High, Segment 4 (50%), top drivers: City development index: 0.62 (below average, average 0.83), Company information: missing

**Words:** 106 | **Flesch-Kincaid grade:** 13.25 | **Keyword alignment:** 0.33

**Output:**

**Segment comparison:**  
The candidate’s 63.5% chance of looking for a new job is above the Segment 4 rate of 50%, indicating a higher priority for retention focus.  

**Key drivers:**  
- Low city development index (0.62) - a below-average environment that increases turnover risk.  
- Missing company information - lack of data signals uncertainty and raises risk.  
- Very limited experience (< 1 year) - early-career stage contributes to higher mobility.  

**Retention plan:**  
1. Offer a structured onboarding and mentorship program to address the candidate’s limited experience and build engagement.  
2. Provide clear, personalized communication about company details and growth opportunities to mitigate uncertainty from missing information.

---

## elevated_row242

**Input:** p=0.553, Elevated, Segment 3 (14%), top drivers: Company information: missing, Company size: unknown

**Words:** 97 | **Flesch-Kincaid grade:** 11.84 | **Keyword alignment:** 0.33

**Output:**

**Segment comparison:**  
The candidate’s 55.3% chance of looking for a new job is well above the Segment 3 rate of 14%, indicating a high priority for retention focus.  

**Key drivers:**  
- Missing company information adds the largest risk (+1.05).  
- Unknown company size contributes additional risk (+0.18).  
- Graduate education level also raises risk (+0.16).  

**Retention plan:**  
1. Conduct a targeted outreach to gather and update the candidate’s company-related data, reducing the risk from missing information.  
2. Offer a development or career-growth program that aligns with the candidate’s graduate background, addressing the education-related risk and increasing engagement.

---

## low_row1668

**Input:** p=0.093, Low, Segment 3 (14%), top drivers: City development index: 0.88 (above average, average 0.83), Company information: provided

**Words:** 96 | **Flesch-Kincaid grade:** 12.67 | **Keyword alignment:** 0.17

**Output:**

**Segment comparison:**  
The candidate’s 9.3% chance of looking for a job change is well below the Segment 3 rate of 14%, indicating a lower priority for immediate retention focus.

**Key drivers:**  
- High city development index (0.88) reduces turnover risk.  
- Provided company information further lowers risk.  
- Extensive 16 years of experience also contributes to stability.

**Retention plan:**  
1. Offer targeted professional development programs that leverage the candidate’s long experience, reinforcing engagement.  
2. Share regular updates about company initiatives and local market growth to maintain the positive impact of the provided information and city index.

---

## borderline_row817

**Input:** p=0.319, Low, Segment 1 (30%), top drivers: Company information: missing, City development index: 0.80 (below average, average 0.83)

**Words:** 91 | **Flesch-Kincaid grade:** 11.50 | **Keyword alignment:** 0.00

**Output:**

**Segment comparison:**  
The candidate’s 31.9% chance of looking for a job change is slightly above the Segment 1 rate of 30%, indicating a modestly higher priority for monitoring.

**Key drivers:**  
- Missing company information adds risk (+0.72).  
- Unknown company size adds risk (+0.18).  
- Graduate education adds risk (+0.16).  

**Retention plan:**  
1. Conduct a targeted outreach to gather and update the candidate’s company information, reducing uncertainty-related risk.  
2. Offer a development program or role clarification that highlights growth opportunities, addressing the risk linked to education level and unknown company size.

---
