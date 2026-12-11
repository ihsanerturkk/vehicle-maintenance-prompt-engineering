# Prompting techniques — research descriptions

The study compared four prompt styles. **These descriptions are not the verbatim original prompts** and must not be represented as exact experiment inputs. Original prompt text should be copied from the preserved experiment conversations when available.

| Technique | Setup | Main design characteristic |
|---|---|---|
| Basic | General instruction to analyze the supplied report | No detailed output structure or restrictions |
| Role-Based | Assign the model the role of an automotive maintenance expert | Professional perspective |
| Structured | Ask for specific fields such as vehicle, confirmed findings, work done, recommendations, uncertainty, and cost | Fixed sections and a source-only constraint |
| Few-Shot | Provide two formatted examples (Audi A4 and Volkswagen Golf), then ask for the new report in the same style | Example-driven consistent formatting |

All four techniques were applied to each of three reports in separate chats; output was evaluated with the same six-criterion rubric. This repository records the design of the experiment; it does not claim that these technique descriptions reproduce the exact words entered during testing.

## Evidence needed to reproduce the study

1. Exact text of each tested prompt (including the example texts for Few-Shot).
2. Complete VM-001, VM-002, and VM-003 source documents.
3. Full model responses or original screenshots for all 12 experiments.
4. The exact ChatGPT model/version and experiment settings, if available.
