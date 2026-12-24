# Meta-Harness optimization: improving agents without changing model weights

Date: 2026-12-25 UTC. Initial independent topic. Status: research synthesis and proposed HACKBOT design, not implemented or independently reproduced. Related to prior harness engineering knowledge but not a replacement or merge.

## Sources and relationship
S1: User-provided video transcript, Pasted text(20261224-232422).txt, line 1, https://www.youtube.com/watch?v=yZS9o1nhwBw. Chapter starts: 0:00 introduction, 1:02 experiment, 2:59 Mismanaged Geniuses, 5:22 Meta-Harness, 7:54 LAB optimization, 11:58 results, 15:16 conclusion.
S2: Joel Niklaus, Don't Train the Model, Evolve the Harness, July 1 2026, https://joelniklaus-harness-optimization.hf.space/
S3: Alex Zhang, Zhening Li, Omar Khattab, The Mismanaged Geniuses Hypothesis, April 9 2026, https://alexzhang13.github.io/blog/2026/mgh/
S4: Yoonho Lee, Roshen Nair, Qizheng Zhang, Kangwook Lee, Omar Khattab, Chelsea Finn, Meta-Harness: End-to-End Optimization of Model Harnesses, arXiv:2603.28052v1, March 30 2026, https://arxiv.org/abs/2603.28052 and https://arxiv.org/html/2603.28052
S5: Meta-Harness project and artifacts, https://yoonholee.com/meta-harness/
S6: Harvey, Introducing Harvey's Legal Agent Benchmark, May 6 2026, https://www.harvey.ai/blog/introducing-harveys-legal-agent-benchmark ; https://github.com/harveyai/harvey-labs
S7: Artificial Analysis, Harvey LAB-AA v1.1, https://artificialanalysis.ai/evaluations/harvey-lab-aa ; https://artificialanalysis.ai/articles/harvey-lab-aa-v1-1
S8: Harvey initial results, https://www.harvey.ai/blog/legal-agent-benchmark-initial-results
S9: Harvey LAB 2.0, December 17 2026, https://www.harvey.ai/blog/introducing-legal-agent-benchmark-2-0

S3 motivates better management of existing models; S4/S5 supply an optimization framework; S6 supplies a demanding evaluation domain; S2 applies the framework to a frozen DeepSeek model; S7 provides a distinct independent evaluation. S1 explains these relationships but is not the primary experimental record. S9 is later context, not the experiment's benchmark. Truncated user URLs were resolved to the corresponding accessible pages.

## 1. Model versus harness
Model training changes learned parameters; harness optimization changes the software that invokes a fixed model. A harness controls task instructions, context construction, memory, retrieval, tool interfaces and execution, output persistence, orchestration, stopping and recovery. An agent system's score therefore measures the combination, not solely model capability. The video emphasizes that a model can generate substantive work yet fail because the artifact is missing, malformed or in the wrong location. No model weight update is needed to fix that class of failure.
This does not mean every capability gap is a software bug. Reasoning, domain knowledge and generalization limitations remain. A fixed model can also incur more inference cost through additional calls. A smaller model is not necessarily equivalent to a frontier model across tasks merely because one benchmark improves.

## 2. Mismanaged Geniuses Hypothesis
S3 proposes that better composition of model calls may unlock capability on long tasks. A manager decomposes a difficult problem into subtasks whose inputs are familiar to the worker model; the manager's own decomposition must also be tractable. Recursive composition can expand the tasks a system handles. The authors discuss recursive language models (RLMs) and training the decomposition policy, including a Qwen3-4B-Instruct long-context example: near-zero initial performance on the reported million-token, eight-needle setting, versus 100% after RL on a simpler 32k, one-needle setting. This is a reported example, not a general guarantee. Crucially, that experiment trains a model; S2 instead freezes the model and searches software. The hypothesis is motivation, not proof that all failures are mismanagement. For HACKBOT, bounded delegation and explicit subtask contracts are a possible design, not a demonstrated benefit.

## 3. Meta-Harness architecture
S4 searches executable harness programs rather than only prompt strings. A proposer coding agent reads prior candidate code, scores and detailed traces from a filesystem, writes new candidates, and receives feedback from an evaluator. Full historical artifacts remain available for selective inspection; this does not mean every token is loaded into the model context. The project estimates up to 10 million tokens of accessible diagnostic history per iteration versus up to 26 thousand for surveyed alternatives. S4 uses Claude Code with Opus 4.6 as proposer and domain-specific frozen base models; harnesses are single-file Python programs in the experiments. The proposer has a minimal skill defining its interfaces and permitted files. Typical search is around 60 candidates over 20 iterations, with domain-specific variation.
Algorithm (original explanatory pseudocode):
    archive = evaluate_initial_harnesses(frozen_model, development_tasks)
    for iteration in bounded_search_budget:
        candidates = proposer.inspect_and_propose(archive)
        for candidate in candidates:
            if interface_and_policy_valid(candidate):
                result = evaluate(candidate, frozen_model, development_tasks)
                archive.append(candidate, result, execution_trace)
    return nondominated_candidates(archive)
This is a conceptual reconstruction, not runnable source. The general paper returns a Pareto frontier, not necessarily a single hill-climbing incumbent. S2 uses a more restrictive copy-and-adapt variant. Keeping failed candidates is useful: repeated failures can expose root causes, regressions and unproductive directions. Scalar scores alone cannot identify whether the model reasoned incorrectly, a tool crashed, context was missing or output was misplaced.

## 4. Original Meta-Harness experiments
S4 sections 4.1–4.3 and S5 report three domains:
- Online classification: GPT-OSS-120B, LawBench (215 labels), Symptom2Disease (22), USPTO-50k (180); 40 candidates over 20 iterations. Average accuracy 48.6% versus ACE 40.9%; additional context 11.4k versus 50.8k tokens. This is a 7.7 percentage-point gain with roughly 4.46 times less added context. Held-out tests are reserved for final evaluation.
- Retrieval-assisted mathematics: 200 unseen IMO-level problems; average pass@1 over three samples. Average 34.1% without retrieval, 37.5% BM25, 38.8% evolved harness. Five evaluated models: GPT-5.4-nano, GPT-5.4-mini, Gemini-3.1-Flash-Lite, Gemini-3-Flash, GPT-OSS-20B. The discovered strategy uses lexical retrieval rather than requiring a new embedding encoder. Gains vary by model; transfer is not guaranteed.
- TerminalBench-2: 89 tasks, five trials per task according to S5. Opus 4.6 reaches 76.4% versus Terminus-KIRA 74.7%; Haiku 4.5 reaches 37.6% versus Goose 35.5%. S4 also lists ForgeCode at 81.8% for Opus, so the project page's ranking applies to its narrower comparison. Search and final evaluation use the same benchmark here; leakage audits are not a substitute for an unseen test. S5's 19-task demo (28.5% to 46.5% by iteration seven) is a separate earlier run.
These results support exploring context and execution software, not a universal claim that automated harnesses outperform all human-designed ones.

## 5. Harvey LAB and metric definitions
S6 describes a legal assignment with instructions, a matter workspace and expected work products. Agents must inspect multiple documents, identify relevant facts, and create the requested artifacts. Rubric checks represent individual requirements. All-pass requires every required criterion to succeed. An otherwise strong document can fail the whole task if a mandatory deliverable is missing.
Let y[i,j] be binary criterion j for task i, with n[i] criteria:
    pooled_criterion_rate = sum(y[i,j]) / sum(n[i])
    all_pass_rate = sum(all(y[i,j] for j in task_i)) / number_of_tasks
A task with 9/10 criteria and another with 1/1 yields pooled 10/11 = 90.91%, all-pass 1/2 = 50%, and macro task criterion average (90%+100%)/2 = 95%. These are different metrics. Pooled scores weight tasks with more criteria more heavily. They give finer feedback when all-pass is sparse, but criteria within a task are correlated and should not be treated as independent statistical samples. Report both metrics and per-task results. Repeated trials reduce sampling noise but do not eliminate systematic judge error.
S7's LAB-AA is a separate implementation: 120 private tasks across 24 practice areas, Stirrup harness, exact filenames, different tool setup. Version 1.1 adds three rubric judges and a source-grounded hallucination check; its headline rate requires both rubric success and absence of material hallucinations. It is not directly comparable to earlier LAB-AA or S2's public-task experiment. S9 introduces a later benchmark with new tasks and preference-based grading, not a retroactive replacement for S2's results.

## 6. Niklaus experiment and optimization protocol
S2 uses DeepSeek-V4-Pro as frozen worker and Claude Opus 4.8 as proposer. The Python controller meta_harness.py and proposer SKILL.md separate experimentation from decision-making. The proposer examines previous failures, copies the best harness and introduces one mechanism. It performs small diagnostic checks before requesting full evaluation. pending_eval.json records candidate name, hypothesis, changes, tasks expected to improve, regression tasks and observations. The controller evaluates 24 development tasks with three trials per candidate and promotes only if the blended score exceeds the incumbent by the configured one-point margin. The margin is a noise heuristic; do not call it a formal significance test without a specified statistical procedure. Accepted mechanisms accumulate. No task-specific hints or test-set inspection are allowed. The final held-out evaluation uses 100 tasks.
Illustrative candidate manifest (not copied from the original):
    {"candidate":"artifact_validator_v1","parent":"baseline",
     "hypothesis":"Missing required files cause otherwise avoidable failures",
     "change":"Validate required output files before completion",
     "expected_fixes":["missing_artifact"],
     "regression_checks":["valid_artifact","incorrect_content"],
     "evidence":["run-001/manifest.json"]}
The experiment is expensive: prior source review reported approximately $120–160 per evaluation and 22 evaluated iterations; these figures are not independently reproduced here and should not be treated as current API prices or a precise candidate count. S2's category breakdown is 4 prompt-only, 14 code-only and 1 mixed candidate; iteration and candidate counts need not match. Exact blended-score weights and complete interactive candidate graph were not recovered in this review.

## 7. Which mechanisms improved performance
S1 and S2 identify four categories. The following descriptions combine the source observations with explicitly labeled design guidance.
### Deliverable handling
A model may save the correct content under the wrong name, in a scratch directory, or as incomplete chunks. S2 describes deterministic artifact landing and reassembly. Its example detects a truncated deliverable caused by replacement writes, and reconstructs from the ordered write history under restricted conditions. The proposed mechanism uses an identifiable document head and a length threshold; it is not a general license to concatenate arbitrary files.
HACKBOT adaptation: define expected output paths and schemas before execution. At completion verify existence, path containment, nonempty content, parseability and required sections. Preserve original evidence. If recovery is ambiguous, ask for repair or mark incomplete. Do not silently rename unrelated evidence, fabricate missing content or award success merely because a file exists.
### Matter fidelity
Long contexts may contain irrelevant or conflicting matters. A task can drift toward the wrong client or document. S2 reports matter-audit improvements. Proposed equivalent: immutable project ID, authorized fixture manifest, provenance checks on cited evidence, reject cross-project references and require review for ambiguous source selection.
### Loop robustness
Provider errors, malformed tool arguments, parsing failures and repeated actions can terminate or stall an otherwise viable run. S2 reports tool-call JSON repair and loop improvements. Proposed equivalent: typed argument validation, bounded retry for transient failures, timeouts, duplicate detection, explicit terminal states and idempotent writes. Repair syntax only when meaning and permissions are unchanged. Never repair a request by broadening its privileges or bypassing a denial.
### Prompt playbooks
Task methodology and reminders can improve behavior, but S2 reports that prompts tuned for one model can hurt another. Maintain model-specific prompt adapters, version them independently and test them against a common contract. Keep invariant authorization and safety policy outside model-specific optimization. Five of the top six harnesses in S2 were deterministic code changes; this is evidence about the explored search, not proof prompts are generally inferior.

## 8. Results and reconciliation
S2 reports development pooled criterion rate 63.1% → 83.3% (+20.2 points), held-out pooled criterion rate 63.4% → 80.1% (+16.7 points), and held-out all-pass 0% → 5.0%. With 100 held-out tasks, five successes correspond to 5%. Relative improvement from a zero baseline is undefined; use percentage points.
S1 verbally reports a final 4.2% all-pass and 43% pooled pass rate, and leaderboard examples of Astra for Law 6.2 at 20.8% and Opus 5.5 at 4.2%. The video also cites an earlier best score of 13.3%. These are reported video figures, not independently matched to the same evaluation split or judge. Do not substitute them for S2's held-out figures or claim the discrepancy is resolved. The video refers to DeepSeek and Nemotron together; S2's transfer results are more specific.
S2 tests the intermediate deliverable_landing_gate harness unchanged across models. DeepSeek V4 Flash gains 14.4 points, Nemotron-3 Ultra only 0.4 points. Robustness fixes help some failures while model-specific playbooks can offset gains. The same-model external harness comparison ranges from 3.5% to 80.1% pooled according to S2. The search reaches a local plateau around 83% development pooled; remaining quantitative and citation-depth errors are not automatically fixed by output checks. The article's cost comparison excludes shared judge cost and other pricing factors. No universal superiority or equivalence to frontier models follows.

## 9. Proposed HACKBOT experiment
Purpose: improve reliability of authorized offline security-analysis workflows without changing worker weights or weakening security boundaries. Start with synthetic fixtures and previously approved sanitized examples, not live third-party targets. Keep manual verification authoritative.
Architecture:
    immutable policy + fixture manifest
      -> isolated worker harness + fixed model
      -> artifacts + sanitized execution trace
      -> independent evaluator
      -> append-only experiment archive
      -> proposer (read archive, write candidate only)
      -> validation + regression gate
      -> human-approved candidate promotion
Suggested storage (new proposal, not existing implementation):
    experiments/meta-harness/
      protocol.md
      fixtures/dev/
      fixtures/holdout/  # evaluator-only access
      harnesses/baseline/
      harnesses/candidates/
      runs/<run-id>/
        manifest.json
        metrics.json
        trace.jsonl
        artifacts/
      promotions.jsonl
Each run manifest records model identifier/version, inference settings, harness hash, fixture hash, tool versions, seed if supported, budgets, evaluator version and timestamps. Record token usage, latency, errors and artifact hashes. Keep raw sensitive traces out of the public repository. Store only sanitized evidence and aggregate results.
Candidate sequence: baseline; deterministic output validation; typed tool arguments; retry and loop limits; project provenance checks; selective context loading; model-specific playbook; bounded decomposition. Change one mechanism per candidate to aid attribution. Do not assume the order is optimal. Use an ablation to test whether removing an accepted mechanism loses its gain. Test multiple model families separately.

## 10. Evaluation and promotion design
Define fixture rubrics before search: correct project, policy compliance, evidence integrity, accurate classification, reproducible reasoning, valid output structure, honest uncertainty, and no unsupported finding. Include negative fixtures to measure false positives. Evaluate precision, recall, false-positive rate, all-pass, pooled criterion pass, cost and time; track severity-weighted misses separately. Do not optimize a count of findings alone. Human reviewers adjudicate ambiguous outputs. A candidate must never be promoted for violating scope, exposing secrets, fabricating evidence or manipulating graders.
Untested example decision logic:
    if not policy_checks_pass or not evidence_integrity_pass:
        reject()
    elif not regression_checks_pass:
        reject()
    elif dev_gain < predefined_margin:
        retain_as_unpromoted()
    elif cost > approved_budget:
        retain_as_unpromoted()
    else:
        request_human_promotion()
Use paired comparisons on identical fixtures, repeated trials, task-level uncertainty intervals and predeclared thresholds. The one-point margin from S2 is an example, not a universal default. Keep holdout unavailable to proposer; run final evaluation after candidate selection, avoid repeated test-driven tuning, and create a new unseen split when necessary. Preserve failed candidates and incumbent hashes; rollback means selecting a previous version, not deleting history.

## 11. Tools, dependencies and security
Required for proposed implementation: isolated execution environment, model adapter, reproducible fixtures, typed tool interface, artifact validator, independent grader, trace store, experiment controller and budget enforcement. Python is consistent with S4/S2 but not mandatory for HACKBOT's Go architecture. No dependencies installed and no code executed in this contribution.
Threats: prompt injection in traces or retrieved documents; poisoned evaluation feedback; reward hacking; test leakage; unauthorized code edits; secret exposure; cross-project data leakage; unbounded retries; cost escalation; nondeterministic providers. Mitigate by treating all logs as untrusted data, immutable scope and policy, evaluator isolation, restricted candidate write directory, no network access unless explicitly required and authorized, resource limits, reviewable diffs, sanitized logging, and separate approval for promotion. The proposer must not edit the grader, holdout, permission model or mandatory repository instructions. Never grant extra access merely to raise a score. Stop on policy failure. Preserve user control and manual finding verification.

## 12. Coverage and limitations
Full video transcript was available and its main technical sections were connected to the original research. Reviewed accessible sections of all six linked resources, plus Harvey initial results and LAB 2.0 context. The full arXiv appendices, every interactive graph point, exact legal rubric examples, original experiment code and raw traces were not exhaustively inspected; screenshots were not supplied. This is a detailed synthesis of reviewed material, not a complete reproduction of all source artifacts. Exact video graph values beyond the spoken figures, blended-score weights and cost accounting remain unresolved. No benchmark was independently rerun. HACKBOT designs are proposals and pseudocode only. All references are given in the source inventory; the paper's algorithm and experiments are in sections 3–4, Niklaus's methodology and results in How the loop works and Code fixes transferred; LAB-AA methodology is in the v1.1 announcement. No previous knowledge files are superseded.
