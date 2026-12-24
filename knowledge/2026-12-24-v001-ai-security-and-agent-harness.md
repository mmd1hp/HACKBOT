# HACKBOT research — v001 — 2026-12-24

## Sources and status
User-supplied transcript: AI Cuts Both Ways, Haktus and Monkey (https://www.youtube.com/watch?v=IcR6rtcV9wc). User-supplied photograph: Agent harness architecture, Beyond the prompt, slide 18/31. User-supplied Jev description and links. Speaker findings and vendor claims are not independently verified. This is research, not implemented functionality.

## AI-assisted security workflow
Use deterministic collection, preprocessing, targeted model analysis, human-guided investigation, evidence verification and reporting. Map applications and collect JS; use AST parsing to extract routes, parameters, hardcoded information and relevant functions. Build a knowledge base from JS and authorized HTTP history. Monitor changes in assets and responses. Use small focused prompts and inexpensive models for classification, stronger models for complex reasoning. Preserve raw evidence, avoid false positives and inflated severity, protect sensitive data with local processing. White-box analysis and reverse engineering are particularly promising according to the speakers. Other applications include patch diffing, CVE analysis, variant hunting, deobfuscation, semantic grep, race analysis, authentication reasoning, fuzz response classification and attack-chain analysis. Human intuition directs investigations; humans verify findings. Specialized pipelines may be preferable to general-purpose bots.

Tools referenced: Burp, Caido, Nuclei, ffuf, JADX, Ghidra, Frida, HTTP Workbench, MCP, BurpGPT, PentestGPT, Codex, GPT-OSS 120B, Groq, DeepSeek Flash, Ollama. Research references: James Kettle, Google Big Sleep, Project Glasswing. Callback evidence can support authorized testing.

## AI application security
New exposed assets include CLAUDE.md, AGENTS.md, Cursor rules, health endpoints, Ollama, vector databases and Supabase. Speaker reports health endpoint exposing SendGrid, Azure and session secrets. Bleeding Llama is a memory disclosure reference.
Prompt injection can cause unauthorized actions or disclosure; prompt leakage is reconnaissance rather than automatically a vulnerability. Markdown external resource loading and observable browser state can create disclosure channels. Cross-context poisoning occurs when shared memory, conversations or tool integrations cross application trust boundaries. MCP risks include excessive agency, confused deputy, identity mapping, and tool definition changes after approval (rug pull). OAuth dynamic registration and PKCE require proper client trust, consent and redirect handling; neither feature is inherently vulnerable. PKCE binds authorization-code redemption to a verifier.
Reported case studies: AI-based access control exposed customer and driver information because backend authorization was insufficient; Gemini/NotebookLM shared context exposed private tool results; Gemini in Chrome shared conversation and approval boundary issue reportedly enabled propagation with user interaction and earned $40k. Zero-click propagation was not demonstrated. Second-order injection and agent SSRF are additional categories.
Research hypotheses: data troving via persistent storage, tool cache and token cache isolation failures, shared infrastructure availability risks. Speaker also reported persistent calendar content interfering with AI calendar functionality. These claims are not independently confirmed.
Defensive design: enforce authorization outside models, isolate users and contexts, minimize permissions, validate tool schemas and changes, enforce network policy, require meaningful approvals, retain audit evidence.

## Agent harness architecture (image)
Context injection: prompts, memory, skills, conversation.
Control: compaction, orchestration, loops, limits.
Model: reasons and decides.
Action: bash, tools, MCP.
Observe and verify: screenshots, tests, logs.
Persist: filesystem, git, state.
Feedback from observation and persisted state informs subsequent model decisions. Right-side explanatory text was cropped.

## Token optimization
Save full raw outputs locally; filter relevant data before model ingestion using jq (JSON), yq (YAML), rg, awk, sed, sort, uniq, head, wc, SQLite and AST/Tree-sitter parsers. Preserve anomalies and evidence; use chunking and avoid repeated reads. Example for a JSON array: jq '.[] | {url, status_code}' results.json. This is preprocessing, distinct from Jev.

## Jev — proposed decision layer
User describes Jev as TypeSafe AI's decision-only System One model accepting state and typed questions, returning probabilities rather than generated prose. Question types: Choice (reported up to 255 options), Score (ordered levels), Noul (yes/no probability), Box (experimental image bounding boxes). These API details require verification.
Proposed architecture: System 0 deterministic tools; System 1 Jev for classification, routing, prioritization and duplicate triage; System 2 reasoning LLM for complex analysis; System 3 human verification. Integrate into orchestrator directly or expose a shared CLI/MCP for different agents. Use uncertainty thresholds and fallback, benchmark calibration, false negatives, latency, cost and total token usage. Do not delegate authorization, scope enforcement or final verification to probabilistic decisions. Offline operation needs a fallback; external API use requires data minimization.
Previously discussed SDK candidate: langchain-typesafe, TYPESAFE_API_KEY, TypeSafeClassifier and Noul. Not tested or verified; confirm current documentation before implementation. Previously quoted pricing and latency are unverified and must not be treated as established.
Sources supplied by user:
- https://typesafe.ai/blog/introducing-system-one-models-and-jev
- https://www.langchain.com/blog/building-a-harness-with-jev
- https://jevai.net/
- https://medium.com/@unicodeveloper/the-ultimate-guide-to-jev-the-new-frontier-ai-for-faster-decisions-acd78e5f4c56

## Omissions and limitations
Transcript filler, introductions, repeated wording and operational abuse sequences omitted; original slides and final references unavailable. All major technical themes summarized. No independent verification, live integration or benchmark performed. Architecture additions are proposals. Public repository: do not store credentials, private target evidence or confidential data.
