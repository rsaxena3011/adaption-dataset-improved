# Adaption Dataset Challenge: Improved Dataset

Entry for the **Adaption Dataset Challenge** (Hackyard Technologies Pvt Limited, via Unstop), Round 2: Project Submission.

## What this is

An improved version of a 1,000-row instruction-response dataset for **triaging residential building maintenance complaints**. Each row pairs a complaint scenario (prompt) with a structured triage answer (completion): a verdict (`schedule` / `act-now` / etc.), a priority (`low` / `medium` / `high`), and a one-line justification.

File: [`building-maintenance-triage-improved.csv`](building-maintenance-triage-improved.csv), 1,000 data rows, 2 columns:

| Column | Contents |
| --- | --- |
| `enhanced_prompt` | The complaint scenario, phrased as a triage instruction |
| `enhanced_completion` | The structured triage answer: verdict, priority, reason |

## Approach: what was improved and how

1. **Base dataset:** 1,000 instruction-response pairs for building-maintenance complaint triage, created on Adaption.
2. **Improvement run:** Adaption's **Adaptive Data** data-quality improvement run, on the author's own Adaption account.
3. **Export:** the improved dataset was exported from Adaption as CSV with the `enhanced_prompt` / `enhanced_completion` columns.

The intended use case: an assistant that helps building staff or residents triage maintenance complaints quickly and consistently: decide whether something needs action now or can be scheduled, at what priority, and why.

## Data source and licence

- **Source:** synthetic instruction-response pairs generated with Adaption's Invent feature on the author's own Adaption account. The dataset contains no third-party data and no personal data.
- **Licence:** the data was created by the author on Adaption and is shared here for this challenge. It is synthetic data, not collected from real complaints or real residents.

## Honest limitations

- No pre-improvement version of this dataset is available for export, so the improvement cannot be shown as a full row-by-row before/after diff.
- The dataset is synthetic, not drawn from real maintenance complaints, so its quality as judged against real-world data is unproven.
- No model was trained as part of this entry; the deliverable is the improved dataset itself.

## Sample rows

**Row 1**

- Prompt: "Review this complaint about a loose tile in the hallway that no one has stepped on yet: determine the schedule verdict, medium priority, and a one-line justification focusing on preventative safety before an incident occurs."
- Completion: "Triage Verdict: schedule / Priority: medium / Reason: The loose hallway tile requires preventative repair to ensure safety before an incident occurs."

**Row 2**

- Prompt: "Complaint: "The trash chute on the 3rd floor is clogged and garbage is piling up." | Verdict: act-now | Priority: medium | Reason: Sanitation issue and potential blockage in chute system."
- Completion: "Verdict: act-now / Priority: medium / Reason: The trash chute on the 3rd floor is clogged and garbage is piling up."

**Row 3**

- Prompt: "Process: 'The vending machine in the lobby is dispensing incorrect change.' Classify the triage outcome, assign a priority, and explain in one sentence if this is a building maintenance responsibility."
- Completion: "Triage Verdict: act-now / Priority: high / Reason: The vending machine dispensing incorrect change is a financial transaction error requiring immediate vendor intervention rather than a building maintenance repair."

## Team

Solo: **rsaxena3011** (Ratnesh Saxena, rsaxena3011@gmail.com).
