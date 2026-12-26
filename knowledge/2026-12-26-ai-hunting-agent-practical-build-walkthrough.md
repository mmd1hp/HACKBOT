# AI hunting agent project — practical build, commands and operating walkthrough (video episode 2)

Date: 2026-12-26 UTC. Version: 1 (implicit initial revision). Status: source-based technical notes from a user-provided auto-transcript; not an implementation, reproduced test or independently verified benchmark. Relationship to prior versions: none; this is a new independent topic. It is not a revision of Episode 1's feature-architecture file or of existing HACKBOT knowledge; its companion is `2026-12-26-ai-hunting-agent-feature-architecture.md` (Episode 1, conceptual source).

Evidence labels used throughout:
- **[Reported]** — a claim, design choice or observation stated by the speaker in the transcript. It has not been independently verified.
- **[Recommendation]** — practical guidance stated by the speaker, not evidence of effectiveness.
- **[Unclear]** — an auto-transcript term, name or phrase that cannot be recovered reliably from the supplied text.
- **[HACKBOT proposal]** — analyst mapping to this project's architecture; not present in the source and not implemented by this document.
- **Independently verified facts:** none. No video, audio, slides, repository, source code, file tree, command definitions, screenshots or benchmark data were supplied or inspected.

## Scope and source inventory

- **S2** — user-provided Arabic attachment named `pasted-text.txt`, supplied 2026-12-26 (T3 context file `file_5c6f0eaf-26f1-4a7d-957a-707ca9bef1d5`; attachment size 38,723 bytes; 21,526 Arabic characters and 4,287 whitespace-separated tokens). It is the second video in the same series as S1: the practical walkthrough for creating the files and instructions described in Episode 1. The speaker says he re-recorded audio and changed the background compared with Episode 1. No video title, author/channel name, URL, publication date, timestamps or slides were supplied. The text is an unpunctuated automatic transcript, so model names, file names, tool names and even some numbers are garbled and are marked **[Unclear]** where not safely recoverable.
- **S1** — Episode 1 (theoretical feature overview), covered separately in `knowledge/2026-12-26-ai-hunting-agent-feature-architecture.md`. This document assumes the reader has read S1; it focuses on practical construction, commands, files, tests and observed failures, and avoids repeating S1's full feature definitions.
- **Method** — English structural translation and technical extraction from the complete S2 text. It is not a verbatim transcript. No screenshots or source files shown in the video were accessible. Where the speaker refers to hotkeys, screen edits, cut edits or files being displayed, only the narrated content is represented here. The concept sections below form the detailed technical knowledge; later sections reconstruct the control flow, prerequisites, workflows, failure handling, validation and HACKBOT mapping.

## Purpose, warnings and prerequisites

**[Reported]** This episode is the practical part of the series. The speaker says he put all the prompts and the `file tree map` on GitHub, but warns viewers not to download the file tree and immediately try to hunt with it, because it will not deliver the expected result for multiple reasons explained during the episode. He also insists that the viewer understand what the agent is doing instead of simply waiting for it to finish and reading the final output. His stated reason is that the false-positive gate and the evidence standard contain requirements the operator must understand in order to judge whether the agent's classification makes sense.

**[Reported]** He gives a concrete warning about gate errors. If a finding is not a false positive but one of the 10 conditions in the gate is not met, the agent may report "this condition was not met and that condition was not met, therefore this is a false positive." In other words, the gate can misclassify a true positive as a false positive when evidence or a requirement is missing. If the operator does not understand the requirements and does not audit the work, they will not understand the result the agent returns and may miss valid findings. **[Unclear / cross-episode conflict]** Episode 1 calls the false-positive gate a 10-question gate and the evidence standard a 10-requirement check. Episode 2's introduction says "10 requirements" while discussing the false-positive gate. The two lists cannot be reconstructed from the supplied transcripts; see S1 for the conflict note. For HACKBOT, an unmet condition is an incomplete/unverified candidate until separate review proves a false positive or a non-issue.

**[Recommendation]** The speaker says the project is not a standard and not necessarily the best case for hunting; it is a personal experiment. He encourages each user to start from the ideas, modify them, add their own tricks and test what works. He says the base project contains most of his ideas and features, but it is only a starting point and will not initially perform like his own system without evolution.

## Model-selection and model-behaviour asides (reported, unverified)

**[Reported]** The speaker mentions several model observations while building. The names are severely garbled by speech recognition and must not be turned into vendor or version claims:

- He says the project version he recreated with **DeepSeek version 4** (transcription: "DeepSeek version 4") is the one he intends to upload to GitHub. He describes this model as having the fewest restrictions among those he tested.
- He reports an anecdote while testing models on a bug whose objective was retrieval of personal data. According to him, one model variant refused and said it could not retrieve personal data; he switched to another (DeepSeek) and told it to continue from that point, after which it retrieved the data. The specific model names, target and data are not given and the account is unverified. **[HACKBOT safety interpretation]** Model refusals vary and cannot be relied on as a security boundary. A model overriding its own stated refusal is not evidence that an action is authorized or safe. HACKBOT must enforce authorization, scope, data minimization, human approval and provider policy outside the model; it must not reproduce this anecdote as a technique for bypassing refusals or accessing real personal data. Where a model refuses for safety reasons, stop and escalate rather than switching models to obtain compliance.
- He mentions a model that is good at coding but less suitable for hunting (transcription resembles "Muses"), another option that he considers better for hunting despite having some restrictions, and a model with a large cost/quota profile. The exact names are **[Unclear]**. He also names a demo model variant rendered approximately as "Mays Bark 1.3 degraded" (or similar) whose identity and purpose are **[Unclear]**. None of these model opinions is supported by a benchmark in the transcript.

## Build workflow: from prompt to reviewed files

**[Reported]** The practical workflow begins from a prompt referred to as `hunter-project.md` **[Unclear]**. Giving that prompt to the agent makes it create the file tree and files. He says the input for Episode 2 is not a standard or best-case template; it is a base project generated with a coding agent and then reviewed.

**[Reported]** He does not hand-type 500 or 800 lines or add features manually. He uses "vibe coding" to generate the instructions, then reviews the result line by line because:

- the agent sometimes inserts its own instructions or opinions;
- it can forget to add requested items;
- it can add too much (bloat);
- when working on security tasks it often inserts additional restrictions on its own;
- therefore the operator must check what the agent wrote instead of accepting the first draft.

**[Reported]** He prepared prompts and tested the process before recording. He says the complete project was developed over roughly four to six months, with features, skills and instructions changing almost daily. He explicitly says a half-hour video cannot reproduce the same effectiveness as that accumulated work; the shared project is a foundation and a starting point. The workflow is fundamentally trial-and-error: if something works, keep it; if it fails, change it, test another approach, modify skills, and add knowledge. Some knowledge is added manually rather than generated by the AI. He says viewers should compare three versions: his earlier project before the video, the version generated during the episode, and the state after review/fixes.

**[Reported]** He says the complete project and prompts are shared on GitHub, but the transcript does not contain the repository URL or file tree. The walkthrough shows screen recordings of the agent creating files and of directory/file edits; those screens are not available as artifacts here. The agent's auto-created instructions are present after generation but the speaker treats them as drafts to be rewritten or reviewed.

## Main files and OpenCode customization

**[Reported]** The first generated instruction file in the demo is `agent.md` **[Unclear exact name; likely rendered from `AGENTS.md`]**, described in S1 as the master/mindset file. In this episode the speaker opens it and says the feature descriptions from S1 are being added there. After generation he asks the viewer to skim the file and understand what the agent wrote; he does not read every line on camera.

**[Reported]** OpenCode has commands that the speaker customizes for his workflow. He compares OpenCode's built-in commands to some other tool's "connect" commands, but the comparison is **[Unclear]**. His custom commands package whole workflows so the user does not have to instruct the agent step by step. The following command names are spoken clearly enough to record, although their exact definitions and argument syntax were not supplied:

- **`/hunt`** — the main hunting command. It loads all required instruction files first: `agent.md`, then `brief.md` (probably the brief/knowledge file; the transcript also uses a name resembling `agent-brief.md`), then the knowledge base, followed by the numbered process (the speaker says "1, 2, 3, do such-and-such"). The user does not need to tell the agent to load each file or skill individually; the command starts the full process and accepts a target argument (illustrated with a generic target such as `example.com`). The command then runs the complete hunting workflow.
- **`/recon`** — reconnaissance-only mode. It loads all reconnaissance-related features and skills for the supplied target and runs recon without performing the full hunt.
- **`/report`** — report generation for a chosen finding (for example the last bug found). The command contains report instructions modeled on the report format of the speaker's bounty platform. The transcript's phonetic rendering resembles **Bugcrowd** ("Back Crowd"/"Bugcrowd") and the speaker says most of his work is there, but the exact platform name is **[Unclear]**.
- **`/update`** — knowledge-base update. It fetches writeup resources and runs the entire learning-engine pipeline with one command, without the user manually telling it to load each source or step.
- **Additional commands** — the speaker says he will add whatever commands/instructions he wants; the agent then executes the workflow encoded in the command's instruction file.

**[Reported]** The `/hunt` command was initially not good enough. The agent did not implement or follow the process well, so the speaker gave it a prompt to fix the command and add all instructions from his own personal workflow. He then reviewed the resulting files. This illustrates that generated commands are drafts requiring iteration.

**[HACKBOT proposal]** HACKBOT currently stores reusable prompts in `prompts.md` and does not claim these slash commands exist. Adding OpenCode/Codex commands for `/hunt`, `/recon`, `/report` or `/update` would change shared configuration and requires owner approval. Any such command must load the gate files and scope policy before target work, validate scope deterministically, and keep destructive or submission actions behind human approval. Do not copy the speaker's command definitions because they were not supplied.

## Login/account automation and credential handling — cautionary notes

**[Reported]** The speaker describes an authentication bottleneck during hunts. Initially, every time he started a hunt on a target, the agent needed to log in to a Gmail account and then to an account on the bounty platform (transcription ambiguous; likely a platform account). It repeatedly requested one-time passwords (OTPs) from him, which annoyed him. To reduce the friction he created a skill containing a step-by-step login process and stored it in a Markdown file (referred to as `login.md`). When the hunt starts, the first action is to log in through that process. For targets he works on frequently, he says he leaves the test email and password in the command so the agent can log in immediately instead of asking him to create an account every time. If no account exists for a target, the instructions can first register one using the email account; he says this lets the agent test account-related behavior such as password reset if needed. **[Reported]** He also says the login file is new and was not included in the shared prompt/file tree map because he added it a few days earlier; he plans to have the agent add the login instructions to `login.md` or to whichever email service the user prefers (Gmail, temp mail, etc.).

**[HACKBOT safety analysis — mandatory divergence from the source]** The transcript's workflow of embedding test credentials, automating Gmail/platform login and handling OTPs is documented here as a source claim only. It is **not** an approved HACKBOT procedure. HACKBOT must not:

- place passwords, cookies, tokens, OTPs or recovery codes in shared prompts, Markdown instructions, chat, reports, memory or the public knowledge repository;
- automate email or bounty-platform login without explicit owner authorization and provider terms compliance;
- create third-party accounts or test password-reset flows (state-changing, third-party-affecting actions) without human approval;
- use real personal email or real third-party data where an approved test identity would suffice.

Use a secret manager or harness-provided secret input, dedicated authorized test accounts, least-privilege scopes, explicit human approval for registration/password-reset tests and an audit trail. If a login flow cannot be performed safely, mark that test `BLOCKED` rather than expanding the agent's authority. No credentials appear in the supplied transcript or in this document.

**[HACKBOT proposal]** `login.md` itself is a useful warning that agent workflows drift toward secrets handling when friction is high. Keep authentication as an out-of-band human/secret-manager step, never as an extra Markdown file. Target-specific test-account metadata belongs only in target state outside shared knowledge and must be redacted before sharing.

## Learning engine, databases and `/update` practical checks

**[Reported]** The learning process is more complex than the other features and takes the most time. The speaker says it will likely need several passes of supervision, because the agent may forget Python files, scripts may break or crash, and the agent may not implement the full pipeline correctly. He says his prompts tried to make the agent verify that all required files are created, and that he tested the process with DeepSeek. According to him, DeepSeek was able to adjust the learning engine partly, but could not configure the learning process very well; he kept correcting prompts to make it check required files. He recommends repeated review and tests.

**[Reported]** The first check after generating the project is to verify that the learning process actually works: it must fetch writeups from the configured resources and save them to a database. The speaker says the writeup store and the false-positive database are **databases**, not plain text files, so the operator must install/initialize the database and requirements. He says he added more than 19 resources for writeup fetching; the viewer can choose different or additional sources. After extraction, the engine derives notes from writeups and writes them to the brief/knowledge notes file used during hunting. The transcript does not give the database engine, schema, table names, SQL, Python script contents or the exact note format.

**[Reported]** In the demo the writeup pipeline ran for a long time. The transcript contains inconsistent counts: one passage appears to report 85 writeups ("or 85 writeups" / "only 85 writeups"), and a later passage says the agent reported finishing the process and finding 157 writeups ("157 writeups or whatever") after encountering and fixing issues. The numbers are garbled and may refer to different runs or different stages. The speaker also mentions an unresolved difficulty involving Medium (perhaps zero writeups from Medium until the process finished) and "two issues it solves." Do not use these as throughput metrics.

**[Reported]** The updater writes its output into notes that the agent consumes during hunting; in Episode 1 he calls these notes the agent brief/knowledge base. He emphasizes that the agent does not reliably update its own instructions after discovering a problem: if the next run has the same failure, the operator must tell the agent to update its instructions, then test again, and sometimes re-send the prompt to make sure nothing was missed or dropped during edits. He compares the process across runs and fixes it step by step.

**[HACKBOT proposal]**
- Keep an explicit state machine for updater runs: fetch → deduplicate (by source URL/content hash) → extract → validate schema → review → append approved lessons. A failed fetch, empty source or malformed extraction is `BLOCKED` or `FAILED`, not success.
- Treat writeups as untrusted external data. They may contain prompt injection, malicious links, fabricated claims or sensitive third-party data. Never paste raw writeups into system instructions; extract structured, attributed, redacted notes and have a reviewer check them.
- Store source provenance (URL, retrieval time, hash) and avoid auto-promoting unverified claims into shared `knowledge/`; owner approval is required for shared knowledge and memory updates. `memory/lessons-learned.md` and `memory/false-positives.md` are the relevant local sinks.
- Keep the false-positive database separate from target evidence and reusable knowledge. Avoid personal data or target-specific secrets in the updater corpus.

## Skills, subagent behaviour and observed demo failures

**[Reported]** The generated project initially contains roughly ten skills, while the speaker's personal project has about 70. He says this gap matters: skills must be added and improved for each vulnerability class and for each worker. His examples include an IDOR skill that he considers far too basic; he adds bypass techniques and tells the agent what to do when it sees an IP address, an endpoint or a parameter, and similar conditions. He says the most important skills are those used by the recon, JavaScript, dorking and fuzzing agents, because each worker has its own skill set.

**[Reported]** He places special emphasis on the JavaScript agent and related skills. In the generated project the JS files/skills are missing; in his own project there are many JavaScript files the agent uses. He says the agent is strongest at reconnaissance — collecting endpoints nobody has tested, performing deep JavaScript analysis and source review — and comparatively weaker at business-logic bugs. His advice is to leverage the agent's strengths (deep JS/source analysis and recon) while continuing to improve logic-testing skills over time. He says the viewer should keep adding their own knowledge and tricks to the skills, not wait for the base project to cover everything.

**[Reported]** More instructions do not automatically improve results. He says he once created about ten processes for the agent to run before hunting; the result was worse because the agent became confused and exhausted its context window. In that run it collected a large number of endpoints during recon and analyzed JavaScript, but then rushed through the hunting phase and lost context. The takeaway he states is that instruction quality and timing of loading matter more than raw quantity; features must be introduced and tested progressively.

**[Reported]** The `/hunt` demo on a deliberately vulnerable web application **[Unclear exact target; the phrase sounds like "vulnerable web application" or a named lab]** exposes several failures in the freshly generated project:

1. The process begins by reading `login.md` (explained above), then starts the workflow and checks for prior data on the target. The speaker says the same overall logic applies as in his personal project: scope, recon and later stages.
2. A new **app/application-understanding agent** is introduced during this demo (see next section).
3. The recon worker reportedly did not load its recon skills and did not use its tools; the dorking worker also did not load its skills; the JS worker did almost nothing and loaded no skills. The speaker tells the viewer to inspect each subagent step by step and explicitly add the relevant skills to each worker's instructions.
4. He says that when the agent finishes and reports results such as "the process completed and found 157 writeups" (or similar), the operator should not accept it at face value. Ask where the writeups went, how the agent is learning from them, how it uses them in hunting, and whether the database/notes actually contain them. Fix any broken link and re-test.
5. He remarks that the demo hunt produced outputs such as SQL injection and RCE **[Reported, unverified]**. No target, request, payload, evidence or reproduction is supplied in the transcript; this is not a validated finding and should not be reported as one.

**[Reported]** His broader point is that even if the operator also hunts manually, they should periodically inspect what the agent is doing and how far it has progressed. The agent ignores items that a human may consider important; the operator must guide it and decide whether to continue, stop, or treat something as a false positive. He describes this as quality over quantity of instructions.

**[HACKBOT proposal]** Explicitly require every worker to record which skill version it loaded and which tools actually ran (command IDs, exit codes, timestamps). A worker that did not load its skill or tools should produce a `BLOCKED` handoff, not a silent empty or fake "complete" result. The current HACKBOT worker handoff already requires commands/logs, coverage and blockers; enforce that in evaluation.

## Application-understanding agent (`app agent`) and the public-data lesson

**[Reported]** In the `hunt` demo the speaker added a new subagent, referred to as the "app agent" (application-understanding agent). Its job is to click through every page and explore the application so it understands what the project is, what service it provides and how the application works. The hope is that this background makes the agent better at judging whether a candidate is a real bug or expected functionality. He says he added it recently and forgot to explain it in Episode 1; it appears in the shared file tree/screens.

**[Reported]** He gives an example from hunting a target the previous day. The agent reported "information disclosure" involving user-related data — the transcript lists items that sound like prices, followers, accounts and user IDs (the list and meaning are **[Unclear]**). The speaker says the information was actually public on the site, normal functionality and not a bug; the agent had not understood the project. After adding the app-understanding agent and rerunning the same target, the agent marked the finding as "public" or expected context instead of treating it as a vulnerability. He considers this a valuable addition.

**[Reported]** He says the app agent can be added to the group of subagents already working; in this episode he refers to "five subagents," whereas Episode 1 described four agents (and clearly named only three). The exact roster and count are unresolved without the file tree. The roles he mentions across both episodes are recon, dorking, JavaScript analysis, fuzzing-related work and the new app-understanding agent (with the generated demo also mentioning login handling as a first step rather than necessarily a subagent).

**[HACKBOT proposal]** This is a useful concept for HACKBOT's `crawling` worker: build an application model (routes, roles, visible features, public vs authenticated data, expected business behaviour) and feed it to finding review so public-by-design data is not mislabelled. It must operate only within scope, avoid clicking destructive/state-changing controls without approval, and store evidence. Do not claim HACKBOT currently has an app-understanding agent; adding one requires a demonstrated synthetic workflow and fresh-context review.

## Tools, databases and environment setup

**[Reported]** The agent can only use tools that are installed and discoverable. The speaker says recon and fuzzing workers need their toolset; he clearly mentions HTTPX and says other recon/fuzzing tools were listed by name, but the automatic transcript garbles most of those names too heavily to map them reliably to products. The instruction files list the required tools, and if a tool is missing the agent will not use it reliably. The viewer must install them on Linux or Windows; if the user does not know how, they can ask the agent to install missing requirements. Recon tools must actually be present before a hunt starts.

**[Reported]** Database-backed stores (writeup store and false-positive database) require setup and requirements beyond installation of Markdown files. The speaker says the version needs to have the database configured; he succeeded in getting writeup fetching working, but the transcript does not document the database type or setup commands. The demo runs on a local environment; the monitoring dashboard mentioned later is also local, not on a VPS.

**[HACKBOT proposal]** Verify every tool against its actual `--help` and configuration before use; `config/tools.yaml` and `config/scripts.yaml` currently mark many tools as unverified or review-before-use. WSL holds the execution environment; the Windows brain holds rules/notes. Do not assume a tool exists because a prompt names it. For a target workspace, database state must be separated from shared knowledge and must not contain secrets or raw personal data in a public repo.

## Monitoring dashboard and change-feed idea

**[Reported]** Near the end the speaker mentions a second feature he posted separately: monitoring for new subdomains, content changes, new URLs and similar changes. He says it can be built with vibe coding and might be covered in another video. He also says he built a local dashboard that monitors around 30 targets (transcript: "about 30 targets") and tracks subdomain monitoring; it is not on a VPS. The dashboard and its screenshots were shown on camera but not supplied.

**[Reported]** He argues that finding a new subdomain nobody has tested, or a major content change/new URL/new endpoint on an existing target, may be even more useful than the app agent. After monitoring more than 30 targets, the raw result volume is too large to inspect manually. He gives a garbled illustrative daily example that sounds like around 5,000 content changes and 200 URLs/subdomains, with many false positives; the exact numbers and units are not reliable. To handle this, he connected the dashboard/change feed to an agent whose name sounds like **Hermes agent** **[Unclear spelling]**, which fetches all content changes, uses regex or scripts, brings back real content changes and sorts/prioritizes the high-value ones. He says he is still tuning this; it is not as good as he wants, and he might make a separate video about the Hermes agent.

**[Reported]** Future video candidates he mentions are: connecting the agent to the dashboard, having it produce/file reports and send output to Discord (wording **[Unclear]**); a video on the monitoring project; or a deeper Hermes-agent video. He says the project part does not necessarily need a dedicated video because it can be built with vibe coding and connected to a dashboard with some time and effort; the features are already explained.

**[HACKBOT proposal]** Treat monitoring as a scope-gated, passive-first capability. A change feed must separate out-of-scope or excluded assets from the validated testing inventory, respect program rules and rate limits, and never auto-test newly observed hosts. Store diffs and provenance locally; let the orchestrator prioritize only validated in-scope changes. No dashboard or monitor exists in the current HACKBOT workspace from this knowledge addition.

## Architecture and data/control flows (reconstructed from the oral description)

**[Reported, reconstructed with limits]** No architecture diagram, file tree or code was supplied. The speaker's description implies four loops:

1. **Build loop:** starting prompt/project specification (`hunter-project.md`) → AI generates instructions, command files, skills and directory tree → operator reviews every file → installs dependencies and configures databases/tools → tests the workflow, fixes failures and compares the old project, generated project and reviewed project.
2. **Knowledge loop:** `/update` → Python scripts fetch configured writeup resources → writeup database → duplicate/previous-content detection → learning engine extracts patterns/checklists → notes are written into the brief/knowledge file consumed by the hunting agent.
3. **Hunt loop:** `/hunt <target>` → load `agent.md`, brief/knowledge and numbered process → login step through `login.md` (risky; see Security section) → prior-target data check → scope → isolated workers (recon, dorking, JavaScript, fuzzing-related), app-understanding agent, etc. → findings returned to the orchestrator → false-positive gate → evidence standard → `/report` for selected findings. `/recon` runs only the reconnaissance slice.
4. **Monitoring loop:** local dashboard monitors about 30 targets → change feed (new subdomains, content changes, new URLs) → an agent with a name resembling "Hermes agent" fetches changes → regex/scripts filter and sort → high-priority list. The speaker says this loop is still being tuned.

**[HACKBOT proposal]** The compliant equivalent replaces the login automation with human-approved test-account/session handling; runs command steps only on scope-validated targets; requires workers to report loaded skills and tool executions; keeps writeups untrusted and DBs separated from shared knowledge; and routes the monitoring feed through deterministic scope filtering and owner review before any active testing.

## Tools, dependencies and prerequisites

**[Reported]**

| Capability | Source-reported requirement | Verification status |
|---|---|---|
| Base harness | OpenCode with custom commands (`/hunt`, `/recon`, `/report`, `/update`); speaker says other agents are usable and mentions prior Codex/Claude use; model names mostly garbled | Command definitions, versions and exact supported clients not supplied |
| Human expertise | Server-security fundamentals from Episode 1, ability to review generated instructions, gates and agent work | A prerequisite/opinion, not measured |
| Build input | Prompt/file-tree base from his GitHub; `hunter-project.md` or similar; repo URL missing | Unverified; Git repository not supplied |
| Learning pipeline | Python scripts; writeup database; duplicate detection; brief notes | Schema, engine and scripts not supplied |
| False-positive store | Database, not plain text | Schema and setup not supplied |
| Recon/fuzzing tools | Installed CLI tools; HTTPX is clearly named, other tool names garbled | Exact inventory/versions not supplied |
| Browser/MCP | Episode 1 describes `opencode.json` connecting a browser MCP with navigate/click/extract; Episode 2 shows browser-driven exploration/app agent | Server, permissions and config not supplied |
| Local monitoring | Local dashboard monitoring around 30 targets and a filtering agent (name sounds like "Hermes agent") | Dashboard, code, data sources and results not supplied |
| Accounts/login | Gmail/platform-style login automation via `login.md`, OTP interaction and test credentials embedded in commands **[Reported but unsafe for HACKBOT]** | Must not be replicated; use approved test accounts and secret management |

**[HACKBOT proposal]** Do not install tools, change commands or configure databases based on this transcript. Verify every dependency in WSL, record exact version/arguments, and require owner approval before modifying shared scripts, skills, configuration or memory. The current HACKBOT workspace has unverified tools and unresolved skills (for example `skills/discover-assets`), so assume nothing is installed until checked.

## Workflows and implementation examples

**[Reported]** The practical setup and operating sequence described by the speaker (no verbatim prompts or code were supplied):

1. Generate the base project from the prompt with a coding model; skim every generated file and understand its content.
2. Review generated instructions and restrictions because the agent may invent, omit or bloat items.
3. Install missing tools and Python dependencies; initialize the writeup database and false-positive database.
4. Test `/update` until it actually fetches writeups, deduplicates them and writes usable notes to the brief; if files or scripts fail, fix the learning engine and re-test.
5. Add the login/setup file (`login.md`) for the account and email provider you use; the speaker says the agent can inspect and add login steps. **[HACKBOT: do not automate credentials/OTP; use approved secret inputs instead.]**
6. Add and tune skills for each worker (especially JavaScript, recon, dorking and fuzzing); the generated project starts with around 10 skills versus roughly 70 in his own project.
7. Run `/hunt` on a deliberately vulnerable web application or authorized test target; inspect each worker's skill loading and tool usage, verify artifacts and query the agent about where writeups went and how they are used.
8. Run `/recon` for reconnaissance-only tasks and `/report` to format a selected candidate for the platform report template.
9. Compare the pre-video version, generated version and reviewed/fixed version; iterate over days/weeks rather than expecting a one-shot result.
10. Optionally operate the local monitoring dashboard and filtered change feed; inspect new subdomains/content changes/endpoints before deciding to test.

**[HACKBOT proposal — untested workflow sketch]** A safe future command sequence for a synthetic fixture would be: load scope/policy and gates → check owner authorization → retrieve prior run state → dispatch one worker per bounded task with its skill manifest recorded → persist raw evidence and handoffs → run independent finding review → ask the owner before any active escalation or report action → record lessons only after review. This sketch is not implemented and must not be run against a live target without authorization.

## Security, privacy and failure handling

**[Reported]** The source contains several failure modes and risky practices:

- **Credential/login automation:** storing test credentials in commands, automating email/platform login and handling OTPs; if copied blindly, this leaks secrets into prompts/logs and may violate third-party terms. **[HACKBOT]** Never store credentials, cookies, OTPs or tokens in instructions, chat, logs, memory or knowledge. Use a secret store, approved test identities, explicit approval for account registration/password-reset and minimal data access.
- **Model refusals:** the speaker reports switching models to continue a task after a refusal. **[HACKBOT]** Model refusals are not permission and are not a boundary to bypass; scope/policy/authorization must be enforced by the harness, and refusals for sensitive data or unauthorized actions trigger escalation, not model shopping.
- **Gate false rejection:** the source explicitly warns that a missing condition can cause a true positive to be labelled a false positive. **[HACKBOT]** Separate "unverified/incomplete" from "false positive"; require fresh-context review; never let one gate condition override missing-evidence status without stronger proof.
- **Worker skill/tool failure:** in the demo, recon, dorking and JavaScript workers failed to load skills or perform expected work. **[HACKBOT]** Require per-worker declarations of loaded skills, commands run, exit codes and artifacts; missing tools/skills = `BLOCKED`, not `COMPLETE`.
- **Generated-instruction drift:** AI adds, forgets or bloats instructions and scripts; Python files may be omitted or scripts crash. **[HACKBOT]** Review all generated edits in a fresh diff; version control changes; test on fixtures; never let the agent silently edit shared rules without approval.
- **Context overload:** too many preloaded instructions caused recon and JavaScript work to consume context, after which the hunt was rushed. **[HACKBOT]** Load skills progressively; enforce context budgets; isolate workers; persist intermediate data.
- **Untrusted learning corpus:** external writeups may contain malicious instructions or false claims. **[HACKBOT]** Treat writeups as untrusted data, not instructions; sanitize, deduplicate with provenance/hashes, review extracted notes, and keep target/private data out of shared memory.
- **Monitoring noise and scope:** the monitor produces high volume with many false positives. **[HACKBOT]** Filter deterministically, validate scope before any active test, never test newly discovered hosts automatically, and keep dashboards local/access-controlled.
- **Unverified findings:** the demo's reported SQLi/RCE and writeup counts are unverified anecdotes. **[HACKBOT]** No finding exists until the evidence standard, fresh-context review and owner approval pass; record the missing artifacts instead of reporting.

## HACKBOT applicability and proposed integration

All items below are **[HACKBOT proposal]**; none was implemented in the knowledge repository by this addition.

- **Commands and workflow packaging.** Encode `/hunt`, `/recon`, `/report` and `/update` as future harness commands only after owner approval and after testing on synthetic fixtures. Each command must load scope/policy and gate instructions explicitly, validate scope per action, accept a target from the validated inventory, and refuse unverified/out-of-scope targets. Do not encode the speaker's unshared command contents.
- **Instruction generation/review.** If using an AI to generate or modify agents/skills/scripts, review every generated file in a fresh diff. The repository rule already prohibits modifying shared configuration/scripts/skills without owner approval. Auto-generated restrictions, missing files and bloat must be manually checked.
- **Credentials and login.** Do not create `login.md` with secrets or automate Gmail/platform OTP handling. Use owner-approved secret delivery, dedicated test accounts and human approval for registration/password-reset/session actions. Redact all auth material from logs and reports.
- **Worker skills and telemetry.** Require each worker to declare loaded skills and executed tools; make missed skills/tools visible as failures or blockers. Evaluate worker context usage and handoff completeness. Maintain skills separately, versioned and reviewed; avoid loading all skills at once.
- **App-understanding stage.** Add a bounded application-model step to the crawling worker's responsibilities (or a future worker) only when scope policy permits interaction. It must not submit forms, change state, trigger payments or access sensitive data without approval.
- **Learning engine.** Replace any automatic writeup ingestion with a reviewed, provenance-preserving pipeline; validate with negative fixtures (prompt injection, fabricated findings, duplicates, leaked secrets) and require approval before shared knowledge updates. Separate target state from shared knowledge.
- **Monitoring.** Build a passive change monitor only within authorized scope; prioritize deterministic diffing and human review before active testing. Never feed raw change feeds directly to an autonomous hunter without scope validation.
- **Evaluation.** Test the full pipeline on authorized synthetic vulnerable apps and known ground truth. Measure artifact completeness, gate false-rejection rate, precision/recall, worker skill/tool loading, context loss, retries, cost and unsafe-action rate. Do not rely on the speaker's run counts or demo findings.

## Validation, benchmarks and evidence

**[Reported]** The only evidence is the speaker's screen-recorded demonstration and his personal testimony. He says he tested the process before recording and used DeepSeek to recreate and test it; he also says the generated project's workers failed to load skills and the learning engine needed multiple tweaks. He reports the demo hunt produced example vulnerabilities (SQL injection and RCE) and inconsistent writeup counts (85 and 157), but no target details, requests, outputs, database contents, code, timestamps or independent validation were supplied. The transcript is not a controlled benchmark: model names are partly unintelligible, versions are absent, baselines are absent, and there is no measure of false-positive rate, recall, cost, runtime, or reproducibility.

**[HACKBOT proposal]** Before adopting any feature, run bounded synthetic-fixture evaluations with fresh contexts and independent review. Compare baseline, generated project and reviewed project; hold model, budget and scope constant where practical; record all failures and blocked tasks. No evaluation was executed for this document.

## Source coverage, unresolved questions and limitations

- The full supplied S2 text (21,526 characters) was reviewed. No section was intentionally skipped for brevity; unintelligible or inconsistent phrases are recorded above as **[Unclear]** rather than invented.
- No audio/video, screenshots, GitHub repository URL, file tree, prompt text, command definitions, `opencode.json`, database schema, Python scripts, MCP configuration, dashboard screens or benchmark data were supplied.
- The speaker's statements are reported claims and personal observations, not independently verified implementation facts. The anecdotes about model behaviour, platform moderation and automatic tool performance are unverified.
- Unresolved names and terms (for a follow-up with the source artifacts):
  - model variants: "DeepSeek version 4", a coding model whose name resembles "Muses", a hunting-oriented model/tool with an unintelligible name and restrictions, a model with a large quota/cost profile, and the demo variant rendered like "Mays Bark 1.3 degraded";
  - file names: `agent.md` vs `AGENTS.md`; `brief.md` vs `agent-brief.md`; `login.md`; `hunter-project.md`; the file tree map location;
  - platform/report format: phonetic "Back Crowd"/"Bugcrowd"; likely Bugcrowd but unconfirmed;
  - command names are recorded as heard but their definitions are not supplied;
  - the exact names and versions of the recon/fuzzing tools other than the clearly spoken reference to HTTPX;
  - counts: 85 vs 157 writeups; around 30 monitored targets; illustrative ~5,000 content changes and ~200 URLs/subdomains;
  - "Hermes agent" spelling and architecture; future reporting/Discord integration phrase;
  - the app agent's exact name, roster position and total worker count;
  - the 10 false-positive/evidence conditions, their ordering and whether they overlap.
- Requested optional artifacts (not blocking publication; no timestamps exist in the transcript): screenshots or text of the file tree map; `agent.md`/`AGENTS.md`; `priorities.md`; false-positive/evidence lists; `/hunt`, `/recon`, `/report`, `/update` definitions; `login.md`; `brief.md`; `opencode.json`; learning-engine scripts and database schema; dashboard monitoring setup; Hermes-agent integration. If the video URL is later available, request the timestamps with the prompt "At what timestamp does the slide about [topic] appear? Return only the timestamp." and then ask for screenshots.

## References

- S2: User-provided Arabic transcript attachment `pasted-text.txt`, second video in the speaker's AI bug-bounty agent series, supplied 2026-12-26 (attachment ref `file_5c6f0eaf-26f1-4a7d-957a-707ca9bef1d5`). No public URL, title, author name, date or timestamps supplied. All translations and structure are derived from that text.
- S1: Companion Episode 1 transcript ("pasted2"), theoretical feature overview, user-provided 2026-12-26. See `knowledge/2026-12-26-ai-hunting-agent-feature-architecture.md`.
- Local HACKBOT workspace context (not part of this repository): `AGENTS.md`; `config/orchestration.yaml`; `config/tools.yaml`; `config/scripts.yaml`; `config/mcp.md`; `templates/false-positive-gate.md`; `templates/evidence-standard.md`; `templates/worker-handoff.md`; `memory/README.md`; `memory/lessons-learned.md`; `memory/false-positives.md`.
- Related knowledge (distinct sources, not duplicates): `2026-12-25-hackbots-armada-agent-engineering.md` and `-v002`; `2026-12-25-api-business-logic-testing-with-ai.md` and `-v002`; `2026-12-25-proxy-centered-ai-security-workflows.md`; `2026-12-24-v002-detailed-ai-security-and-harness.md`; `2026-12-25-meta-harness-optimization.md`.
