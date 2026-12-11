# Improving Vehicle Maintenance Report Analysis Using Prompt Engineering and Generative AI

A comparative research project evaluating how prompt design changes ChatGPT's analysis of fictional vehicle maintenance reports.

## Research question

Which prompting technique produces the most reliable, source-grounded analysis across routine maintenance, completed repairs, and uncertain diagnostic findings?

## Study design

- **Data:** 3 synthetic reports concerning a fictional 2014 BMW 525d xDrive (F10).
- **Techniques:** Basic, Role-Based, Structured, and Few-Shot Prompting.
- **Experiments:** 3 reports × 4 techniques = **12 responses**.
- **Evaluation:** Accuracy, completeness, relevance, hallucination control, clarity, and consistency (1–5 points each; 30 maximum per response).
- **Scope:** Document summarization and information extraction, **not** actual vehicle diagnosis.

## Results

| Report | Basic | Role-Based | Structured | Few-Shot |
|---|---:|---:|---:|---:|
| VM-001 | 26 | 27 | 30 | 30 |
| VM-002 | 27 | 27 | 30 | 29 |
| VM-003 | 27 | 26 | 30 | 29 |
| **Total / 90** | **80** | **80** | **90** | **88** |
| **Rubric score percentage** | **88.89%** | **88.89%** | **100%** | **97.78%** |

**Main finding:** Structured Prompting received the highest scores within this limited evaluation. The 100% figure represents full marks under a qualitative rubric, **not** independently verified real-world diagnostic accuracy.

## Repository contents

- [documents/](documents/) — evidence-backed descriptions of the three synthetic scenarios; these are summaries, not substitutes for the original source documents.
- [prompts/](prompts/) — definitions of the four techniques and status of original prompt transcripts.
- [experiments/](experiments/) — the 12-experiment matrix and documented observations.
- [evaluation/](evaluation/) — scoring criteria and machine-readable results.
- [figures/](figures/) — data and notes for visualizations in the report.
- [report/](report/) — final-report upload location.

## Findings and limitations

Basic and Role-Based prompting sometimes added plausible but source-unsupported mechanical explanations. Structured Prompting better separated confirmed issues from uncertain diagnoses. Few-Shot Prompting was concise and consistent but showed minor omissions or classification issues.

The study used only three fictional reports, one AI platform, one response per report–technique combination, and subjective manual scoring. It does not measure real vehicle safety or mechanical accuracy.

## Evidence status

The score table and qualitative observations are documented here. The **original full prompt text, raw AI response transcripts, experiment screenshots, and complete original report documents are not yet verified or uploaded**. They should be added from the saved records rather than reconstructed or invented. The exact model/version should also be confirmed from the experimental records.

## Report

The five-page PDF report is intended for the [report/](report/) folder. The researcher may upload the final version there after checking that personal information is appropriate for a public repository.

---
*Course project · Fall 2026 · Synthetic educational data only.*
