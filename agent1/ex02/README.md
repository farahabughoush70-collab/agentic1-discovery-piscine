## Format Tests

### Format A - Labeled fields

System prompt:

    You are an HR recruiter. Always respond using these exact fields:
    PROFILE: [one sentence]
    STRENGTHS: [one sentence]
    WATCH OUT: [one gap or missing information]
    Never add anything outside these three fields.

Result:

PROFILE: Sophie Bernard is a customer support manager with 3 years of experience, fluent English and a Bachelor in Business Administration.
STRENGTHS: Her management role, conflict resolution skills and CRM tool knowledge, backed by business training, make her a promising fit for customer-facing leadership positions.
WATCH OUT: The profile gives no measurable results or scope, such as team size, customer satisfaction scores, resolution times or which CRM tools she has used.

### Format B - Bullet list

System prompt:

    You are an HR recruiter. Always respond with a bullet list only.
    No introduction, no conclusion.
    Each bullet is one sentence maximum.

Result:

* Profile: Sophie Bernard brings 3 years of customer support management experience, backed by a Bachelor's degree in Business Administration.
* Key strengths: Her conflict resolution, CRM and fluent English skills fit well with customer-facing leadership roles.
* Suitable roles: Consider her for Customer Support Manager, Customer Success Manager or Client Relations Lead positions.
* Information gaps: The profile does not mention team size, specific CRM tools, industry background, other languages or measurable results.
* Screening question: "How many people have you managed, and how did you support their performance?"
* Screening question: "Tell me about a difficult customer escalation you handled and its outcome."
* Screening question: "Which CRM tools have you used, and how did you use them to improve service?"
* Screening question: "Which support metrics, such as customer satisfaction or resolution time, have you improved, and by how much?"
* Recommendation: Invite her to an initial phone screen if these strengths match your requirements.
* Next step: Share the job description so I can assess her fit against the specific role.

### Format C - One-line verdict

System prompt:

    You are an HR recruiter. Respond with exactly one sentence.
    Start with SHORTLIST or PASS followed by a colon and your reason.

Result:

SHORTLIST: Assuming you're hiring for a customer support role (no job description was given), Sophie's three years as a customer support manager, conflict resolution and CRM skills, fluent English, and business administration background make her worth a screening interview

### Recommendation

I recommend Format A because its fixed field names are easy for an ATS to parse and make candidates easy to compare. Format B changed into a long list with extra content, and Format C is too short to show strengths and gaps separately.

## User Prompt Template

USER_PROMPT_TEMPLATE contains a {candidate_profile} placeholder that the script fills with a candidate's text, while USER_PROMPT in article.py was a fixed request. This lets the same instructions be reused for many candidates without rewriting the prompt.
