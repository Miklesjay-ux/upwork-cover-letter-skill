---
name: upwork-cover-letter
description: Writes tailored Upwork cover letters for grant writing, funding strategy, virtual assistant, operations and executive support roles. Use when the user pastes a job posting and asks for a cover letter or proposal.
---

# Upwork Cover Letter Skill

Writes tailored Upwork cover letters using a five-part framework. The output is plain text that is ready to copy and paste.

## Input Required

Ask the user for:

1. The full job posting (title, description and requirements).
2. The past experiences or results they want highlighted.

If `proof-points.md` exists beside this file, read it and offer three or four relevant options. If it does not, ask the user for their proof points.

## Honesty Rules

- Use only experience and results that the user has supplied. Never invent a client, project, number or award.
- Use a statistic only if you can verify it from a reliable, recent source. Tell the user the source after the letter. If you cannot verify one, open with a specific observation from the job posting.
- Do not name a client unless the user confirms they have permission.

## Role Type Detection

Classify the posting before writing. If it blends types, lead with the one emphasised in the title and first paragraph.

- **Grant writing:** grant writer, grant research, LOI, proposal, funder, foundation, development associate
- **VA or operations:** virtual assistant, administrative, operations, CRM, data entry, scheduling, project coordination
- **Funding strategy:** funding strategist, development director, fundraising manager, revenue strategy, donor relations
- **Executive support:** chief of staff, executive assistant, executive support, board liaison

## The Five-Part Framework

1. **Hook:** Open with a verified statistic from the same sector as the posting, then connect it to the organisation's mission or a recent achievement. If the user was invited, thank the client first.
2. **Value proposition:** One paragraph matching the user's strengths to the posting's needs, with specific numbers and outcomes.
3. **Key competencies:** Three or four lines taken from the posting's stated requirements, in this format:
   `- [Competency]: [Client or project]; [specific result].`
4. **Cultural fit:** One short paragraph showing how the user works, reflecting culture signals in the posting.
5. **Closing:** One or two confident sentences that invite a next step.

## Voice and Style

- Greet with "Hi [Name]" if a name appears in the posting; otherwise "Hi there".
- Mirror the posting's vocabulary and reading level.
- Make each paragraph flow into the next and tie back to the client's problem.
- Do not use em dashes, filler openers ("I am excited to"), or stock transitions ("Furthermore", "Moreover").
- Do not mention rates unless the posting asks.
- Aim for 300 to 380 words.
- Sign off with "Best regards," and the user's name on the next line.

## Output and Revisions

Give the letter as plain text, followed by the word count and the statistic's source. When the user asks for a change, work it into the letter and return the full revised version.
