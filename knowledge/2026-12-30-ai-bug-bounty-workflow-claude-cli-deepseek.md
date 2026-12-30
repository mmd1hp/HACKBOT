# AI Bug Bounty Workflow: Claude Code CLI, DeepSeek Models, skills.sh, and preview.is

- **Version:** Initial revision (v001 implicit)
- **Date:** 2026-12-30 (UTC)
- **Status:** Active
- **Relationship to prior versions:** New independent topic. No prior versions exist.

---

## 1. Scope and Source Inventory

### 1.1 Scope
This document captures the technical workflow, tool stack, model-routing strategy, persistent context design, research API integration, and operational prompts described by **BadYasser** (Jr. Penetration Tester and Bug Bounty Hunter) for integrating AI into daily bug bounty hunting.

### 1.2 Source Inventory
- **Primary Source:** Technical write-up provided by the user in the session prompt.
  - **Author:** BadYasser (Jr. Penetration Tester and Bug Bounty Hunter).
  - **Original URL / Publication Date:** Not provided in the source text (recorded as missing).
  - **Coverage:** Full text of the provided write-up, covering:
    1. Introduction & The Problem
    2. My Actual Stack (Claude CLI + DeepSeek Models)
    3. `skills.sh` — Where I Get My Skills
    4. `preview.is` — Fast Research When I'm Stuck
    5. The `CLAUDE.md` File — Persistent Context
    6. My Prompts — The Ones That Actually Work (`/goal` Prompt and JS Analysis Prompt)
    7. What the Research Shows (and What I've Seen Myself)
    8. The Honest Summary

---

## 2. Detailed Technical Knowledge, Organized by Concept

### 2.1 Core Problem Statement
- **Bottleneck:** In bug bounty hunting, the primary bottleneck is not finding an interesting artifact (e.g., an exposed endpoint, unusual HTTP response, or public SQL schema), but **rapidly assessing its severity, real-world impact, and how to write a report that survives triage** without being closed as *Informative*.
- **AI's Role:** AI compresses the time between *"I see something"* and *"I understand what it means and how to write it"* from hours to minutes.

### 2.2 Dual-Layer Stack: Claude Code CLI + DeepSeek Models
- **Execution Environment:** Terminal in **Kali Linux** running **Claude Code (CLI)** connected to **DeepSeek** models (rather than Anthropic's own models) for **cost and control**.
- **Separation of Responsibilities:**
  - **Claude Code (CLI):** Handles the agentic loop, file reading, tool use, and methodology execution. Keeps everything in the terminal (running `curl`, reading responses, piping output) without browser tab switching mid-recon.
  - **DeepSeek Models:** Handle the reasoning ("thinking"), split by task complexity:
    1. **DeepSeek Flash → Recon Phase:**
       - **Characteristics:** Fast and cheap.
       - **Use Cases:** Broad, rapid surface-level questions such as *"what attack surface does a Next.js + Payload CMS typically expose?"* or *"common TYPO3 misconfigurations?"* where speed matters more than deep reasoning.
    2. **DeepSeek Pro → Exploitation & Report Writing:**
       - **Characteristics:** Slower, more expensive, significantly smarter.
       - **Use Cases:** Reasoning about real impact, chaining bugs, and writing triage-ready reports.

### 2.3 Structured Context via `skills.sh`
- **What `skills.sh` Is:** A platform/source for searching and pulling targeted vulnerability skills (e.g., `"Broken Access Control"`, `"IDOR"`, `"information disclosure"`) directly into a Claude session.
- **Skills vs. Articles:** Skills are **structured, reusable context**, not blog posts that the hunter must manually summarize.
- **Custom / Experience-Derived Skills:** The author notes that the highest-quality skills are **not** from `skills.sh`, but are:
  - Built from the hunter's **own accepted bug bounty reports**, and
  - Extracted from **published agents on GitHub**.
  - **Why it works:** When the model operates with a skill extracted from a report where the hunter already found that bug class, it reasons from real-world finding patterns rather than generic knowledge.

### 2.4 Grounded Precedent & Bypass Research via `preview.is`
- **What `preview.is` Is:** A hybrid search API (semantic + keyword) over real bug bounty write-ups, ranked by relevance, returning results with source URLs.
- **Two Primary Use Cases:**
  1. **Finding Real Precedents Fast:** Querying for similar vulnerability patterns (e.g., unauthenticated REST API PII disclosure in Next.js) and feeding the results to Claude for grounded context from real hunters rather than relying solely on model training data.
  2. **WAF Bypass and `403 Forbidden`:** When blocked by a WAF or receiving `403` on an endpoint expected to be accessible, querying `preview.is` for real bypass techniques from real reports ranked by relevance—avoiding manual payload guessing or slow web searches.

### 2.5 Persistent Session Context via `CLAUDE.md`
- **Location:** `~/myclaude/CLAUDE.md` (read by Claude at the start of every session).
- **Purpose:** Eliminates re-explaining methodology, standards, and formatting at the start of each session.
- **Contents:**
  - Full recon methodology in order
  - Triage standard
  - Report format
  - **"Not worth reporting" list (noise filter):** Explicitly instructs Claude to skip low-value/non-qualifying issues immediately, saving time:
    - Self-XSS
    - Missing security headers without direct impact
    - Rate limiting without real risk
    - Open redirect in `Host` header

### 2.6 Operational Prompts
1. **`/goal` Prompt (Main Hunting Session):**
   - Enforces persistence (*"Don't stop until I tell you to"*), depth (*"don't stop at surface level"*), and escalation/chaining.
   - **Specific Rules:**
     - Admin panel found → go deeper, don't just report its existence.
     - Swagger/API docs found → test every single endpoint listed.
     - Internal subdomain found → prove real impact or skip it.
     - Follow `CLAUDE.md` methodology.
     - Stuck on WAF or `403` → use `preview.is` to find bypass techniques.
     - WordPress install found → hunt it like WordPress (plugins, themes, `xmlrpc`, user enumeration, etc.).
2. **JS Analysis Prompt:**
   - Maps the attack surface of minified/complex JavaScript files in minutes by extracting 8 structured categories:
     1. All REST API endpoints grouped by functionality
     2. GraphQL queries and mutations
     3. Authentication and authorization mechanisms
     4. Hidden, undocumented, or debug endpoints
     5. Administrative functionality
     6. File upload functionality and risks
     7. Hardcoded secrets, API keys, tokens
     8. Third-party integrations

### 2.7 Empirical Strengths and Limitations of AI in Bug Bounty
Based on the author's experience and a referenced deep test of Claude Code against blind PortSwigger labs:
- **Where AI is Strong:**
  - Recon and attack surface mapping (fast and thorough)
  - Reading and reasoning through code
  - Building a plan across multiple vulnerability classes
- **Where AI Falls Short:**
  - **The last mile:** Turning a discovery into a working Proof of Concept (PoC)
  - **Small but critical details:** Following a redirect, sequencing requests correctly
  - **Loops:** Getting stuck in loops and repeating failed approaches
- **Human-in-the-Loop Reality:** AI increases thinking/analysis speed, but recon, judgment, and creativity to chain bugs and escalate impact remain human responsibilities.

---

## 3. Architecture and Data/Control Flows

```text
[Kali Linux Terminal]
   ├──> [~/myclaude/CLAUDE.md] ──(auto-loaded at session start)──> [Claude Code CLI]
   ├──> [skills.sh / Custom Report Skills] ──(loaded per bug class)──┘
   │
   ├──> [Recon Phase] ──> Claude Code CLI ──> DeepSeek Flash (fast, cheap)
   │       └──> curl / JS files / recon output piped in terminal
   │
   ├──> [Stuck / WAF / 403] ──> preview.is Hybrid Search API ──> Grounded Write-ups ──> Claude
   │
   └──> [Exploitation & Reporting] ──> Claude Code CLI ──> DeepSeek Pro (deep reasoning)
```

---

## 4. Tools, Dependencies, and Prerequisites

- **OS / Environment:** Kali Linux terminal.
- **Agent Harness:** Claude Code (CLI), configured to route to DeepSeek models.
- **LLM Models:**
  - `DeepSeek Flash` (recon)
  - `DeepSeek Pro` (exploitation & report writing)
- **External Services / APIs:**
  - `skills.sh` (vulnerability skill repository)
  - `preview.is` API (`https://api.preview.is/search`, requires `X-API-Key`)
- **Local Configuration:** `~/myclaude/CLAUDE.md`

---

## 5. Workflows and Implementation Examples

### 5.1 `preview.is` API Query Example (from source, untested locally)
```bash
curl -X POST "https://api.preview.is/search" \
  -H "X-API-Key: YOUR_KEY" \
  -d '{"query": "unauthenticated REST API PII disclosure Next.js", "k": 5, "min_score": 0.1}'
```
- **Parameters observed:** `query` (search string), `k` (number of results, e.g., `5`), `min_score` (relevance threshold, e.g., `0.1`).

### 5.2 `/goal` Session Prompt (from source)
```text
/goal
I work as a bug bounty hunter. Target: recon files + target scope
Don't stop until I tell you to. Scan all JS files, IPs, endpoints.
Search for all bug classes. If you find something, escalate it or
chain it to reach full impact — don't stop at surface level.
Rules:
- Found an admin panel? Go deeper, don't just report it exists.
- Found Swagger/API docs? Test every single endpoint listed.
- Found an internal subdomain? Prove real impact or skip it.
- Use my methodology from CLAUDE.md.
- Stuck on a WAF or 403? Use preview.is to find bypass techniques.
- If you find a WordPress install, hunt it like WordPress — plugins,
  themes, xmlrpc, user enumeration, the works.
```

### 5.3 JS Analysis Prompt (from source)
```text
You are an experienced bug bounty hunter.
Analyze this JS file and produce a security assessment
1. All REST API endpoints grouped by functionality
2. GraphQL queries and mutations
3. Authentication and authorization mechanisms
4. Hidden, undocumented, or debug endpoints
5. Administrative functionality
6. File upload functionality and risks
7. Hardcoded secrets, API keys, tokens
8. Third-party integrations
```

---

## 6. Security, Privacy, and Failure Handling

- **API Keys:** `preview.is` requires an `X-API-Key` header; never hardcode or commit real keys.
- **Scope & Noise Control:** The `CLAUDE.md` "not worth reporting" list prevents wasting time and submitting low-impact/out-of-scope findings (self-XSS, missing security headers without direct impact, rate limiting without real risk, Host-header open redirect).
- **Failure Modes Identified:**
  - AI getting stuck in loops repeating failed approaches.
  - Missing small request-sequencing or redirect-following details during PoC construction.
  - **Mitigation:** Human-in-the-loop verification for the "last mile" PoC and impact chaining; using `preview.is` to break out of WAF/403 dead ends.

---

## 7. HACKBOT Applicability and Proposed Integration

- **Model Tiering:** HACKBOT can adopt the two-tier model routing pattern—fast/cheap model for initial recon and surface mapping, and a stronger reasoning model for exploitation, chaining, and report drafting.
- **Persistent Context (`AGENTS.md` / `CLAUDE.md`):** Maintaining an explicit "not worth reporting" / triage-filter list in persistent agent instructions directly reduces false-positive/Informative noise.
- **Skill Extraction:** Converting accepted bug bounty reports into structured, reusable skills aligns with HACKBOT's knowledge-base architecture.
- **JS Analysis Template:** The 8-point JS analysis prompt can be adopted as a standard HACKBOT recon checklist for client-side JavaScript files.

---

## 8. Validation, Benchmarks, and Evidence

- **Independent Validation:** Not performed in this session.
- **Source-Reported Evidence:** The author cites a "recent deep test of Claude Code against blind PortSwigger labs" confirming AI strength in recon/code reading/planning and weakness in last-mile PoC execution, request sequencing, and loop recovery. Specific lab scores, dates, and URLs for that benchmark were not provided in the source text.

---

## 9. Source Coverage, Omissions, Unresolved Questions, and Limitations

- **Coverage:** 100% of the user-provided write-up text was read and documented.
- **Omissions / Missing Information:**
  - Original publication URL and publication date of BadYasser's article.
  - Exact configuration steps for connecting Claude Code CLI to DeepSeek models (e.g., proxy/base URL/API settings).
  - Exact citation/URL for the referenced blind PortSwigger labs test of Claude Code.
  - Note: The source text contained a promotional line ("Join at 30% off") and a duplicated numbered list in the JS Analysis Prompt section; the promotional line was excluded as non-technical, and the duplicated list was consolidated.

---

## 10. References

- **Primary Source:** BadYasser, AI Bug Bounty Workflow write-up (provided in session prompt; original URL not specified).
- **Tools Referenced:** Claude Code (CLI), DeepSeek (Flash, Pro), `skills.sh`, `preview.is` (`https://api.preview.is/search`).
