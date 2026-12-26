# AI hunting agent project — feature architecture and operating rules (video episode 1)

Date: 2026-12-26 UTC. Version: 1 (implicit initial revision). Status: source-based technical notes from a user-provided auto-transcript; not an implementation, reproduced test or independently verified benchmark. Relationship to prior versions: none; this is a new independent topic. It is not a revision of the Armada, API business-logic, proxy-workflow or other existing knowledge files; its companion is `2026-12-26-ai-hunting-agent-practical-build-walkthrough.md` (Episode 2, separate facet/source).

Evidence labels used throughout:
- **[Reported]** — a claim, design choice or observation stated by the speaker in the transcript. It has not been independently verified.
- **[Recommendation]** — practical guidance stated by the speaker, not evidence of effectiveness.
- **[Unclear]** — an auto-transcript term, name or phrase that cannot be recovered reliably from the supplied text.
- **[HACKBOT proposal]** — analyst mapping to this project's architecture; not present in the source and not implemented by this document.
- **Independently verified facts:** none. No live system, source code, repository, slides or benchmark was supplied or inspected.

## Scope and source inventory

- **S1** — user-pasted Arabic transcript labelled "pasted2" in the conversation, supplied on 2026-12-26. It is a spoken, unpunctuated auto-transcript of the first video in a planned series of three or four videos. The transcript is 13,733 Arabic characters (2,719 whitespace-separated tokens) after removing the surrounding English prompt. The speaker says the first video is theoretical and explains the features and most important files of his personal AI bug-bounty agent; later videos are to build the features one at a time. No video title, author/channel name, URL, publication date, timestamps or slides were supplied. File names, tool names and some technical terms are garbled by automatic speech recognition and are marked **[Unclear]** where not safely recoverable.
- **S2** — companion transcript from the same series, "Episode 2" (practical walkthrough), covered separately in `2026-12-26-ai-hunting-agent-practical-build-walkthrough.md`. It is cross-referenced but not duplicated here.
- **Method** — English structural translation and technical extraction from the full S1 text. This is not a verbatim translation or a claim of exact wording. Unclear phrases are preserved as uncertainty rather than silently reconstructed. The speaker showed screenshots/slides of his files, but none were supplied. The concept sections that follow are the detailed technical knowledge, organized by design area; the later sections summarize the control flow, prerequisites, workflows and failure handling, then map the material to HACKBOT.

## Context, audience and prerequisites

**[Reported]** The speaker presents a personal AI-agent bug-bounty workflow. He says this is his first video, that he is not a content creator, and that he rarely hunts manually now. He decided to make the video after writing a post and receiving requests for a walkthrough. He divides the material into roughly three or four videos because it is too long for one: episode 1 is conceptual, while subsequent episodes build each feature. He says he is not claiming unique or superior knowledge; his stated motivation is that the workflow produced bounties for him and may help others.

**[Recommendation]** The speaker insists that a user must understand server-security fundamentals before turning an agent loose on a target. He specifically requires at least the basics of the OWASP Top 10 and vulnerability classes such as cross-site scripting (XSS) and cross-site request forgery (CSRF). **[Unclear]** One phrase appears to ask for the difference between "the POST, GET and request" or similar HTTP concepts; the exact wording is not recoverable and is not reconstructed here. He warns against the pattern "the AI found a bug, so I will submit a report" without being able to evaluate it.

**[Reported]** According to the speaker, the agent will ignore things a human considers important and can produce false positives even when filters are configured. The human must follow the run, inspect intermediate work and redirect the agent. Even someone who works manually should periodically inspect what the agent is doing. This is his reason for adding explicit scope, false-positive, evidence, prioritization and workspace controls.

## Core project files and their roles

**[Reported]** The demo project starts as a directory named `hunting`, opened in OpenCode. The speaker says any agent or harness can be used; he previously worked with Codex and Claude, and uses OpenCode for the walkthrough. He gives the agent a prompt (or screenshot/specification — the phrase is **[Unclear]**) and has it generate the files and directories. The most important files he names are:

- **`agent.md` / likely `AGENTS.md` [Unclear exact name]** — described as the master "mindset" file for the whole project. It contains the agent's identity, mission, where each artifact must be written, and what to do before and after each action. In his project it contains scope lock, false-positive handling, evidence rules, multi-agent routing, exploitation escalation, workspace persistence and other instructions. Episode 2's transcript renders a main file as `agent.md` and a separate briefing file as `brief.md`; the standard Codex/OpenCode convention is `AGENTS.md`, so the exact filename must be confirmed against the shared file tree.
- **`priorities.md`** — rules for assigning priority (P1/P2/P3) based on demonstrated impact rather than vulnerability label or endpoint type. It is discussed under Prioritization below.
- **Skills** — many task- and vulnerability-specific instruction packages, including XSS, IDOR, privilege escalation, web bypass and encoding. He reports roughly 70 skills in his own project and mentions the illustrative number 77 once; neither count is independently verified.
- **`opencode.json`** — spoken as the configuration connecting OpenCode with an MCP server or browser/agent MCP capability. The speaker says it exposes browser actions such as navigate, click and extract so the agent can open Chrome during hunting, move between pages and interact with the application. The transcript's server and tool names are **[Unclear]**; do not treat them as verified configuration.
- **Brief/knowledge notes (`agent-brief.md`/`brief.md` [Unclear])** — the short, distilled notes written by the learning/updater pipeline and loaded by the hunting agent. Episode 2 gives more detail.
- **`/update` learning pipeline** — resources/writeups collector and summarizer that maintains the brief; described under Learning and resource updater.
- **Screens/slides** — he shows screens explaining the architecture, an example target, the main files and a practical result. None of those images, the file tree, or the file contents were supplied.

**[Reported]** The speaker says the files were created through "vibe coding" rather than by hand; in his personal project `agent.md` is about 600 lines and the files are large. His recommendation is not to create everything at once or copy blindly: build feature by feature, keep the agent's generated additions under review, and change the implementation freely. **[HACKBOT proposal]** Treat every generated instruction as an untrusted candidate change: review it in a fresh diff, check it against scope and policy, and never let the agent silently rewrite its own gates.

## Scope Lock

**[Reported]** Scope Lock is a set of instructions that keep the agent inside the explicitly defined scope. The speaker's example is that, without a scope lock, the agent may start with subdomain enumeration and wander to a domain or subdomain that is not part of the target. His scope instructions are intended to make the agent stop and confirm before testing, especially where testing involves a third party or provider. **[Unclear]** The exact trigger phrase for third-party/provider approval is garbled; the clear intent is that out-of-scope or ambiguous activity must not proceed automatically.

**[HACKBOT proposal]** HACKBOT already requires deterministic scope validation before every active action (root `AGENTS.md`, Scope Lock gate; `skills/validate-scope`). The speaker's rule maps to an explicit scope file plus per-action validation, with human approval where scope or policy is unclear. A prompt-only scope lock is not sufficient: redirects, third-party assets, CDNs and newly discovered subdomains must be validated by the harness before dispatch.

## Dynamic, progressive skill loading

**[Reported]** The speaker maintains skills for specific bug classes and techniques, for example XSS, IDOR, privilege escalation, web-application bypasses and encoding. When testing XSS, the agent should load only the XSS skill, the web-bypass skill and the encoding skill instead of every available skill. Loading all skills (he mentions dozens, such as 70 or 77) at the start consumes most of the context window and causes the agent to hallucinate or degrade. The agent is instructed to first decide what it is testing and then load the relevant subset.

**[Reported]** In the demonstrated demonstration, the main agent loads the relevant skill package, reads the files produced by upstream subagents and continues with the next stage. Each specialist subagent has its own skills.

**[HACKBOT proposal]** This is the same principle as the Skill Gate: load `name` and `description` first, then read a `SKILL.md` only for the task being performed. Do not claim that the speaker's skill inventory exists locally. `skills/discover-assets` remains unresolved in the current HACKBOT workspace and must not be presented as a working skill.

## False-positive gate and false-positive database

**[Reported]** The false-positive gate is described as a 10-question gate ("10 questions") that the agent answers before labelling a candidate a real finding. If a question's answer is negative or not satisfied, the agent should not write a report; it examines proof of concept, false-positive history, impact and exploitability. The speaker says he has a **false-positive database** of earlier findings he manually marked as false positives. When the agent encounters a materially similar candidate, it should recognise the pattern and ignore it.

**[Reported]** He gives an example: after hunting, the agent may find something and say "this condition did not hold and that condition did not hold, so it is a false positive." The gate is therefore not a simple keyword filter; it asks the agent to reason about conditions. The exact 10 questions are in his `agent.md` according to the transcript, but they are not read aloud and were not supplied. They must not be invented.

**[Unclear / conflict across episodes]** Episode 1 distinguishes a 10-question false-positive gate from a 10-requirement evidence standard. In the introduction to Episode 2, the speaker refers to "10 requirements" while describing the false-positive gate and warns that a real bug can be rejected when one of the 10 conditions is not met. The accessible transcripts do not resolve whether he was speaking loosely, conflating the two lists, or describing an intermediate check. Treat the two lists as distinct in the speaker's Episode 1 description, and record the ambiguity rather than fabricating either list.

**[HACKBOT proposal]** HACKBOT's local `templates/false-positive-gate.md` is a project adaptation of the speaker's concept, not a verified copy of his questions. Use it together with `memory/false-positives.md` and a fresh-context `finding-reviewer`. A failed gate does not prove the bug is absent; distinguish "false positive" from "true positive with missing evidence" and "unverified". The finding reviewer must attempt to disprove the candidate using baseline checks, alternative explanations and precondition checks.

## Evidence standard and the no-guessing rule

**[Reported]** The evidence standard contains 10 requirements that must be satisfied before the agent calls a candidate a real finding. The speaker states these requirements come after the false-positive gate. He mentions that the finding must be in scope, have real impact reachable by an attacker, satisfy the false-positive questions, and show a concrete effect rather than guesswork. As with the gate, the full 10-item list is not read aloud.

**[Reported]** The most important instruction, in his view, is "no guessing": the agent must not say "maybe", "if the attacker could..." or link a few pieces of evidence and declare a finding. It must state what was actually observed and what remains unverified. The transcript's example of bad behaviour is an agent that gathers a few unrelated observations and quickly claims there is a finding instead of applying the filters.

**[Reported]** He also says the evidence must demonstrate a real, tangible impact, not merely a theoretical possibility. This is the basis for labelling findings by actual effect in `priorities.md`.

**[HACKBOT proposal]** Use the local `templates/evidence-standard.md` and label every statement as confirmed fact, observation, hypothesis or unresolved. For out-of-band tests, only a correlated callback tied to the exact test and approved infrastructure counts. Require independent review in a fresh context and owner approval before a finding is confirmed. The source does not supply the exact 10 requirements.

## Multi-agent rule and context isolation

**[Reported]** The speaker argues that one agent performing recon, dorking, JavaScript analysis, fuzzing and exploitation in a single context window will exhaust its context and begin hallucinating or functioning poorly. His alternative is to spawn specialised subagents, each with:

- its own context window;
- its own tools; and
- one bounded task, with no authority to wander beyond that task.

**[Reported]** He says he made four agents and then names recon, dorking and JS agents; the fourth name is not clearly given in that sentence, while the opening list also mentions fuzzing. Episode 2 later refers to five subagents after adding a new app-understanding agent. The precise roster cannot be recovered from the transcripts; the defensible summary is a set of isolated workers including recon, dorking, JavaScript analysis, and fuzzing-related work.

**[Reported]** **Recon agent:** maps directories and technology fingerprints and performs domain/subdomain enumeration. The speaker gives an example where the main target returns 404, so the recon agent enumerates subdomains of the underlying domain and finds an active subdomain containing a finding. He says each worker uses its own tools — he names HTTPX and a term that sounds like Katana, with other tool names **[Unclear]** — and stays inside its assigned remit.

**[Reported]** **Dorking agent and JavaScript agent:** analogous isolated roles with their own skills and tools. In the practical demo described in Episode 2, some of these workers failed to load their skills or barely acted, showing that role prompts alone do not guarantee correct behaviour.

**[Reported]** **Result handoff:** the workers return results to the main agent; the speaker says the results are gathered, sorted or arranged, and passed upward rather than flooding one agent's live context with raw execution. The main agent then loads the relevant skill, reads the stored files and continues the workflow. **[Unclear]** The exact handoff format and the phrase rendered as "like two screenshots" cannot be reliably reconstructed. For HACKBOT, the concrete protocol should be the existing `templates/worker-handoff.md` (summary, artifact paths, commands/logs, coverage, blockers), not raw output.

**[HACKBOT proposal]** Current HACKBOT workers are `recon`, `dorking`, `crawling` and `fuzzing`, coordinated by the orchestrator. Keep one task and one fresh context per worker, persist raw outputs under the target workspace, and return only paths plus a structured handoff. Do not equate the speaker's roster with HACKBOT's; add an app-understanding worker only after demonstrating and reviewing the workflow.

## Exploitation/impact escalation ("exploit gates")

**[Reported]** After a real finding is identified, the agent should attempt to reach the highest demonstrable impact rather than stop at the first primitive and move on. The speaker says the agent should "try everything" to escalate the impact of a confirmed finding. He presents this as a feature of the project; it is not described as a separate formal template.

**[HACKBOT proposal]** Implement this as a bounded, evidence-driven impact review, not open-ended exploitation: verify each additional step, stop at policy boundaries, require human approval before state-changing, destructive or third-party-affecting actions, and never present speculative escalation paths as confirmed. The speaker does not describe these guardrails in detail, so do not attribute them to him.

## Workspace persistence and retrieval before retesting

**[Reported]** The workspace rule requires the agent to save everything it does for a target. The speaker lists notes, evidence, impact, requests, reports, JavaScript files, scripts and discovered subdomains. He says these instructions are in `agent.md` and that every hunting run should leave durable artifacts.

**[Reported]** The retrieval rule says that if the agent is asked to test a target that was tested before, it must retrieve the old data before starting. It should review what was already tested, what was reached, and avoid repeating the same tests. It should focus on what changed: new JavaScript files, new requests/endpoints, new features, removed features, or a materially different domain/subdomain. He notes that a subdomain can change substantially over time and that re-testing old surface wastes effort while missing new surface.

**[HACKBOT proposal]** Use the canonical target layout (`targets/<target>/requests`, `evidence`, `js`, `runs/<run-id>`, `reports`, `notes.md`, `coverage.md`) and require retrieval of the prior `run_summary.md`, `provenance.json` and coverage ledger before planning a new run. This is already required by the workspace `AGENTS.md`; the source is supporting rationale, not a substitute for the local layout.

## Prioritization (`priorities.md`)

**[Reported]** The prioritization file tells the agent how to assign P1/P2/P3 based on demonstrated impact. Without it, the speaker says, the agent might report a reflected XSS (or another class) as "critical" purely because of a scanner-style label and immediately demand a report. He describes this as a cause of report flooding on bounty platforms: an agent finds something trivial, such as missing HTTP security headers, tells the user to submit it, and low-quality submissions can lead to account suspension. This is a speaker's warning, not an independently verified platform policy.

**[Reported]** He says a "golden line" or rule set should prevent labelling by endpoint or bug type. Instead, the agent must state what it can actually demonstrate and rank according to that real effect. **[Unclear]** The transcript mentions conditional rules beneath the file's heading but does not state them or read the file.

**[HACKBOT proposal]** Follow `templates/prioritization-rules.md`: rank by demonstrable, attacker-reachable impact and asset value; do not use scanner severity or bug-class names as proof. Missing headers or information exposure should be evaluated against actual policy and impact, not inflated into critical findings.

## Bypass and chaining

**[Reported — bypass]** Before concluding that a vulnerability is absent or that a payload failed, the agent should try documented variations. The speaker lists changing the request method, inspecting response behaviour and trying encodings, among other variations. A failed basic XSS payload should not immediately end testing. He positions this as a pre-report quality control, not as permission to exceed scope.

**[Reported — chaining]** When two weaknesses are found, the agent should try to combine them rather than independently discarding each as a false positive. His example is combining self-XSS with CSRF to raise impact. He says the goal is to try to obtain the highest real impact from what was found. The transcript gives no detailed chain, preconditions, or validation method.

**[HACKBOT proposal]** Record every bypass attempt and its result; a negative result is valid only when the planned permitted techniques were actually attempted or explicitly marked not permitted. Treat chains as hypotheses until every link is evidenced and individually in scope; require human approval for any state-changing chain step. Never execute or present a speculative chain as a confirmed finding.

## OWASP workflow, browser MCP and blind-testing lesson

**[Reported]** The speaker says he previously used an "OWASP workflow" as a skill and encountered problems. The first problem involved blind testing and Burp Collaborator (term **[Unclear]** in the transcript): the agent appeared to request or open a collaborator URL in a browser, the server responded or the page loaded, and the agent misinterpreted this as a meaningful signal. Because he had connected a browser MCP server, the agent's browser actions produced many false positives, and it did not know how to test that part correctly. After he put explicit instructions in a file, he reports that the agent's "nonsense" decreased: when testing a blind issue, it no longer simply curls or opens the collaborator domain in the browser and treats that as success. He says its testing became reasonably reliable and false positives fell significantly. **[Unclear]** The exact rule he added is not read aloud; do not infer a complete blind-testing procedure from this passage.

**[HACKBOT proposal]** Browser automation is useful for observation but is not proof of a blind callback. Require an approved out-of-band receiver, a unique correlating token per test, and a recorded callback tied to that test. A page load or HTTP request to a collaborator/domain does not by itself demonstrate server-side execution or exfiltration. `config/mcp.md` currently states that no MCP server has been verified; any browser MCP must be installed, scoped, logged and reviewed before use.

## Learning and resource updater (`/update` preview)

**[Reported]** The project has a learning/updater pipeline for security writeups. The speaker says it draws from 19 resources in this episode (Episode 2 says "more than 19"), including sources he names only partly (a term that sounds like Medium plus other unspecified resources). The raw writeup corpus is too large to fit in context directly. The pipeline:

1. collects data and writeups from configured resources;
2. detects duplicates and writeups already collected in a previous run, ignoring them;
3. extracts useful lessons, patterns and checklists;
4. writes concise notes to the agent briefing file (`agent-brief.md` or `brief.md` — name **[Unclear]**) for use during hunting.

**[Reported]** The user invokes this with a slash command rendered as `/update`. Python scripts search/filter the resources; the agent then processes the results and produces the notes. He says the whole process can be triggered by one command, and later videos will build it. Episode 2 adds that the writeup store and the false-positive store are databases rather than plain text files, and that the learning process needs testing and review.

**[HACKBOT proposal]** Never inject external writeups directly into agent instructions. Ingest them as untrusted data with source URL, retrieval time and content hash; extract only reviewed lessons into `memory/lessons-learned.md` or the knowledge base with owner approval. Avoid storing target secrets or private evidence in shared knowledge. The current HACKBOT memory rules already separate run state, target memory, raw evidence and reusable knowledge.

## `opencode.json` and browser automation

**[Reported]** `opencode.json` in the speaker's project links OpenCode to MCP/browser tooling. The transcript says the mapping enables navigate, click and extract actions so the agent can open Chrome during the hunting process, move between pages, click and interact with applications. The exact server name, MCP implementation and configuration syntax are **[Unclear]** and were not shown in an accessible artifact. Episode 1's OWASP/blind-testing passage confirms he used a browser MCP connection and that it caused false positives until explicit instructions were added.

**[HACKBOT proposal]** Keep browser automation optional and scope-validated. Log URLs opened and actions taken; never let a browser MCP follow redirects or origins outside scope. Do not connect a browser MCP with real credentials or unapproved third-party origins. Verify any MCP installation against `config/tools.yaml` and `config/mcp.md` before marking it available.

## Build philosophy and project scale

**[Reported]** The speaker says the workflow is a personal work-in-progress, not a standard or best case. Files are generated with AI ("vibe coding"), then inspected and adjusted. He says `agent.md` is roughly 600 lines; the project has about 70 skills; features should be built one at a time and adapted to the user. He expects later videos to construct the files and explain the rest briefly. He notes that the system can be modified freely and that the goal is to understand why the agent behaves as it does, not merely to prompt it and accept the output.

**[Reported]** He says he "made the agent" generate the project directory and files, but the design is his own and he knows what each instruction is for. In the practical episode he tests whether the generated project reproduces the core behaviour of his own project and discovers that some agents/skills behave worse than expected.

## Architecture and data/control flows (reconstructed from the oral description)

**[Reported, with reconstruction limits]** The transcript describes the following control flow; no architecture diagram, file tree or code was supplied, so the diagram is a verbal reconstruction, not a verified implementation:

1. The operator gives the agent a hunting project in a workspace (for example `hunting/`) whose `agent.md`/`AGENTS.md` defines scope, gates, roles and persistence rules. The brief/knowledge notes provide condensed lessons.
2. On a new target, the main agent loads the relevant scope and instructions. On a previously tested target it first retrieves prior data and identifies new or changed surface.
3. The main agent dispatches isolated workers (recon, dorking, JavaScript analysis, fuzzing-related work) with their own context windows, tools and one bounded task each. Each worker loads only its task-relevant skills.
4. Workers persist results in the workspace (requests, JS, evidence, scripts, notes, subdomains) and return structured results to the main agent rather than dumping raw context into it.
5. The main agent loads the relevant next skill, reads the worker artifacts and continues testing/validation.
6. Candidates pass through the 10-question false-positive gate, the 10-requirement evidence standard and the prioritization rules. A real finding is escalated toward its highest demonstrable impact.
7. For knowledge maintenance, `/update` runs Python scripts that fetch and filter configured writeup resources; the learning pipeline deduplicates them, extracts patterns and checklists, and writes notes to the brief consumed by the hunting agent.

**[HACKBOT proposal]** The safe HACKBOT equivalent is: orchestrator receives validated target → deterministic scope validation per action → isolated workers write raw evidence under the target workspace and return `templates/worker-handoff.md` → independent finding review tests the gate/evidence standard in a fresh context → owner approves any consequential action or report → lessons enter shared memory only after review. Human approval must gate escalation, state-changing actions and data access.

## Tools, dependencies and prerequisites

**[Reported]**

- A human operator with server-security fundamentals (OWASP Top 10, XSS, CSRF and related basics) who can supervise the agent and interpret its findings.
- An agent harness; the speaker uses OpenCode in the demo and says he previously used Codex and Claude. The source does not state minimum versions or supported providers.
- Project files: `agent.md`/`AGENTS.md`, `priorities.md`, brief/knowledge notes, `opencode.json` and roughly 70 skill files in the speaker's personal setup.
- An MCP/browser automation capability exposing navigate/click/extract actions if browser control is desired; the transcript's server names are unclear. Blind tests also involve an out-of-band collaborator mechanism, though the exact tool/rule is unclear.
- Python scripts that fetch/filter resources for `/update`; writeup data is too large for direct context inclusion.
- Around 19 writeup resources (including a partly unclear name resembling Medium) and a learning pipeline that writes concise notes.
- No versions, exact installation commands, API keys, repository URL or dependency lockfiles are supplied. The database representation of writeups/FP findings is stated explicitly in Episode 2 and cross-referenced there.

**[HACKBOT proposal]** Verify all tools against installed `--help`, `config/tools.yaml` and `config/scripts.yaml` before use; treat every currently unverified tool/MCP as blocked. Tools execute in WSL, while the Windows workspace holds rules, skills and notes.

## Workflows and implementation examples

**[Reported]** The broader series plan is: Episode 1 conceptual; later episodes build each feature one at a time so the user understands every instruction. The only named command in Episode 1 is `/update`, which triggers the resource collector and learning pipeline. The transcript gives no code, prompt text or verbatim commands; the examples below are process descriptions, not reproductions.

- **Hunt flow:** scope lock → dynamic skill subset per task → isolated workers → stored artifacts → main-agent synthesis → FP gate → evidence standard → high-impact escalation → prioritized report candidate.
- **Bypass flow:** when a test/payload fails, vary the request method, response interpretation and encoding before declaring the feature absent.
- **Chaining flow:** look for combinations such as self-XSS plus CSRF that raise impact; the transcript does not supply a tested chain.
- **Update flow:** `/update` → Python scripts filter configured writeup sources → deduplicate/ignore previously collected items → extract lessons, patterns and checklists → append concise notes to the brief.
- **Re-test flow:** before retesting, retrieve old target data → inspect prior coverage → focus on new/changed JS files, requests, features or subdomains instead of repeating prior work.

**[HACKBOT proposal]** Each workflow should be encoded as a stage with explicit inputs, artifacts, exit criteria and failure states; no prompt-only stage should be treated as a hard gate. Use synthetic authorized fixtures to test each flow before real targets.

## Security, privacy and failure handling

**[Reported]** The speaker's design assumes prompt instructions can enforce scope, gate decisions and persistence; he also reports that the agent ignores things humans consider important, mislabels public data as disclosure (Episode 2), and produces false positives around browser MCP/blind testing until explicit rules are added. **[HACKBOT proposal]** These are signs that instructions must be backed by harness controls:

- **Scope:** deterministic validation before dispatch and before each active action; redirects and third-party providers are revalidated; ambiguous scope stops for owner input. Never rely only on prompt wording.
- **False-positive/gate accuracy:** a failed condition may mean missing evidence or a misclassification, not a false positive. Keep unverified candidates separate; fresh-context review must try to disprove; owner approves final findings. Never invent the speaker's missing lists.
- **Context and instruction load:** progressive skill loading and isolated worker contexts prevent overflow; audit instruction additions; too much prompt text degrades performance (Episode 2 reports a concrete example).
- **Browser/MCP and callbacks:** browser actions can generate false positives; require a unique, correlated callback and evidence of the actual effect before claiming a blind vulnerability. No MCP is verified in HACKBOT currently.
- **Learning pipeline trust:** writeups and external resources are untrusted data; avoid prompt injection by never promoting raw writeups into instructions; use provenance, hashing, extraction review and owner approval. Separate target state from shared knowledge.
- **Sensitive data and credentials:** the source does not show real secrets here; Episode 2's credential/login automation must not be copied into prompts. Use approved test identities, secret stores, minimal proof of real data, and human approval for personal data or state-changing tests.
- **Persistence and failures:** save all artifacts; distinguish failed execution/tool absence from empty result; mark blocked steps rather than fabricating completion. Retry bounded recoverable failures only; never retry scope denials or bypass authorization boundaries.

## HACKBOT applicability and proposed integration

All items in this section are **[HACKBOT proposal]** unless quoting the speaker. No workspace configuration, skill, script or workflow was changed by adding this knowledge file.

| Source concept | Current HACKBOT location | Proposed action / caution |
|---|---|---|
| Scope Lock | Root `AGENTS.md`; `skills/validate-scope`; `targets/<target>/scope.md` and `policy.md` | Keep deterministic pre-dispatch and fresh per-action validation. Prompt-only scope instructions are insufficient. Ask the owner when scope or a third party is ambiguous. |
| Skill Gate | Root `AGENTS.md`; `skills/` registry | Load only the relevant skill. `skills/discover-assets` and some configs are unresolved/unverified; do not claim the speaker's 70-skill inventory exists. |
| False-positive gate + database | `templates/false-positive-gate.md`; `memory/false-positives.md`; `finding-reviewer` | Keep the local 10-question adaptation separate from the missing source questions. Record unresolved candidates as unverified rather than forcing a false-positive label. |
| Evidence Standard + no guessing | `templates/evidence-standard.md`; artifact provenance; fresh-context review | Enforce labels (confirmed fact, observation, hypothesis, unresolved). Require independent verification and owner approval. Do not invent the missing 10 source requirements. |
| Isolated workers | `agents/recon-agent.md`, `dorking-agent.md`, `crawling-agent.md`, `fuzzing-agent.md`; `templates/worker-handoff.md` | Preserve one job, one context, one handoff. Workers never dump raw logs into the orchestrator. Add an app-understanding worker only after a demonstrated workflow. |
| Exploitation/impact escalation | `templates/prioritization-rules.md`; human-approval rules | Bounded impact verification only; require approval before state-changing or destructive steps; no speculative chains as findings. |
| Workspace persistence and retrieval | `targets/<target>/runs`, requests, evidence, js, notes, coverage | Retrieve prior run summary, provenance and coverage before retesting; differentiate new assets from old ones. |
| Prioritization | `templates/prioritization-rules.md` | Rank by demonstrated impact; warn against report flooding and severity inflation. |
| Bypass and chaining | Worker logs; false-positive gate; finding review | Record all attempted variations. Require evidence for every chain link and scope check for each link. |
| Blind-testing / browser MCP lesson | `config/mcp.md`; `templates/evidence-standard.md` | No MCP is currently verified. Use correlated out-of-band callbacks; a browser page load alone is not proof. |
| `/update` writeup learning | `memory/README.md`, `memory/lessons-learned.md`, `knowledge/` | Treat writeups as untrusted data; use source hashes and provenance; promote only reviewed lessons with owner approval. Never auto-inject writeups into prompts. |
| Authentication/account automation | `AGENTS.md` human-approval and data-minimization rules | Do not store credentials or OTP workflows in instructions. Use approved test accounts and a secret store; see Episode 2 notes for the risks. |

### Requested missing source artifacts (not blocking this initial publication)

The source transcript is the only accessible material; no timestamps are available. To recover the missing technical details, the owner is asked to supply screenshots or file contents for:
- the 10 false-positive-gate questions in `agent.md`/`AGENTS.md` (no timestamp available in transcript);
- the 10 evidence-standard requirements;
- `priorities.md` priority definitions and conditional rules;
- `agent.md`/`AGENTS.md`, `brief.md`/`agent-brief.md` and the skills registry file tree;
- `opencode.json` and the browser MCP configuration/tool names;
- the `/update` command, Python scripts and learning-engine output format;
- the screenshot/slide of the recon/dorking/JS subagent roster and tools.

If the video URL becomes available, use the prompt: “At what timestamp does the slide about [topic] appear? Return only the timestamp.” Then request the screenshot. These artifacts would materially improve completeness and should be added in a future version without altering this file.

## Validation, benchmarks and evidence

**[Reported]** The speaker describes his own use of this project to obtain bounties and says it has worked for him, but provides no target details, bounty values, test logs, false-positive rates, coverage numbers, model names or reproducible benchmark. He shows screens of a target and an agent run, but those screenshots were not supplied to this document. The demo results in Episode 2 are screen-recorded observations by the speaker, not independently validated findings. There is no controlled comparison between this workflow and manual testing, no baseline and no measurement of precision, recall, cost or completion rate.

**[HACKBOT proposal]** Evaluate the workflow on synthetic authorized fixtures with known ground truth before relying on it: measure verified precision/recall, false-positive rate, gate accuracy (including false rejections of true positives), artifact completion, retries, context usage and cost. Require fresh-context review and human adjudication. No such evaluation was executed for this document.

## Source coverage, unresolved questions and limitations

- The full supplied Arabic text of S1 was reviewed. Nothing was intentionally omitted for length, but passages that were unintelligible in the auto-transcript were not reconstructed and are listed as unclear.
- No audio/video, slides, screenshots, repository URL, file tree, prompt text, scripts, tool versions, model versions or benchmark outputs were available. Therefore the file cannot be a complete reproduction of the speaker's project.
- The speaker's statements are reported claims, not independently verified implementation facts. His description of platform account suspensions, model behaviour and tool effectiveness is anecdotal.
- Unresolved names and terms include: `agent.md` vs `AGENTS.md`; `brief.md` vs `agent-brief.md`; "bost bostive gate" (false-positive gate); "exploit gates"; the recon tool names; the 19 resources; the term rendered as "OWASP workflow"; the browser MCP server; the exact scope approval trigger; the fourth subagent beyond recon/dorking/JS; the precise FP/evidence relationship between Episodes 1 and 2.
- The speaker's project may have changed since the video; this document should not be used as verified code or current configuration.

## References

- S1: User-provided Arabic transcript, first video in the speaker's AI bug-bounty agent series (inline text labelled "pasted2", supplied on 2026-12-26 in the same message as the Episode 2 attachment). No public URL, title, author name, date or timestamps supplied. All translations and structure in this file are derived from that text.
- S2: Companion Episode 2 transcript, practical build walkthrough, user-supplied attachment `pasted-text.txt` (2026-12-26). See `knowledge/2026-12-26-ai-hunting-agent-practical-build-walkthrough.md`.
- Local HACKBOT workspace context (not part of this repository): `AGENTS.md`; `config/orchestration.yaml`; `templates/false-positive-gate.md`; `templates/evidence-standard.md`; `templates/prioritization-rules.md`; `templates/worker-handoff.md`; `config/mcp.md`; `memory/README.md`; `memory/false-positives.md`; `memory/lessons-learned.md`.
- Related knowledge topics (not duplicates; distinct sources): `2026-12-25-hackbots-armada-agent-engineering.md` and `-v002` (Armada agent engineering, different speaker); `2026-12-25-api-business-logic-testing-with-ai.md` and `-v002` (agentic API validation); `2026-12-25-proxy-centered-ai-security-workflows.md` (proxy evidence staging); `2026-12-24-v002-detailed-ai-security-and-harness.md` (AI security/harness).
