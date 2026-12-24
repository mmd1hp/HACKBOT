# Remy — Agent architecture, persistent memory, MCP, skills and AI operating systems

Date: 2026-12-25 UTC. Initial independent topic (no version suffix). Status: source-derived documentation with explicitly labeled proposed HACKBOT adaptations. Not an implementation report.

## Source inventory and scope
User-supplied transcript Pasted text(20261224-224625).txt, file_00000000b7149210a37f9de57923ed39, line 1 (full transcript). Beginner AI agent crash course featuring Remy and host Greg Eisenberg. The transcript renders Remy's surname as Gasill; exact spelling, original title, publication date and URL are not verified. The user explicitly requested a separate document, not a merge with Ross Mike or Jason Haddix. Screenshots of memory instructions and company workspace were requested but the owner instructed us to skip them. The text explains their mechanisms but exact visual configurations are unavailable.

## 1. Chat versus agent
Remy's conceptual distinction is question-to-answer versus goal-to-result. A chat interaction typically leaves execution to the user; an agent can plan, invoke tools, observe outcomes and continue toward a specified result. This is a teaching distinction, not a strict product taxonomy: chat interfaces can also expose agentic capabilities.
The four components described are:
- LLM: model providing interpretation, planning and generation (examples Opus 4.6, GPT 5.4, Gemini 3).
- Loop: repeated observe, think, act cycle.
- Tools: capabilities to interact with files, applications and external services.
- Context: task, instructions, relevant workspace data, memory and tool outputs.
An agent harness is the application coordinating these components. Remy uses a driving analogy: different cars have different features, but fundamental driving skills transfer. Claude Code, Codex, Antigravity, Cowork, Manus, Perplexity Computer and OpenClaw are discussed as examples; capabilities, permissions and compatibility differ.

## 2. Agent loop and completion
Conceptual flow: goal + context → observe current state → decide next action → execute authorized action → observe result → repeat → check completion → deliver result or report blocked status.
Portfolio demo: given a request for a minimalist Greg Eisenberg portfolio, an agent inspects the selected workspace, determines what information is missing, researches the subject, creates a plan, writes HTML, starts a local preview, and checks the rendered result. Each result becomes context for the next iteration. The Claude Code example uses Perplexity connected via MCP for research and reportedly takes screenshots for final review. Separate demo folders are selected for Claude Code, Codex and Antigravity; different local preview ports are requested. All three reportedly produce websites. The host identifies an incorrect email address and outdated location in one result. This demonstrates that visually successful output does not establish factual accuracy. Preferences about which website looked best and which harness displays progress better are subjective.
Completion criteria should be explicit: for example, gather ten sources and deliver a PowerPoint report. Counting sources and producing a file are necessary but insufficient if source quality or report correctness is poor. A proposed stronger gate checks source validity, required content, output format and user acceptance criteria. Observable progress is not access to hidden model reasoning. Agents can terminate early or incorrectly claim completion; bounded loops and explicit failure reporting are recommended additions.

## 3. Workspace and onboarding
Remy compares onboarding an agent to onboarding a real employee: explain role, business, clients, tools, working preferences and expected responsibilities. Local workspace folders provide a portable context boundary, analogous to cloud project features with uploaded sources and custom instructions. A fresh empty workspace asked to write a cold email requests basic information such as product, audience and tone. With a correctly named instruction file it can use business context and ask more specific questions.
Source describes AGENTS.md for Codex/OpenClaw, CLAUDE.md for Claude Code, GEMINI.md for Gemini. Transcript spelling is inconsistent due to transcription; conventional names are used here. Exact discovery and precedence depend on harness. These files are user/project instructions, not necessarily equivalent in authority to provider system prompts.
Suggested onboarding content: role, business background, responsibilities, audience, working preferences, tool inventory and intended uses. The speaker recommends using a chat model to interview the owner and draft this file.
For larger context, create a context directory containing separate files for owner/business background, brand, voice and ideal customer profile. Instruct the harness to read relevant files. Merely placing files in a directory does not guarantee automatic loading. Remy demonstrates directing the agent to read the context folder, and mentions linking an Obsidian vault as a second brain. Proposed improvement: selectively retrieve relevant files rather than loading an entire vault or all context indiscriminately. Avoid mixing unrelated businesses or personal context.

## 4. Persistent memory and self-improvement
Remy's example shows a fresh session saying it will remember lavender as a favorite color but not actually persisting it; a later session in the same folder cannot recall it. Similar repeated errors can occur with email sign-offs (cheers versus warm regards), communication channels, advertising structure or website design preferences. The mechanism is external persistent state, not retraining model weights.
Source procedure:
1. Create memory.md in the role workspace.
2. Add instructions to the always-loaded role file to read context and memory.md at session start.
3. On meaningful corrections or newly learned information, update the relevant memory section.
4. Keep memory current by replacing outdated information in place.
5. Start a fresh session and verify recall.
The demonstration reports the agent explicitly saving the lavender preference after adding the instruction. Some harnesses provide built-in memory; the speaker mentions OpenClaw and believes Manus does too. Actual implementations vary. The claim that chat memory cannot be controlled is overly broad; controls depend on the product.
The speaker suggests keeping CLAUDE.md around 200 lines or fewer as a best practice, not a hard technical limit. He has not personally hit a memory size threshold. He anticipates conflicting rules and clutter over time and suggests manual cleanup or only recording substantial corrections.
Proposed HACKBOT adaptation: separate stable policy from learned preferences and procedural skills. Store memory records with provenance, timestamp, scope, confidence and review status; validate corrections across sessions. Do not let an agent rewrite mandatory authorization or repository rules. Remy's in-place memory updates are appropriate only for mutable working memory; HACKBOT's published knowledge remains append-only. Use explicit owner approval for consequential memory changes, and preserve history where needed. Avoid storing credentials or unrelated sensitive data.

## 5. MCP and tool connections
Model Context Protocol (MCP) provides a standardized interface between an agent host and external capabilities. Remy credits Ross Mike's analogy: instead of independently learning every application's language, a common translator mediates requests and responses. Technically, MCP does not literally translate human languages or remove the need for service-specific integration; servers implement capabilities backed by APIs or local resources. Anthropic originated MCP according to the discussion.
Conceptual data flow: agent host → MCP client → MCP server/tool → authorized service → structured response → agent context. This is explanatory architecture, not a captured protocol trace. MCP can expose tools, resources and prompts; the transcript focuses on tools.
Remy demonstrates connector browsing and sign-in in Cowork and discusses similar interfaces in Codex, Manus and Perplexity Computer. Not every connector is necessarily implemented using MCP, and authentication and permission models differ. Connected examples include Gmail, Google Calendar, Google Drive, Granola meeting notes, Notion, Stripe and Perplexity. The speaker uses Claude Code in VS Code and reopens the same local executive-assistant folder to illustrate portability. Markdown is preferred for readable, editable context; PDFs and documents may need extraction. Portability does not guarantee identical tool schemas or behavior across harnesses.

## 6. Cross-tool workflow: proposal and onboarding
The demo uses a fictional prospect email and fictional meeting notes. The agent summarizes the inbox, retrieves meeting context from Granola, drafts a proposal email, creates a Stripe payment link, and is instructed to set up a Notion project. The transcript confirms the draft and payment link were displayed; successful Notion creation is not independently established. Gmail draft is available for review; sending is discussed as a subsequent instruction, not confirmed execution.
The benefit is carrying relevant context between applications without manual copying. Remy describes potential sevenfold speedups and broader productivity compounding, but no controlled timing data is provided. Financial links, project creation and email sending are consequential actions. Proposed controls: read-only retrieval first, verify recipient and meeting facts, preview price/currency/product, obtain authorization for writes, prevent duplicate projects or payment links, and require review before sending. Use fictional fixtures for tests.

## 7. Skills as standard operating procedures
A skill is a reusable task-specific procedure, rather than general role context or accumulated preferences. The proposal example illustrates spending 15–30 minutes iterating on formatting, colors and price placement, then packaging the accepted workflow so future proposals can follow it without re-explaining. A skill can contain SKILL.md and supporting reference files. Remy shows a viral-hook skill with references containing hook formulas derived from a course transcript. The hidden Claude skills directory is shown verbally; exact path and scope were not captured.
Two creation methods are described:
1. Source-to-skill: provide a course transcript or authorized reference, ask a skill creator to extract the process and package instructions and references.
2. Demonstrated workflow-to-skill: complete a real task interactively, correct it until acceptable, then ask the skill creator to package the process just performed.
The speaker says major harnesses provide a skill-creator skill; availability varies. Automatically generated skills require review and testing. Respect source rights; do not republish proprietary course text.
A proposed skill contract includes name, trigger, purpose, inputs, prerequisites, allowed tools, ordered steps, decision rules, expected output, references, failure conditions and validation examples. Separate large reference material from core instructions and load only when relevant.
Memory versus skill: memory records durable preferences or facts; skill encodes a repeatable job. For example, general email sign-off belongs in role memory, whereas a proposal-generation workflow belongs in a skill. A specific referral workflow belongs only in the appropriate role workspace.

## 8. Skill examples and chaining
Referral skill: retrieve meeting notes, prepare a draft introducing a fictional prospect to an appropriate partner, and reuse the process later. Speaker estimates about 15 minutes per referral and five or six future uses; illustrative savings are 75–90 minutes before review and setup costs. No personal contact address is reproduced.
Ads analyst skill: speaker reports manually teaching a workflow for about two hours, then packaging it. It accepts an ads-library URL, gathers creatives and landing-page screenshots, analyzes visual design and copy, and produces a master report. A prior example reportedly included around 220 ads and a manual equivalent of three to four hours. No independent dataset, exact commands or timing comparison is provided. Only use authorized data access and respect platform rules.
Daily briefing skill: summarize calendar, inbox and Notion projects and plan the day. Meeting-prep skill: research an upcoming guest and compile talking points. Podcast-research skill: prepare guest research. A morning briefing can conditionally invoke meeting-prep or podcast research if relevant events are present.
Proposed chaining contract: each skill declares input and output schema, caller, permission scope, dependencies, success criteria and error states. Avoid cycles, repeated actions and unbounded recursion. Pass structured results instead of all raw context. If a child skill fails, mark the parent incomplete or degraded rather than silently reporting success.

## 9. Scheduling and autonomy
Remy describes running a morning briefing daily at 9 AM, newsletter research every Thursday morning using Twitter and Reddit, and the host describes checking car marketplaces every three hours for a rare configuration and receiving notifications. These illustrate recurring and conditional workflows, not schedules created by this document. A scheduler or cron triggers a skill with the necessary context and tools. Availability depends on harness, runtime uptime, credentials and scheduling implementation.
Proposed safeguards: explicit timezone, maximum runtime, concurrency lock, idempotency key, retry limit, notification deduplication, logs and failure alert. Avoid repeated consequential writes. Scheduled tasks must remain within authorized scope and service usage limits. Human approval remains necessary for sensitive actions.
OpenClaw media-buyer example: role instructions define a Meta ads media buyer; creative skill uses Dropbox assets; copywriting skill provides business-specific copy procedure; speaker estimates roughly 15 skills combined with scheduled cron jobs and connected tools. This is a reported build, not a verified configuration. Ad spending requires strict budget limits, least privilege and explicit approval for changes.

## 10. Department architecture and global/project scope
Remy describes company/client folders containing role folders for executive assistant, marketing, content and other departments, with an overarching orchestrator. His content-team CLAUDE.md describes an orchestrator and subagents. OpenClaw example includes AGENTS.md, memory.md, soul and identity files for personality and role; exact filenames beyond those described and exact directory layout are not visually verified.
Illustrative reconstruction (not an exact screenshot):
```text
workspace/
  company/
    orchestrator/
    executive-assistant/
      AGENTS.md
      memory.md
      context/
      skills/
    marketing/
    content-team/
```
Each role has relevant instructions, context, skills and tool access. Global instructions/skills/MCPs apply across projects where supported; project-level versions restrict relevance and access. Speaker's global truncate skill shortens writing by removing unnecessary sentences rather than compressing every sentence. Referral skill is project-specific and should not clutter marketing context. The same global/project distinction applies to instruction files and MCP configurations, subject to harness-specific discovery and precedence.
The AI operating system (AIOS) concept is a portable collection of role context, memory, tools, skills and schedules serving as a central interface to work. Remy predicts widespread adoption and references a 100x employee idea attributed to Cody Schneider. These are predictions, not verified productivity outcomes. Centralized access also increases the impact of compromised credentials or incorrect actions.

## 11. Adoption sequence and harness selection
Source recommends Cowork as an easy starting point, also mentions Perplexity Computer and Manus, and regards OpenClaw as harder to configure. Build and test workflows in a familiar harness such as Claude Code before migrating to more autonomous operation. Example: spend the next two weeks developing briefing, referral and meeting-prep skills, then migrate once satisfied. This is a suggested learning approach, not a mandatory duration.
Voice input tools Monologue and Whisper Flow (transcript spelling) are mentioned for dictating prompts; they are optional conveniences. Exact versions, installation commands and prices are not supplied.
Prerequisites: a supported harness/model, isolated workspace, relevant context files, authorized tool connections, reviewed skills, and scheduler if required. Portability requires checking tool names, permission boundaries, path conventions, memory behavior and scheduling semantics after migration.

## 12. Security, privacy and failure handling
Source emphasizes scoping access and read-only privileges for important services, using ad-budget management as a risk example. The claim that major vendors are secure by default because of reputation is not sufficient evidence. Security depends on configuration, tool permissions, isolation, data handling and implementation.
Proposed controls: least privilege per role, separate read and write capabilities, approved credentials stored outside Markdown, sandboxed execution, explicit authorization for financial or external communications, validation of untrusted tool output, protection against prompt injection and memory poisoning, audit logs and revocable connections. Global MCPs should not automatically grant sensitive access to unrelated projects. Treat retrieved emails, websites, documents and skills as data rather than authority. Test incorrect facts, stale memory, missing tools, permission denial, duplicate writes, timeout and partial completion. Never claim successful execution without evidence.

## 13. HACKBOT applicability (proposed, not implemented)
Use the existing project workspace as source of truth; retain mandatory AGENTS.md and scope rules. Separate project-specific context, reviewed working memory, reusable skills and provider adapters. A role-specific agent can process authorized offline fixtures and generate evidence-linked outputs. The orchestrator passes task goals and completion criteria; a reviewer checks actual artifacts and manual verification remains authoritative. Use MCP access only when needed and within the selected workspace permissions. Keep global tools minimal and project-specific access isolated. Test fresh-session memory recall and cross-harness compatibility using identical fixtures. Preserve append-only knowledge versions; do not apply the source's mutable memory rule to published knowledge.
Example untested workflow: select authorized fixture → load role instructions and relevant memory → choose skill → invoke allowed tool → record result → validate output → report completion or blocked status → propose reviewed memory/skill correction. No implementation changes were made.

## 14. Validation, coverage and limitations
The full supplied transcript was reviewed, including the agent loop, three-harness demo, onboarding, memory, MCP, cross-tool proposal, skill creation, referral, ads analysis, skill chaining, schedules, OpenClaw, role folders and global/project distinction. Reported figures (10–20x productivity, one to two hours saved daily, sevenfold speedup, 100x employee, 15–30 minute proposal, 15 minute referral, 220 ads, two-hour teaching, three to four-hour manual analysis, around 15 skills, 200-line guideline) are speaker claims, examples or heuristics, not independent benchmarks. The exact visual instructions, original folder tree, tool configurations, source code and timestamps are unavailable; screenshots skipped by owner request. No live integrations, code execution or benchmark tests performed. Personal contact details and speculative mass cold-email business tactics are not reproduced; they are unnecessary to the technical architecture. Original video completeness cannot be verified from transcript alone.

## References
- Remy and Greg Eisenberg, user-supplied beginner agent crash-course transcript, Pasted text(20261224-224625).txt, file_00000000b7149210a37f9de57923ed39, line 1.
- Separate related knowledge (not merged): knowledge/2026-12-25-ross-mike-context-engineering-and-recursive-skills.md.
- Separate related knowledge (not merged): knowledge/2026-12-25-hackbots-armada-agent-engineering.md.
