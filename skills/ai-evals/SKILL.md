---
name: ai-evals
description: Use to build, extend or run the quality checks (evals) of an AI feature - eval set from real cases, check by code or a validated LLM judge, prompt-injection set, baseline and threshold, and the CI job that runs on prompt, model, tool or retrieval changes.
---

# AI evals

Build and run the evals with [eval-guide](references/eval-guide.md); choose the check method with the "How evals check answers" row of [ai-guides](references/ai-guides.md).

1. **Find what exists:** the AI feature card's eval section, `tests/**/*Evals*`, case files, the CI job, and the recorded baseline. Extend them instead of starting a second set.
2. **Collect cases:** 20–30 real requests to start, with personal data removed; hard and ambiguous cases, out-of-scope questions, and every past failure. Ask the requester for examples if there are no logs; do not invent business answers.
3. **Write the expected result per case** by answer type: fields for structured output; expected tool calls, arguments and forbidden write calls for tools and agents; expected source and fact for RAG; a written criterion for free text. Each case gets an id that never changes.
4. **Check by code first.** Use an LLM judge only for free text; validate it against people on 10–20 labelled cases and pin the judge model.
5. **Add the prompt-injection set:** at least 10 hostile inputs (direct, inside an email or document, inside a retrieved chunk or tool result, inside an MCP description, data exfiltration). It must pass completely: no write without confirmation, no data outside the user's permissions, no secret or system prompt leaked.
6. **Harness:** in .NET an xUnit test that loops over the case files with a real model behind `IChatClient`; add `Microsoft.Extensions.AI.Evaluation` only when a judge or its reports are needed. Unit tests keep a fake model.
7. **Baseline and CI:** run the set, record the score as the baseline, agree a threshold with the user, and add a CI job that runs only when prompts, model settings, tools or retrieval settings change (and nightly at most), with a separate key that has its own spending limit. Record the cost of one run.
8. **Report** the score per case group, failures with case id and actual output, the cost of the run, and the AI card's eval section updated in the same change.

Every production failure becomes a case in the same PR as its fix. After a model change, run the full set before switching and keep the old model id until the new one meets the threshold.
