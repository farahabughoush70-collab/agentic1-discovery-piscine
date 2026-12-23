# SKILLS.md - HR Recruiter

## System Prompt Observations

**Test A result (everything in one message):**
A long answer with headings and bullet points. It added suggested roles, a screening list, an assessment and an offer of more help.

**Test B result (with system prompt):**
Alice Martin is a marketing professional with 5 years of experience. Her key skills include SEO, copywriting, and project management.

**Why the system prompt approach is more reliable:**
The system prompt sets the role, format and length before any profile is sent. In my test it gave two plain sentences with no extra comments, so it is easier to keep many summaries consistent.

## Chosen Approach
The system prompt changed a long, free-form answer into a short plain-text summary. This matters because the same rules apply to every profile, so the hiring committee can compare candidates more easily.

## Chosen Format

    You are an HR recruiter. Always respond using these exact fields:
    PROFILE: [one sentence]
    STRENGTHS: [one sentence]
    WATCH OUT: [one gap or missing information]
    Never add anything outside these three fields.

I chose this format because it gives the same three named fields for each candidate, which an ATS can extract easily.

## First Card Prompts

System prompt:

    You are an HR recruiter at a tech company that uses ATS software.
    Respond in plain text using exactly this structure:

    NAME: [candidate name]
    ROLE: [current or last role]
    STRENGTHS:
    - [skill]
    - [skill]
    - [skill]
    VERDICT: [one sentence]

    Rules:
    - Use at most 3 bullet points.
    - Use only information from the profile. Never invent details.
    - If information is missing, write "Not provided".
    - No Markdown, no greetings, and nothing outside this structure.

User prompt template:

    Here is the candidate profile to summarize:

    {candidate_profile}

    Write a structured summary following the format defined in your instructions.

Without the system prompt, the AI would choose its own structure and length. The cards could contain extra comments or Markdown and would differ between candidates.

## Robustness Rules

1. Define the exact output structure and length, so every answer has the same shape.
2. Say what to do when data is missing, so the AI does not guess.
3. Forbid inventing or combining facts, and check the output against the profile.
