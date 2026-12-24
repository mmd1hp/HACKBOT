# Ross Mike — Context engineering and recursive skill development
Date: 2026-12-25 UTC. Initial independent topic. Source-derived technical documentation, not a tested implementation.

## Scope and provenance
Source: user-supplied podcast transcript featuring Ross Mike and Greg, Pasted text(20261224-224328).txt (file_000000002554920a9545845636ae4472). Exact episode title, URL, timestamps and visual diagrams unavailable. The owner approved proceeding without the optional diagram. This is a separate video from Jason Haddix's Armada presentations. Earlier overlapping notes in knowledge/2026-12-25-hackbots-armada-agent-engineering-v002.md remain immutable; this file is the dedicated source-specific reference. The source concerns general-purpose agent productivity, not a description of Armada.

## Core thesis
Ross argues that capable contemporary models make context and harness quality particularly important. He mentions Opus 4.6 and GPT 5.4 and contrasting opinions about UI and backend coding strengths. These are speaker opinions, not controlled comparisons. His principle is to provide the model with unique workflow knowledge rather than repeat general knowledge it can infer. He favors minimal initial context, incremental development and measuring productivity rather than agent count.

## Architecture and context assembly
The transcript describes a provider system prompt, optional AGENTS.md/CLAUDE.md instructions, skill metadata, tool definitions, relevant codebase and user conversation. A harness mediates tool execution: the model proposes an action and the harness executes authorized operations and returns results. Actual context construction depends on provider and implementation. Conversation growth can cause compaction; illustrative numbers are 20,000 initial tokens and 250,000 near a limit, not universal capacities. Compaction can lose details, so important state and evidence should be persisted externally.
The speaker's analogy of tokens mapping to nearby points in a vector graph is an oversimplification, not a correct description of autoregressive transformer generation. Models predict token distributions conditioned on context; the podcast does not establish claims about consciousness or reasoning.

## Always-on instructions versus progressive disclosure
Ross argues that most users do not need large always-on instruction files (his 95% estimate is opinion). Exceptions include proprietary information, unique company methodology and constraints needed on every turn. HACKBOT's mandatory authorization, repository and workspace rules belong in always-on instructions. General facts such as the framework used in an inspectable codebase may be redundant; project-specific currency, report conventions or workflows can be supplied when needed.
Skills expose a name and description first, then load their detailed body when selected. This is progressive disclosure. It avoids loading every specialized workflow on every request. The exact behavior depends on the harness; selected skills may remain in context. Descriptions must identify when the skill applies, not merely give it a catchy name. Code and well-structured templates can themselves provide context for implementation tasks; the speaker anticipates renewed value in templates, which is a prediction.

## Token measurements and cost
Reported demonstration: a 116-line code-structure skill contains 944 tokens, while its name and description contain 53 tokens. The difference is 891 tokens, or 94.4% of the full skill's initial token contribution. This is not a 94.4% reduction in total model usage or price. The full skill still needs loading when selected. A hypothetical 1,000-line instruction file is estimated at 7,000 tokens. Exact counts depend on tokenizer and content. The speaker suggests keeping context between fresh and roughly 70% full, with approximately 10% initially occupied; this is a heuristic, not a universal quality threshold.
Illustrative accounting: if full instructions would be included in N requests, their uncached input contribution is 944N; metadata-only contribution is 53N plus body loads. With ten requests and one additional body load of 891 tokens, the illustrative difference is 8,019 tokens. Real billing depends on caching, retained context, output/reasoning tokens, retries, provider rates and subscription rules. No actual cost dataset supplied.
Proposed measurement: record input, cached input, output, model, harness, elapsed time, tool calls, retry count and verified task completion. Compare cost per accepted result. Do not remove essential authorization or evidence requirements to reduce tokens.

## Skill creation: demonstrate before codifying
The speaker opposes immediately writing a skill from an imagined workflow. Instead:
1. Identify a recurring workflow and desired outcome.
2. Perform it interactively with the agent, step by step.
3. Correct errors and explain what good and bad outcomes look like.
4. Repeat successful execution to establish a representative example.
5. Ask the agent to review the observable workflow and create a skill from it.
6. Run the skill independently and verify its output.
The reason is that generic instructions lack the user's exact tool interactions, preferences, decision rules and success criteria. The agent can draft the skill; manual authorship is not required. The speaker reports a personal 100% hit rate, not an independently measured reliability result.
Example: sponsor screening. The speaker uses a separate OpenClaw email account, forwards sponsor messages and has the agent check every 15 minutes. Initially a vague instruction to research sponsors produced uniformly positive conclusions. The guided workflow added checks of company Twitter, YouTube, Trustpilot and funding, with a personal rejection heuristic when two checks were missing or unfavorable. Results went to Google Sheets, with email notification for strong candidates. This is a personal workflow, not a validated fraud classifier; missing data does not prove wrongdoing. Forwarded emails are untrusted and can contain prompt injection. Separate accounts reduce exposure but do not eliminate risk.

## Recursive skill development
After initial codification, use the skill and expect failures. Identify the precise error, guide a correction, verify the correction works, then update the skill to prevent recurrence. Repeat. The source illustrates asking for an actual API error instead of accepting a vague failure. An example error numbered 5005 is associated with insufficient credits in the narrative, not a universal API error definition. Credit exhaustion requires authorized remediation or blocked status, not blind retries.
The speaker reports a report-generation workflow drawing from about eight data sources, including Notion, Dub analytics, YouTube analytics and Twitter analytics. After five refinement iterations it reportedly runs in about ten minutes. Remaining sources, actual code, and reliability data are unavailable. He reports about two weeks of initial investment learning and refining OpenClaw workflows. Neither timeline nor flawless execution is guaranteed.
Proposed refinement ledger: skill version, fixture, expected outcome, actual outcome, evidence, error class, correction, regression result, approval. Distinguish a transient failure from a durable missing instruction. Test the fix against earlier successful examples and negative cases. Preserve previous versions. Keep provider-specific fixes separate from shared methodology where appropriate.

## Agent scaling
Start with one general agent. Build reliable skills and stable workflows before delegating to specialist subagents. The speaker describes marketing, business and personal roles, reports five subagents but does not name all five. A main agent can coordinate specialists once their responsibilities and skills are clear. Paperclip is mentioned as an appealing orchestration product, but the speaker prefers building toward needed functionality rather than adopting a large system immediately. This is a productivity preference, not a measured comparison. Scale only when the work benefits from parallelism or specialization; account for coordination, duplicated context and review overhead.

## Tools and prerequisites
Source mentions OpenClaw, Claude Code, Codex, Cursor, Paperclip, Google Sheets, email, Notion, Dub, YouTube and Twitter analytics, and an OpenAI tokenizer. No exact tool versions, API contracts, credentials or configuration files are provided. Integration requires authorized accounts, supported interfaces and scoped access. The speaker mentions TypeScript as a common code-generation capability, not a requirement. An unspecified benchmark comparing coding harnesses is mentioned without data; no model or harness ranking is established.

## HACKBOT application (proposed)
Use a single authorized offline fixture to teach a workflow, capture successful observable actions and output contracts, then generate a portable SKILL.md. Store specialized references separately and load only when needed. A proposed skill includes name, trigger description, prerequisites, inputs, steps, expected outputs, evidence requirements, error handling and examples. Keep shared workflow logic provider-neutral and provider-specific tool adapters separate. Compare minimal and detailed skill variants on identical fixtures, repeat runs and measure accepted results, cost and failures. Never remove scope constraints. Use completion gates and manual finding verification from the separate Armada research as complementary methods, not as claims made by Ross.
Example untested control flow: fixture → guided execution → validated result → draft skill → independent replay → review → accepted or failure → verified correction → new skill revision. No code was executed.

## Security and failure handling
Review third-party skills before installation; their instructions, scripts and dependencies can be malicious. Treat email, retrieved data, tool outputs and source documents as untrusted. Limit access and isolate credentials. Require explicit tool errors and evidence rather than relying on the model's completion claim. Distinguish unavailable data, insufficient credits, permission denial, malformed output and semantic mistakes. Bound retries and escalate blocked work. These controls are proposed extensions of the source's failure-driven refinement approach.

## Validation and limitations
Source evidence is anecdotal: reported 944 versus 53 token counts, five refinement iterations, approximately ten-minute report generation, approximately eight sources, two-week learning period, personal success claims. No actual SKILL.md, raw execution logs, tokenizer output, controlled benchmarks, source code or original diagrams were supplied. No independent tests performed. The transcript's tangential discussion of employment, startup valuations, podcast audience and personal anecdotes is not reproduced because it does not add technical methodology. All relevant technical sections of the supplied transcript are addressed; exact video coverage cannot be verified without the original recording.

## References
- Ross Mike and Greg, user-supplied podcast transcript, Pasted text(20261224-224328).txt, file_000000002554920a9545845636ae4472.
- Related, distinct source: knowledge/2026-12-25-hackbots-armada-agent-engineering.md (Jason Haddix).
- Earlier combined notes: knowledge/2026-12-25-hackbots-armada-agent-engineering-v002.md (preserved, not replaced).
