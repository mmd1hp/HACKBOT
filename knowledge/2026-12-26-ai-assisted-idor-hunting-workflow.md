# AI-assisted IDOR hunting in 2027: target selection, browser capture, client-identity analysis and STRIDE testing

Date: 2026-12-26 UTC. Version: 1 (implicit initial revision). Status: source-based technical notes from a user-supplied English auto-transcript; not an implementation, reproduced test, benchmark or independently verified account of the events described. Relationship to prior versions: new independent topic; there is no prior version of this topic.

This document is not a revision of `2026-12-26-ai-hunting-agent-feature-architecture.md`, `2026-12-26-ai-hunting-agent-practical-build-walkthrough.md`, `2026-12-25-api-business-logic-testing-with-ai.md` (or its `-v002.md` version), or `2026-12-25-proxy-centered-ai-security-workflows.md`. Those files cover a different personal agent harness, a conference talk about API business logic, and proxy-centered workflows. This file records a separate field-demonstration transcript about looking for a first IDOR with an AI browser agent, a custom bug-bounty framework, captured traffic, STRIDE planning and two test accounts. Overlaps and differences are explicitly described in the HACKBOT applicability section.

Evidence labels used throughout:

- **[Reported]** - a claim, observation, opinion or number stated by the speaker in the transcript. It has not been independently verified.
- **[Recommendation]** - practical guidance stated by the speaker; it is not evidence that the technique works or is permitted for every program.
- **[Inference]** - an analyst interpretation of unclear or indirect text, identified as such.
- **[Unclear]** - an ASR term, name, number or reference that cannot be recovered reliably from the supplied transcript.
- **[HACKBOT proposal]** - an analyst mapping or suggested integration for this project. It is not in the source, not implemented by this document and not validated.
- **Independently verified facts:** none. No live target was tested, no tool or MCP server was called, and no screenshot, video, raw traffic, report, repository or program policy page was inspected.

## Scope and source inventory

### S1 - newly supplied English transcript

- **File and context:** user-supplied attachment `pasted-text.txt` (T3 context file `file_2ace35ca-94a6-4301-b01b-0d83cbf4ac9b`), read on 2026-12-26. The decoded text is 99,105 plain UTF-8 characters without a BOM (99,105 bytes), 19,280 whitespace-separated words, and one physical line with no paragraph breaks, speaker labels or timestamps.
- **Boundaries:** it starts "So it's almost 2027 and obviously bug bounties have changed a lot over the last year..." and ends "...That is how you make a living using bug bounties in 2027. Thank you very much. Cheers. That's all I got for you." It is one continuous narrative with one demonstration arc, not two concatenated transcripts.
- **Speaker's framing:** the speaker addresses beginners and walks through what he says he would do to find his first IDOR "today in 2027." He says the recording was made in December 2026 ("right now, in December 2026") and refers to an existing approximately 10-hour IDOR video series on his channel. He says the video might be titled "How to find your first IDOR in 2027" or "Bug bounty hunting in 2027"; this is an intended title, not verified publication metadata.
- **Unavailable metadata:** no speaker name, channel handle, video URL, publication date, timestamps, slides, captions, screenshots, source code, browser-extension manifest, MCP schemas, raw HTTP traffic, threat-model export or submitted report text was supplied. The transcript contains no URLs.
- **Names as transcribed:** the framework and scanner are mostly transcribed as **"Arson"**, **"Arson.io"** and **"Arson Framework"**; one later mention appears as **"ARSENAL"** and the final anecdote says a friend would address the speaker as **"Arson."** The intended spelling, product identity, speaker identity and relationship between these names are unresolved. Program and target names also contain ASR variants (for example "Stripo" / "Stripe" / "Stripeo", "Co Cubes", "wearehacker1"). They are preserved with caveats below rather than normalized into unverified identities.
- **Other unresolved terms:** **"UltraCode"** (an agentic mode or model requested in the demo), **"Opus 5"** (mentioned as a model), **"Arjen X8"** (described as a hidden-parameter testing tool with chunking, compared to Burp Suite's Param Miner), and a token value described as "a collapse which is just a GUID" (possibly another token-name misrecognition). Exact names and meanings are **[Unclear]**.

### Earlier Arabic transcripts are already published

The request said to process "both texts I previously pasted." The two earlier Arabic transcripts - a theoretical feature overview and a practical build walkthrough - were already translated and published in commit `020075b677cddd25be162a5701cfc1ce83296bbc` as:

- `knowledge/2026-12-26-ai-hunting-agent-feature-architecture.md`
- `knowledge/2026-12-26-ai-hunting-agent-practical-build-walkthrough.md`

They remain unchanged by this document. The attachment newly supplied with this request is one additional, already-English transcript. No second new text was present and none of the old files were overwritten. If the owner intended a second new source, it was not received; that is a documented input gap, not an omission from the available transcript.

### Method and boundary on "translation"

This source was already in English, so no inter-language translation was required. The full supplied transcript was read end to end and converted into a structured English technical document that preserves the technical meaning, terminology, numbers, workflows and uncertainty. It is not a verbatim transcript. Filler, false starts, repeated phrases and microphone/ASR noise are omitted unless they change meaning. No missing visual or technical detail has been invented.

## Detailed technical knowledge

### 1. IDOR model used in the demonstration

**[Reported]** The speaker refreshes IDOR ("insecure direct object reference") as a situation in which a user can access private or sensitive data they should not be able to access because the application fails to check whether that user is authorized for that data. He emphasizes that the high-level test is simple:

> "If they can [access another user's private data], it's an IDOR. If they cannot, then the authorization check is applied effectively." (paraphrased from the transcript)

His explanation of the mechanism is:

1. HTTP is stateless; every authenticated request must let the application identify the caller.
2. Commonly, the application validates a session token and maps it to a user identity or user-context object, then returns or changes only data belonging to that identity.
3. The vulnerability occurs when the developer omits, misplaces or bypasses the object-level authorization check - for example, when a user ID in a path, query, body, header, cookie or encoded field can be replaced with another user's ID and the server accepts it.
4. The speaker says "forget" is too simple a word because real applications involve complex middleware and downstream code, but for the tester the operational model remains: request data belonging to another user and see whether the application permits it.

This is a standard object-level authorization model. The speaker gives private messages, account settings and application records as examples of cross-user data. He distinguishes authentication (being logged in) from authorization (being allowed to read or modify a specific object); the demo skips the "authentication" testing section and works on the "authorization" section.

In the demo's terminology, IDOR outcomes include:

- **Information disclosure:** reading data the current user should not see. The speaker calls this the majority of IDOR findings.
- **Tampering:** changing, deleting or otherwise operating on another user's data; the demo includes overwriting another user's cell values as a reported threat-model item.
- **Elevation of privilege / spoofing:** also found by the threat model, but deprioritized for this IDOR session.

A recurring constraint is that the tester must know how to obtain another object's identifier: **"you either have to guess the ID or you have to leak the ID or find the ID somewhere."** Numeric or predictable IDs may be easier to enumerate; random GUIDs may require seeing the value elsewhere. The speaker notes that direct, user-controlled IDs are more attractive targets than a server-side user-context object. Neither predictability nor a GUID alone proves exploitability; the authorization check must still be tested.

### 2. The speaker's 2027 context and target-selection thesis

**[Reported]** These are the speaker's qualitative claims and opinions; he provides no benchmark in the transcript:

- AI has changed bug bounty "profoundly" and increased competition and volume. He asserts that typical, repetitive IDOR testing is difficult to do without AI in 2027 unless a hunter has a very specific or complex niche.
- Applications are shipped quickly, including with AI-assisted development, and code changes create and remove bugs over time. An IDOR found in an endpoint now may disappear when code changes, while new endpoints and features appear.
- The hardest part for him is **finding a good target**, not running one known test. He calls AI especially useful for converting large amounts of unstructured data (scope lists, program rules, captured traffic) into structured candidate lists, while warning that AI is not automatically a good autonomous hacker.
- His advice is to optimize for a first valid finding and a private-program invitation rather than for an immediate payout: choose beginner-friendly public programs, VDPs or programs with no/low rewards, avoid spending money, pick one target with a large attack surface, be consistent, expect duplicates and timing luck, and let AI accelerate the repetitive parts.

A separate aside records model/service opinions, which remain **[Reported]**, unverified and time-sensitive: the speaker criticizes recent behavior of Claude/Opus for the cybersecurity work he wants to do, mentions a "cyber program" and a "$200 a month" cost concern, and says he may switch away unless behavior improves. He also mentions "Opus 5" and asks for "UltraCode." No model version, provider term, benchmark or account configuration is established.

### 3. Target-selection criteria and program comparison

The transcript contains a practical checklist for picking an IDOR target:

1. **Program and scope:** use a permitted public bug bounty, VDP or private/off-platform program; read rules, out-of-scope assets and required headers/user-agent; never mix rules between programs. The speaker says he usually prefers off-platform/private programs found through their own pages or `security.txt`, but uses HackerOne for this video.
2. **Self-registration:** the program must allow multiple accounts to be created without waiting for someone on the program side to manually approve or validate them. This enables two-account cross-user testing.
3. **Cross-user data sensitivity and volume:** look for private collaboration, employee PII, shared records, messages, account settings, customer data and features where one account can share with another. More sensitive and more complex data makes a better IDOR target.
4. **Attack surface:** look for numeric/direct object IDs in path parameters, many authenticated endpoints and features, and multiple hosts/domains. More endpoints increase opportunity but also increase the chance that obvious IDs are already tested.
5. **Acceptance and submission constraints:** check whether reports are being accepted, whether the program is "taking a break," whether beginners can participate, how many trial reports are allowed, and whether there are special report-quality or automated-scanning rules. A program with no submission capacity or high saturation may not be a good first place to spend time.
6. **Freshness:** the speaker says a brand-new program can be a good learning target because there is more unexplored code and data. A program's rules and status are reported as of December 2026 and will change; they must be rechecked before any future action.
7. **Offensive score as one signal:** the Arson.io scanner can rank candidates by an "offensive score," but the speaker treats it as an input and adds manual checks for registration, scope, sensitive data and actual attack surface.
8. **Fit for the objective:** the target must allow the tester to show real, reportable impact. The speaker rejects banking/mobile-wallet targets that require putting in money and large, heavily tested "big leagues" for a first bug.

#### Targets that appear in the demonstration

The following table records the speaker's reported experience. Program rules are time-sensitive and have not been checked here.

| Target/program as transcribed | How it entered the workflow | Reported observation and decision | Caveats and limits |
|---|---|---|---|
| **Aon** public HackerOne program | Human initially recommends it as a "gold standard" starter with clear metrics; scope page shows **258** scope targets; speaker says it is non-paying and mostly domains, so no subdomain enumeration is required | AI outputs two recommended targets. After manual checks, both fail basic registration/attack-surface expectations. The human spends about **30 minutes** creating accounts and exploring; Aon is abandoned for the video | The AI claims are not verified; the login-portal subdomain and "Co Cubes" target are only known through the demo. The count of 258 is from the transcript, not an independently checked scope export |
| **"login portal" subdomain** of the Aon scope | AI's first recommendation, ranked for self-registration, high cross-user sensitive data (including claimed employee PII) and high offensive score | The human says the authenticated area mostly offers logout/account settings; links redirect to separate pages or logins, so it is not a useful IDOR target for the demo | Exact hostname is not stated. AI's claimed "employee PII" and self-registration were not substantiated; the human's manual check contradicted the claimed usefulness |
| **Co Cubes** (`www.cocubes.com` as spoken) | AI's second Aon target; claimed self-service registration with name, email and password and a larger attack surface | Registration requires an extra mobile phone step; the speaker considers it a manageable obstacle (he mentions using Google Voice for a number). Later the human cannot find the register link at the login page and reports that the target does not work for the demo | Spelling is uncertain. Using virtual numbers to satisfy verification may conflict with program or provider terms; this is not an instruction to bypass verification. Registration details are speaker-reported and not checked |
| **Weblate** (`hosted.weblate.org` as spoken) | Found by AI after it was told to search beyond the single HackerOne program and use the internet, HackerOne MCP and Project Discovery's Chaos | AI reports a good target, but HackerOne's intake shows it is "taking a break" and not accepting new submissions; the speaker calls it active but overloaded and is unsure whether testing is allowed during the break. He treats it as a possible backup/avoid for a first report | The exact policy status was not checked. The speaker does not establish whether the program permits testing while submissions are paused; it should not be assumed |
| **Stripo** (transcribed as "Stripo" / "Stripe" / "Stripeo"; `my.stripo.email` / `my.stripe.email` variants) | AI's backup recommendation; described as a less mature application with fewer features; the speaker starts testing it | Human registers an account to check it. Manual capture shows path parameters with IDs and two distinct domains; AI reports it is more beginner-friendly with more submission opportunities. It becomes one of two parallel captures, while the main demo later focuses on Smartsheet | Exact spelling, current target domain and program terms are unresolved; ASR conflates "Stripo" with "Stripe." Program-policy statements are reported only and may be stale |
| **Smartsheet** (`*.smartsheet.com` wildcard used in browser capture) | Human's own pick, found in about **5 minutes** by browsing HackerOne's public program list after rejecting Gcash as a banking target that would require real money; speaker sees a 30-day business-plan trial with collaboration features and cross-user data | Human creates an OAuth account; wildcard capture surfaces five hosts the human did not realize were in scope; later capture reaches **341 endpoints**. The human uses it for the rest of the demo. AI reportedly finds submission/report constraints the human missed: a "signal requirement"/trial-report gate, three trial reports for a beginner, and an automated-scanning note | All numbers and policy details are speaker-reported and time-sensitive. The phrase "signal requirement" and the exact automated-scanning rule are unclear in the ASR. The human verifies the wildcard hosts against scope before continuing |
| **Gcash** (public H1 program) | Considered while the human browses public programs | Rejected for this exercise because it is a mobile wallet/banking app and testing would require spending real money | Not explored; included only as an example of filtering for beginner-appropriate, low-cost targets |

**[Reported] AI-found rule differences:** after the AI reads both Stripo and Smartsheet scope/rules documents separately, the speaker says it discovered that Smartsheet has a report submission gate ("signal requirement") and a beginner trial limit; after a clarification, he reports the AI said a beginner can participate with **three trial reports**. A following fragment says "you got to do the header," but the referent is unclear in the ASR. He also says Stripo seems friendlier for a beginner and permits more submissions. He earlier asks whether either program requires the `wearehacker1` [sic] email or header; later he says neither required it in his understanding. These details are too noisy and time-sensitive to treat as policy. The confirmed operational lesson is: **read each program's rules separately, record out-of-scope/day-zero constraints and required headers/user-agents, and verify constraints with the program's current policy before testing.**

### 4. Framework, browser extension, scanner and MCP model

The demo is built around an integrated framework and an AI browser agent. The transcript describes the following components; exact architecture, source code, installation, APIs and MCP tool schemas were not shown.

#### 4.1 Arson Framework and browser extension

**[Reported]** The human calls the tool "my bug bounty hunting framework" (transcribed as Arson Framework) and says it is open source and free, though no repository, license or link is provided. Its observed or described features include:

- **Browser extension with capture:** runs in Chrome; a `crawl target URL` control loads a target; a capture toggle starts/stops recording; "deep capture" must be on; the extension captures requests and responses in and out, and notably **captures the DOM whenever JavaScript changes it**. Captured data is sent back to the framework automatically. The extension has a UI with scope and target controls; the speaker says it is not yet in the browser store in the recording ("at some point pretty soon").
- **Scope-target capture controls:** by default capture begins on the main target; the operator can add subdomains and other domains seen in redirects or API calls, with an option to record an added domain either for a "full record" or only "capture the auth there." The extension can pick up distinct domains automatically in some views; the speaker notes third-party domains can be removed when not needed.
- **Manual and AI-assisted crawling:** the human clicks through the app while the extension captures. Then an AI browser agent is told to click through the authenticated app for additional coverage; the extension continues capturing. The speaker says AI can inspect the DOM and find links/areas the human missed, and treats this as a way to improve coverage rather than proof of completeness.
- **Site map and request storage:** captured traffic appears in the framework as a per-target list of endpoints/hosts and requests. For the Stripo target the speaker sees path parameters and numeric IDs; for Smartsheet the framework reports **341 endpoints** after the AI crawl.
- **Request-flow replay (repeater replacement):** a request/response workstation in the framework. The human can modify and replay requests; save multiple named **variants** of one request (similar to separate Burp Repeater tabs for different test cases); select a primary variant; and filter captured requests with a query syntax. The speaker says he no longer uses a separate proxy and does everything in the framework.
- **Detected and custom request flows:** the framework can detect sequences of requests that form a task (authentication is the easiest example, but it also mentions business logic) and lets the human define or repeat an entire flow, including conditionals ("if something happens, do this; otherwise, do that"). This was shown but not used for the IDOR run.
- **Authorization analysis - "client identity patterns":** a structured section that asks how the server identifies and verifies a client on each request. It groups observed patterns and automatically adds information such as variants and how to test them. The three pattern classes described by the speaker are:
  1. **Session token -> server-side user context object:** the caller is derived from the session on the server; considered the worst/difficult case because the tester has no direct control over the object identity without first finding another primitive.
  2. **Client-side value protected by integrity:** a token or value is sent in the HTTP request but is signed (for example a signed token or JWT-like structure); the tester would need to break or replay integrity before controlling it. In the demo, one value is first discussed as a "signed token," then the speaker says it is not a JWT and that the value appears to be "just a GUID" that must be leaked; the exact token type is **[Unclear]**.
  3. **User-controlled value:** an identifier such as a user ID, name, email or similar value is placed directly in a path parameter, GET parameter, body parameter, header, cookie or encoded field. This is treated as the best case for IDOR testing.
- **Candidate categories:** after analysis the UI/artifact groups IDOR candidates as **A**, **B** and **C**. The speaker says C is best and prioritizes it, A is less attractive and B is present in small numbers. The transcript never defines A/B/C precisely. **[Inference]** from surrounding context, C appears to represent directly controllable identifiers (such as numeric path parameters), while A/B likely represent signed/GUID-like or server-derived identities; the exact mapping is unconfirmed.
- **Discovery modules visible in the authorization section:** URL/link discovery using Wayback URLs and a link finder; hidden-parameter fuzzing described as an "Arjen X8" tool with chunking, compared to Burp's Param Miner; parallel FFUF scan flows; and many vulnerability modules or integrations. The speaker lists 403 bypass (two tools), GraphQL (three tools), exposed data, sensitive data leaks, exposed secrets, exposed Git directories, upload bypass, JWT, prototype pollution, cross-site scripting, SQL injection, command injection, server-side template injection, local file inclusion, server-side request forgery, web cache poisoning/deception and request smuggling/desync. He says the framework includes close to **60 open-source tools** in total. None of these modules is executed in the IDOR demo, and their presence/behavior is not verified.
- **STRIDE threat-model results:** a section stores threat-model items with attack summary, location/path, the identifier, numbered execution steps, impact, security controls and a status of **untested**, **verified** or **rejected**. The demo uses this to transform the candidate list into test items and then let the AI mark each verified or rejected after attempting it.
- **Education layer and attack cards:** integrated documentation and learning content are available from the framework and via MCP. Topics include IDOR concepts, target characteristics, data types, the client-identity classes, STRIDE, impact/weaponization and per-attack-type reference cards. The attack cards notably record **where an attack executes** (for example SQL injection in the database, cross-site scripting in a victim's browser) and explain why that changes what can be proven or chained, along with root causes, examples, payloads and use cases. The speaker says he spent considerable time curating these; no payload catalogue is included in this transcript.
- **Report drafting:** at the end the AI is said to draft the five reports and submit them. The interface includes a button that would reveal the reports; the speaker avoids clicking it until the intended reveal. No report text, submission URL or program response is in the transcript.

#### 4.2 Arson.io offensive scanner

**[Reported]** "Arson.io" is described as an offensive scanner integrated through a separate MCP server. The user can add a URL scope target and run a scan to obtain an **offensive score**. The initial campaign prompt asks the AI to run the scan for each candidate, schedule **hourly scans**, and configure an **email notification** if a score jumps by at least **20 points**. The transcript does not explain the scoring model, what is scanned, false-positive rates, how notifications are implemented, or whether an email was actually sent. The speaker says some candidates had higher raw scores but not specifically for IDOR, and he filters on IDOR fit rather than score alone.

#### 4.3 MCP servers and browser agent

Three MCP servers are mentioned:

- **HackerOne MCP** - used to access program information and possibly scope/rules. The transcript does not show its tools or what data it returns. The AI is asked to verify it is working.
- **Arson.io MCP** - adds targets to the offensive scanner, runs scans/scores and sets monitoring.
- **Arson Framework MCP** - performs framework operations: adding URL scope targets, running routing/WAF probes, an unauthenticated crawl, filling authorization/client-identity patterns, consulting education content, reading/writing STRIDE results and updating statuses as tests are run.

The AI browser agent is addressed as **Claude** and controls Chrome while the human is logged into the target. The operator instructs it to use the browser to crawl, click, populate the tenant with dummy data and test requests; the same session is observed by the extension. Some testing may also use direct HTTP/curl or the framework. The human asks the AI to use "UltraCode" and to work agentically; the precise meaning is **[Unclear]**.

### 5. How AI was used, where it helped and where it failed

The speaker's central operational lesson is that AI is useful as a high-volume data converter and multi-step operator, but not as a trusted authority on authorization or target quality.

**[Reported] observed failures and friction:**

- **Overconfident target recommendations:** the AI recommended two Aon targets it said met the self-registration and data-sensitivity criteria. Manual inspection showed that the login portal's logged-in area was largely empty or redirected elsewhere, and the second target did not expose the claimed registration flow. The speaker says he lost about 30 minutes and reacts to the AI's confident error and subsequent apology.
- **Shallow stopping:** for candidate discovery, the AI initially proposed only about seven or eight direct IDOR targets; the speaker says it "always goes shallow" and needed repeated prompts to keep digging. For STRIDE, the first pass produced only **11** items despite a large C-category list; after pushback the reported total became **72**.
- **Rule/context mistakes:** the speaker says he initially let the AI act like an autonomous person/hacker rather than structuring the task. He also has to remind it to refresh the education layer and warns it has a "bad memory." He asks it to repeat checks and use tools before trusting claims.
- **Model variability:** he says model behavior changes and criticizes a Claude/Opus variant; this is anecdotal and model/service versions are unresolved. It shows the workflow must re-verify tool behavior and outputs over time rather than treating a previous run as stable.
- **UI/technical friction:** the browser agent sometimes opens things at the same time as the human, there are UI issues in the extension, and the human occasionally has to stop capture or ask the AI to stop; the demo includes a caption/technical cut.

**[Reported] observed strengths:**

- Converting messy scope files (CSV/JSON), program pages, rules and large captured traffic sets into structured target lists and client-identity patterns.
- Being able to operate the browser in parallel with the human's manual work; the human can run an AI routing/WAF probe while registering the other target.
- Finding program constraints the human missed (the Smartsheet trial-report/submission gate, automated-scanning note; exact terms unresolved).
- Producing a visual attack-surface artifact and organizing many candidate endpoints into a readable list; reading its own context from the education layer and STRIDE framework.
- Drafting report text at the end, though this is exactly where human verification is most necessary and the transcript does not show any human review before submission.

The speaker repeatedly stresses that the human must verify scope, check AI claims, examine intermediate artifacts and redirect the AI. His advice includes explicit prompt pressure: demand proof, say the browser/tool must be used, ask the model to triple-check, tell it to go deeper, and never accept "done" as coverage. To keep discovery running he describes a loop every 30 minutes asking for at least one new **category C** target; if the prior loop is still running and no new target was found, the loop should be skipped; the loop should not end unless he says so. He says he might leave such a loop running for days while working full time. This is **[Reported]** and has obvious cost, rate-limit, scope and concurrency risks for HACKBOT; see the proposals below.

He also mentions an adversarial-prompt trick he calls "gaslighting the AI": telling the agent that a critical IDOR exists and asking it to validate or find it without giving its location. This is a conversational pressure tactic, not evidence of an actual vulnerability. HACKBOT should not treat a model's response to a leading claim as proof, and reviewers must remain independent and evidence-driven.

### 6. End-to-end workflow demonstrated

The transcript describes and demonstrates the following stages. The sequence below is normalized, while preserving the speaker's reported decisions and approximate numbers.

#### Stage 0 - Preparation and context

- Human has a HackerOne account and access to public program pages, Claude in a browser, the Arson Framework (with extension) and the Arson.io scanner. The extension is installed manually and not yet in the store in the recording.
- MCP servers for HackerOne, Arson.io and the Arson Framework are expected to be configured; the AI is told to check them first and report if access is missing.
- Human downloads HackerOne scope data for the target program (transcript mentions both CSV and JSON, and accidentally downloading a Burp configuration file); the AI is given the program URL and the scope file.
- Human establishes the goal (a valid IDOR with impact), program rules, required headers/user-agent, scope boundaries, out-of-scope assets and non-goals (do not message other people, do not affect money, avoid risky side effects).

#### Stage 1 - Initial target discovery for Aon

The human chooses Aon from HackerOne's public programs, sees **258** scope targets and calls it a good beginner program with non-paying bounties and a clear scope. He attaches the scope CSV and gives the AI a campaign prompt with all of these requirements (normalized from the transcript):

- Start a bug-bounty hunting campaign against the Aon public HackerOne program; verify HackerOne MCP access.
- Read the program rules and save them to memory; do not deviate; use any custom header or user agent the program requires.
- Read the attached scope CSV/JSON with over 250 URLs; review every target, not just the top/fast ones.
- Goal: find a good IDOR target and set up for hunting.
- Verify Arson.io and Arson Framework MCP access; report if unavailable.
- Use the Arson Framework **education layer** to refresh IDOR concepts, target selection and data types.
- Find targets where people can self-register multiple accounts without the program manually validating each account.
- Aim for at least **10** good targets (more is better).
- Add them to Arson.io via MCP; run an offensive scan to get an **offensive score**; schedule **hourly scans**; set an **email alert** if any score increases by **20+ points**.
- Manually review each candidate with only crawling/basic user activity, not a full crawl, and assess stored data and IDOR fit.
- Final deliverable: select the best IDOR target based on self-registration, amount and sensitivity of cross-user data, and offensive score. Use "UltraCode" and work agentically; prioritize accuracy and thoroughness.

The speaker estimates the scan could take **15-30 minutes** or longer; in practice it becomes a long wait while the framework scans scope targets.

#### Stage 2 - First AI recommendations and human verification failure

The AI returns recommendations, including a "login portal" subdomain and Co Cubes. The human checks that the login portal hostname is in scope, and summarizes AI's reasons: self-registration by email/password plus terms acceptance, high cross-user data sensitivity with possible employee PII, and a high offensive score. Co Cubes has easy name/email/password registration plus a mobile-phone requirement and allegedly a larger attack surface. The speaker says he usually picks two or three candidates because one may turn out to be hard or invalid.

The human adds both as scope targets in the Arson Framework and begins manual crawling. After spending about 30 minutes and creating two accounts, he finds:

- The login-portal target has very little to do after authentication: logout/account settings only; many links lead to separate pages or a separate login flow. It does not look in scope or useful.
- Co Cubes' login page does not show the registration path the AI described.

He returns to the AI, says both were wrong, asks it to explain why it made the claims, and demands proof using the Chrome browser and other needed tools rather than more assertions. The AI allegedly responds with apologetic language such as "you're right to push back" and then, after checking, says it found little useful for IDORs. The speaker says this validates that finding a target is the hardest part and that AI is not a reliable source of truth for authorization/scope conclusions.

#### Stage 3 - Re-prompting for a broader, verified target

The human gives the AI another chance with stricter instructions:

- Search beyond a single HackerOne program; use the internet, HackerOne MCP, Project Discovery's Chaos and any other needed sources.
- Look for public bug bounty programs, VDPs (preferred because they do not pay and can have good reputations), and programs that others are not heavily testing.
- Avoid the "big leagues" such as Facebook for a first IDOR; do not just stick to HackerOne.
- Triple-check confident claims; use the browser and provide proof; ask the human only if needed.
- First refresh IDOR education (what IDORs are, target characteristics, data types, exploitation) from the Arson Framework education layer; then return a specific public program URL target and a backup.

The AI returns Weblate (hosted.weblate.org) as a primary candidate and Stripo as a backup. Weblate's HackerOne intake reportedly says "taking a break" and is not accepting new submissions; the speaker considers that a negative even if the program is active or if testing may still be allowed, because the program is overloaded. Stripo is described as less mature/less feature-rich but potentially enough for IDORs and more beginner-friendly. The human checks login/registration pages manually, registers a throwaway account on Stripo, and then performs his own quick search.

#### Stage 4 - Human comparison and program setup

For comparison, the human opens HackerOne public programs and picks Smartsheet after rejecting Gcash (banking/mobile wallet; requires real money and is not a first-bug target). He says Smartsheet took about 5 minutes to find, versus the AI's roughly 2-hour search, but admits the human could also be wrong. Smartsheet offers a 30-day business trial, collaboration and cross-user data, and he considers it a strong IDOR/access-control target.

He gives the AI both programs' URLs plus HackerOne scope data and asks it to:

- Read both programs' rules and scope separately.
- Identify out-of-scope assets and required headers/user agents.
- Avoid mixing the rules for the two programs.
- Save requirements to memory and set up for testing.
- Add each main URL as a URL scope target in the Arson Framework via MCP.

The AI reports a comparison, including the Smartsheet submission gate and automated-scanning note. The speaker acknowledges the AI found details he missed, while still wanting evidence that a beginner could participate. After clarification, he reports the AI said Smartsheet allows three trial reports for a beginner and mentions a header requirement whose referent is unclear, while Stripo is friendlier. He decides to test both initially, noting he is less confident in his own pick. No actual policy page is in the transcript, so these constraints should be re-verified in any future use.

#### Stage 5 - Manual crawl, extension capture and routing/WAF baseline

For each target, the human starts a manual crawl with the browser extension:

- Open `crawl target URL` in the extension, turn on **deep capture**, start capture, reload/navigate and click around.
- Watch for additional subdomains/domains contacted by redirects, APIs or login flows; add them to the capture scope if appropriate (optionally full record vs auth-only). Do not assume a third-party or lookalike domain is in scope; verify every discovered host.
- For Aon, unauthenticated clicking and login attempts show little; **ASPX** pages suggest a Windows/.NET stack, which he says will affect later testing. A link opens in a new tab and login/cookies/blocking behavior is noted.
- For Stripo, the human logs in/registers, captures, looks for subdomains/API calls and tests whether the program requires a special HackerOne email/header. He sees no clear subdomain calls, but later sees **two distinct domains** in the framework and many path parameters containing IDs.
- For Smartsheet, he creates an account with OAuth (after trying to remember the registration route) and captures with wildcard `*.smartsheet.com` so that additional subdomains are picked up. The wildcard capture surfaces **five** hosts he did not realize were in scope; he checks them against scope and removes/excludes anything out of scope. He clicks around with dummy data (for example browsing filters, recents, creating items) while the extension records. Later, the AI browser agent is shown creating/removing dummy data in the tenant; the extension continues recording traffic and DOM changes.

The **routing and WAF probe** is run from the framework, manually first for Aon and via MCP later for Stripo/Smartsheet. The speaker describes it as:

- **Basic, not very invasive**, with preconfigured standard settings and safety rules; it can be made more invasive by editing settings, which the user does at their own risk.
- Probing whether a **WAF** exists and what kind it is.
- Characterizing **routing**: whether a nonexistent endpoint returns 404 or redirects to a homepage with 200.
- Comparing **unauthenticated vs authenticated** behavior: for example, when a logged-out user requests an authenticated endpoint or tries a 403 bypass, does the app return 403 or redirect to login with 200?
- Motivation: these behaviors affect how automated scanners interpret responses, so baseline them before scanning.
- Run for each distinct domain/host; choose the best endpoint from the manual-crawl data. The speaker notes that larger apps can contain multiple "applications within an application" owned by different teams, so the probe should be repeated on multiple endpoints as testing deepens.

The human uses the AI in parallel: while he registers/creates an account for one target, the AI through MCP runs routing/WAF probes or an unauthenticated crawl on the other target. The transcript shows the Stripo MCP run configuring the routing/WAF probe and crawling via MCP; the exact tool calls are not visible.

#### Stage 6 - AI browser crawl of the authenticated application

Once logged in to Smartsheet, the human gives the browser agent an explicit demo authorization prompt. Its key content, as spoken, is:

- The test is an authorized penetration test through the Aon public bug bounty program on HackerOne; the human says he is "100% authorized" through that program and that the browser extension is capturing traffic.
- Enumerate as much of the authenticated request surface as possible for full coverage; a manual crawl is done, but the AI should crawl/click through again.
- Do not send messages to other people or do anything that has a monetary impact; those are hard gates. If there are other security concerns, stop and ask first.
- Within those gates, the demo prompt grants permission for "modify actions, full create, read, update and delete" to cover the authenticated attack surface and says to note places where another user's ID could be inserted for IDOR.
- All captures go back to the framework for the next testing round.

**[HACKBOT note]** This is a historical description of the operator's own authorization decision in his demo, not reusable permission. The prompt's broad "full CRUD" grant combined with automated browsing is a high-risk pattern. HACKBOT must not copy it wholesale: scope and permitted actions must be validated from the actual program policy, the owner must approve state-changing testing, and a test tenant with synthetic data and strict stop conditions should be used.

The AI's run adds endpoints and captures changes; on Smartsheet the framework later shows **341 endpoints**. The human also sees a richer target with sessions, sharing, sheets and sensitive rows; he chooses to focus on Smartsheet for the rest of the test. After finishing, he stops capture and confirms the scope hosts. He says the app's "session cookie plus CSRF throughout" is visible in the later visual artifact, hints at possible CSRF bypass work, but does not pursue it in this video.

#### Stage 7 - Client identity patterns and attack-surface artifact

After traffic collection, the human asks the AI to:

- Refresh the Arson Framework education layer on IDORs, good/bad targets, data types and related concepts.
- Analyze all captured traffic and find as many **unique client identity patterns** as possible for IDOR testing.
- Group them into the framework's categories; fill in the framework's client identity patterns area; associate variants and test guidance.

The AI processes the large traffic set and the framework populates patterns including **path parameters** (with variants and how to test), a value discussed as a "signed token" and then as a GUID-like value that is not a JWT and requires leakage (exact type unclear), and **user context objects**. The speaker highlights that path parameter IDs are exactly the best case and that GUID values cannot simply be guessed. He emphasizes that this unstructured-to-structured step is where AI is most valuable, because manually reading all endpoints would be slow and scripts are less able to identify semantic IDOR patterns.

He then asks for a visual **artifact** of the attack surface:

- Consider category A, B and C, starting with C (the best).
- Focus on Smartsheet; go back through all traffic collected so far and find every possible IDOR target in those categories.
- Create a visual representation of how the attack surface and authentication/namespaces fit together.

The artifact appears after roughly five minutes and the human praises it. As described by the speaker, it shows high-level authentication (session cookie and widespread CSRF), namespace/URL layout, endpoint/function mappings, and candidate categories (A/B/C), with many C-category targets. It is not supplied in the transcript, so its correctness cannot be checked. The speaker says visual artifacts help him understand patterns, but they are a comprehension aid, not evidence.

He notes that even with a large list, the AI tends to stop shallowly; he suggests prompts such as a 30-minute loop that asks for at least one new C-category target, skips a run if the prior run is still active and no new target was found, and does not end until told. He also shows the Authorization area's remaining discovery tools (Wayback URLs, link finder, hidden-parameter fuzzing, parallel FFUF, scanner modules) but skips them for this video. He says these will be demonstrated in other videos and that he has included close to 60 open-source tools.

#### Stage 8 - STRIDE threat model

The human prepares a second account while the AI starts the threat model. His prompt asks the AI to:

- Refresh its knowledge from the Arson Framework education layer on STRIDE threat modeling.
- Go through the framework and conduct a full STRIDE threat model: answer all high-level questions it can; identify relevant mechanisms and **notable objects** that contain sensitive cross-user data; enumerate **security controls** that could prevent IDORs.
- Create **one STRIDE threat-model item for every attack vector** believed most likely to succeed and to show impact sufficient for a bug-bounty report; add them as threat-model results in the Arson Framework.
- The human will review the plan and have the AI test/validate it; this is planning, not testing yet.

The AI's first response produces 11 items. The human insists it produce an item for **every** category C item, showing the screen to illustrate the AI's tendency to under-cover. The final reported breakdown is:

- **56 information disclosure**
- **14 tampering**
- **1 elevation of privilege**
- **1 spoofing**
- **72 total**

The speaker says these counts match expectations for IDOR work: most are information disclosure, with write-side tampering second; elevation of privilege and spoofing were treated as edge cases and deprioritized, though he is glad the model found them. He notes the transcript's internal caveat that the screen showed "10 there, 24..." during population before the final total; the final numbers are speaker-reported only.

Example reported threat-model entries (paraphrased, no exploit payloads or authorization-sensitive host data in the transcript):

- An authenticated user reads another account's private sheet rows by putting that account's numeric grid ID into the relevant request.
- An authenticated user overwrites cell values in another user's account by manipulating the object identifier in a request.

Each entry is meant to include: a one-sentence high-level summary, exact location/domain/path, the identifier (for example a path parameter), numbered steps for the attack, impact, and the security controls that may affect it. Statuses are **untested**, **verified** or **rejected**. The speaker says the framework includes deliberate educational data for each attack type (for example "where does it execute?" - SQL injection in the database, XSS in a victim browser - plus root cause, examples, payloads and use cases), which helps the AI reason about impact and helps beginners avoid confusing client-side and server-side execution.

#### Stage 9 - Two-account testing and validation

Once a second account is created, the human logs into it in the browser and asks the AI to:

- Use the second account's active session plus the captured HTTP traffic from the first account to test the STRIDE items one by one.
- Focus on **information disclosure** and **tampering**; skip elevation of privilege and spoofing for this session.
- Use the browser, curl or direct HTTP as appropriate.
- Attempt each test, then update the framework's STRIDE result as **verified** or **rejected**.
- If a candidate looks valid, first refresh the education layer on IDOR impact and weaponization and re-examine it critically; do not call it validated without demonstrable impact. The goal is a valid bug-bounty finding that leads to private-program invitations, not an IDOR with no impact.
- Notify the human when all are verified or rejected. If any are verified, give only the **count** in chat and no details; the human plans to view details in the framework for the final reveal.

The speaker says testing takes roughly a couple of hours in total (he also says he told the AI to double up and do extra work, so doing only browser work could be faster). There are 72 overall results; the focus is the 70 info-disclosure/tampering items. The AI can use browser actions or curl; the transcript shows no raw request pairs, response comparisons, PII, or verification logs.

At the end, the human reports that the AI tested each item, and that he found and submitted **five** IDOR reports while filming. He says he did not write the reports; he told the AI to produce drafts of the five reports and submit them. He also says some or all five may be duplicates and he does not know how many will be accepted; earlier he calls them "certainly valid" and "hopefully valid" in the same closing discussion, so the strongest supported statement is that **he claimed five submissions, with acceptance and validity unresolved in the supplied material**. He says these non-paying targets will not pay, but finding valid IDORs is still valuable.

The human also notes he deliberately avoids clicking the UI button that would show the five reports on camera before the reveal. The request for count-only chat output and hiding details until viewing them in the framework is a presentation choice in the video, not a recommended verification practice for HACKBOT: evidence and verdicts must be available to the owner and reviewers.

#### Stage 10 - What to do when no finding appears

**[Reported]** If testing yields no valid finding, the speaker says to loop back to **enumeration**: find new endpoints, parameters, hosts and areas where a unique identifier fetches a larger dataset. Keep testing as the application changes; consider two or three more applications; do not try to do everything in one day. He recommends staying on a single program with a large attack surface for the vulnerability class, doing a little each day, because bugs are dynamic and may appear/disappear with code changes. He lists possible ways to find less-tested surface: feature flags discovered through match-and-replace rules, wildcard reconnaissance for subdomains/URLs, and creative brainstorming with AI. He also says most people will get duplicates doing exactly what he demonstrated; he frames that as normal and says speed and creativity matter, with target discovery being the more creative part.

He closes with the opinion that, given enough consistent time and the right program, "eventually you are 100% going to find a valid IDOR" - explicitly qualified by timing, luck, code changes and competition. This is a motivational claim, not a measured guarantee; there are no data to support the "100%" figure.

### 7. Reporting, duplicates and ecosystem claims

- The speaker says he did not manually write the five reports: he directed the AI to draft and submit them. He calls this fast but acknowledges duplicates are likely and that everyone is competing on speed; submission limits and report quality matter. In the Smartsheet case the AI reportedly warned that a beginner has three trial reports (unverified and ambiguous).
- The intended progression is: find a valid bug on a beginner/non-paying program, get private-program invitations, then become a trusted "anchor hacker" who proactively tests new features for ongoing income. This is described as how he makes a living in bug bounty in 2027.
- He says most of what he demonstrated is a repeatable, mostly automated technique that other people are also doing; target selection and creative use of the AI are where a hunter can still differentiate.

## Architecture and data/control flows (reconstructed)

The following is reconstructed from the spoken walkthrough. No network capture, MCP tool log, schema or code was available, so component boundaries and exact calls are **[Inference]** unless labeled otherwise.

```text
Human operator
  |  prompts, manual browser use, account creation, scope/rules review, approvals
  v
AI browser agent (Claude in Chrome) ---- MCP calls ----> HackerOne MCP (program/rules/scope context)
  |                                                   --> Arson.io MCP (scan/score/monitor)
  |                                                   --> Arson Framework MCP (capture, routing/WAF,
  |                                                       client identity, STRIDE, education)
  |  clicks, navigates, fills dummy data, tests
  v
Target application in browser (authorized test account 1 / account 2)
  ^
  | HTTP(S) requests/responses + DOM mutations
  |
Browser extension (manual + AI traffic capture, scope controls, deep capture)
  |
  v
Arson Framework storage <---> Arson Framework UI (site map, replay/variants, flows,
  |                             authorization/client identity, STRIDE results, reports)
  \--> Education layer / attack cards
```

Data/control flow:

1. **Ingest:** human supplies program URL and scope CSV/JSON; AI reads rules via MCP/web pages and records requirements in memory.
2. **Candidate discovery:** AI enumerates scope targets, queries HackerOne MCP and external sources, checks self-registration and data sensitivity, adds candidate URLs to Arson.io through MCP, obtains offensive scores, and proposes targets/backups. Arson.io can rescan hourly and email score jumps.
3. **Human gate:** the human checks that every target/host is actually in scope, tests/verifies registration and target quality, and chooses what to test. The demo initially skips thorough checks and fails, then adds manual verification.
4. **Capture:** browser extension records manual and AI browser traffic and DOM changes into the framework, including multiple hosts/domains when added to the capture scope.
5. **Baseline and enrichment:** routing/WAF probes characterize WAF/routing/auth response behavior; AI browser crawl expands coverage; the human verifies wildcard-discovered hosts against scope; captured data remains in the framework.
6. **Structuring:** AI extracts client-identity patterns and candidate categories (A/B/C), uses the education layer and produces a visual artifact. Human reviews and pushes for depth. Framework keeps variants and test guidance.
7. **Planning:** AI generates STRIDE threat-model items (summary, location, identifier, steps, impact, security controls); framework tracks each item as untested/verified/rejected. Human challenges incomplete coverage.
8. **Testing:** with account 2's active session and account 1's captured traffic, AI attempts info-disclosure/tampering items via browser or HTTP and updates statuses. On candidate success it consults impact guidance and is instructed to re-check cautiously.
9. **Reporting (as demonstrated):** AI drafts reports and submits them; human avoids viewing details until a reveal. This gate is not sufficient for HACKBOT (see below).

Key trust boundaries visible in the source: the program's written policy; the human's manual scope/target verification; the browser session/account context; the AI's interpretation of data; and the submission gate. The workflow relies heavily on the human catching AI errors at step 3, but the final report-submission step appears automated and unreviewed in the transcript.

## Tools, dependencies and prerequisites

All names below are as reported; none was installed, queried or verified for this document.

| Component | Role in the demo | Prerequisites / unknowns |
|---|---|---|
| HackerOne account and program pages | Public program discovery, scope CSV/JSON, rules, intake status, report submission | Whether HackerOne MCP access is actually configured; required account/identity verification; program-specific rules and current availability. No specific credentials or account details are given |
| HackerOne MCP server | Program/rules/scope lookup for the AI | Server implementation, tool list, authentication and scopes are unspecified |
| Chrome + browser-agent extension (Claude) | AI clicks/navigates the target, populates dummy data and may test; human logs in first | Browser-agent availability/version and permissions are unspecified; human session cookies are live credentials and must not be exposed; browser control is high-risk |
| Arson browser extension | Captures HTTP traffic, DOM mutations and auth flow for the framework; supports deep capture and scope additions | Not yet in the browser store in the recording; source/license/permissions unverified; review before installing; captured data may contain sensitive customer data, tokens and cookies |
| Arson Framework | Central data store/UI: site map, request replay/variants, flows, client identity, STRIDE, education, report drafts | No repository, install guide, API docs or MCP schema supplied; speaker calls it open source and free but this is unverified; UI known to have rough edges |
| Arson.io offensive scanner | Scores candidate targets and monitors score changes | Scoring method, coverage, rule set, false-positive rate and integration details unknown; hourly scans/email alerts not observed |
| Arson Framework MCP / Arson.io MCP | Programmatic operations listed above | Tool names, permissions, write access and rate limits unknown; MCP servers inherit risk if over-privileged |
| Two target accounts | User 1 supplies captured traffic; user 2 supplies another identity/session for cross-user tests | Self-registration must be allowed and permitted by the program; may need email plus-addressing, OAuth, phone verification or other steps; never bypass verification or violate terms |
| Optional discovery sources/tools | Project Discovery Chaos, internet search, Wayback/link finder, hidden-param fuzzer ("Arjen X8"), FFUF, Burp/Caido comparisons | Mostly named but not used in this video; installation, legal/scope permission and program consent to automated scanning are unknown |
| Model variants named | Claude/Opus (speaker critiques behavior), "Opus 5", "UltraCode" | Exact versions/provider configuration and availability unknown; not a reproducible benchmark setup |
| Dummy tenant data | The AI populates and deletes test items in the target tenant while capturing | Must be isolated from real customer data; only minimal safe actions; check program rules for data handling and state changes |

**Prerequisite checklist for any reproduction (analyst synthesis):** valid authorization and current policy; exact in-scope targets and prohibited actions; required headers/user-agent; capability for at least two self-registered accounts with no manual approval dependency; isolated test data; current tools and reviewed extension/MCP permissions; human review of targets, captured hosts and candidate findings; budget/rate limits; reporting limits; and a plan for handling sensitive captured data. Missing items are blockers, not assumptions to fill silently.

## Workflows and implementation examples

### A. Compact runbook from the transcript

1. Pick a program with a large, current, in-scope target list and rules that permit the intended testing; save scope and rules.
2. Have the AI read the rules, scope CSV/JSON and target pages; store per-program requirements separately.
3. Search for self-registerable targets with sensitive cross-user data; add a few candidates to the offensive scanner; rank by score **plus** manual checks.
4. Manually verify target claims (registration, login, in-scope hosts). Reject AI recommendations without proof.
5. Add chosen URLs as scope targets in the framework; install/review the extension and turn on capture/deep capture.
6. Crawl manually while capturing: unauthenticated navigation, auth flow, redirects, external domains, subdomains; verify any wildcard-captured hosts against scope.
7. Run a standard routing/WAF probe on the relevant host/endpoint; later repeat on multiple endpoints if the app is segmented by team.
8. Create test accounts and synthetic data; optionally have the browser agent crawl again under explicit, narrow constraints while the extension captures.
9. Analyze captured traffic into client-identity patterns; classify direct identifiers vs signed/context-bound values; create a visual map if helpful.
10. Open the education layer for the class; generate a STRIDE item per candidate vector; require complete coverage, not a shallow sample.
11. Log in as account 2; attempt info-disclosure/tampering items one by one using the captured account-1 traffic as reference; mark each verified/rejected with evidence; refresh impact guidance before claiming a finding.
12. Review findings manually, deduplicate against program reports, write evidence-based reports, obtain approvals, submit only if permitted, then continue enumeration as the app changes.

### B. Prompt patterns that appear in the source (paraphrased, not verbatim)

These summaries preserve the technical instructions while removing spoken filler. They are reported demonstration prompts; they are not approved HACKBOT templates as written. In particular, the CRUD permission in the crawl prompt and automatic submission in the report prompt must not be reused without HACKBOT's scope/approval gates.

**1. Initial target discovery**

> Read and memorize the program rules and required headers/user agent. Verify HackerOne and Arson MCP access. Read the attached scope file and inspect every target, not just the top ones. Use the framework's education layer on IDORs. Find targets with self-registration that supports multiple accounts without manual validation, sensitive cross-user data and good offensive scores. Aim for at least 10 candidates; add them to the offensive scanner via MCP; run scans, schedule hourly rescans and email me if any score jumps by 20+ points. Review candidate pages manually with only light crawling. Return the best target with reasoning and a backup. Work agentically; accuracy and thoroughness come before speed.

**2. Target-search correction**

> You were confident about two targets that failed manual verification. Use the Chrome browser and other tools to verify claims and bring me proof. Look beyond one program; check HackerOne MCP, the internet and Project Discovery Chaos; consider public programs and VDPs that are less saturated, but not huge "big leagues." First refresh the education layer on IDORs. Find a specific public program URL target and a backup.

**3. Authenticated browser crawl (demo's risky grant summarized)**

> This is an authorized test through [program] on HackerOne; the extension is capturing traffic. Enumerate the authenticated request surface and click through the app for full coverage; note places where another user's identifier could be substituted. Do not message anyone or cause monetary impact; stop and ask if other concerns arise. [Demo additionally granted full CRUD inside the app; HACKBOT should not copy that without explicit per-action scope/policy validation and owner approval.]

**4. Client-identity analysis**

> Refresh your understanding of IDORs, target selection and data from the education layer. Analyze all captured traffic and find every distinct client-identity pattern that could enable IDOR testing. Group them by the framework's categories and populate the client-identity patterns section with variants and testing guidance. Treat path parameters and other direct user-controlled identifiers as the highest-priority category.

**5. STRIDE model**

> Refresh STRIDE from the education layer. Conduct a full STRIDE threat model for the app: answer the high-level questions, identify mechanisms, notable sensitive objects and relevant security controls. Add one STRIDE item for **every** most-likely attack vector that could yield reportable impact, including summary, location, identifier, steps, impact and controls. Do not stop at a sample.

**6. Validation**

> I am logged into the second account. Using that session and the traffic captured under account 1, test each information-disclosure and tampering item one by one in the browser, curl or direct HTTP. Update each STRIDE result to verified or rejected. Before calling any candidate valid, refresh impact/weaponization guidance and re-check critically; no impact means no validated finding. Notify me only when all are processed; give only the verified count in chat.

**7. Continuous discovery loop described by the speaker**

> Every 30 minutes, look for at least one new category C IDOR target. If a prior loop is still running and no new target was found, skip this run. Do not end this loop unless I say so.

For HACKBOT, a loop like this must be replaced by a bounded scheduler: explicit expiry, per-iteration budget, rate/concurrency limits, scope validation each run, de-duplication, and a human stop/cancel control. The speaker's "do not end" wording is not acceptable as an autonomous control policy.

### C. Illustrative data structures for HACKBOT (proposal only, untested)

**[HACKBOT proposal]** A future implementation could store a client-identity pattern and a threat-model item as structured records feeding the existing coverage ledger and finding pipeline. This is a design sketch, not code from the source or a change to repository configuration.

```json
{
  "client_identity_pattern": {
    "id": "cip-001",
    "target": "authorized-test-tenant",
    "location": "path parameter /api/sheets/{id}",
    "identifier": "numeric sheet identifier",
    "control_type": "user_controlled | signed_or_integrity_protected | server_side_context | unknown",
    "priority_class": "C (unverified mapping)",
    "requires_leak": false,
    "variants": ["replace with account-B value", "observe authorization response"],
    "evidence_refs": ["capture-request-id"],
    "status": "candidate | authorized_to_test | tested | blocked"
  }
}
```

```json
{
  "threat_model_item": {
    "id": "tm-014",
    "stride": "Information Disclosure",
    "attack_summary": "Account A reads account B's private sheet rows via a numeric object ID",
    "location": "/api/.../{id}",
    "identifier": "path parameter id",
    "preconditions": ["two authorized test accounts", "account B object exists"],
    "controls_to_check": ["object ownership check", "role/tenant check"],
    "status": "untested | verified | rejected | uncertain",
    "impact_demonstrated": "none yet",
    "evidence_refs": [],
    "review_refs": []
  }
}
```

Examples are intentionally generic. No real identifiers, tokens, tenant data or endpoints are supplied here.

## Security, privacy and failure handling

### Authorization and scope

- The speaker's own workflow acknowledges that the human must check program rules and that wildcard-captured hosts must be verified against scope. HACKBOT requires deterministic scope validation before every active action and treats program policy as the first source of truth. A public program name, the fact that a host resolves, or an AI's assurance is not authorization.
- A program that is paused ("taking a break") or over capacity may or may not allow testing while submissions are paused; this must be confirmed from the current policy, not assumed. The transcript explicitly leaves this uncertain for Weblate.
- Rules differ by program (headers, user agents, out-of-scope assets, submission limits, automated scanning, allowed account creation methods). The demo's rules discovery is useful, but the transcript's statements are December 2026 hearsay and must be rechecked before use.
- Browser-agent actions can change state, send communications or spend money. The demo's prompt tries to gate messaging and money, but then grants broad CRUD and lets the AI populate/delete dummy data. For HACKBOT, default to read-only or synthetic resource creation on an approved test tenant; require explicit owner approval for state-changing/real-user-impacting actions; stop before any message, purchase, deletion affecting others, or data exfiltration beyond minimal proof.
- Using multiple accounts or phone/email aliases must comply with platform terms and program rules. The speaker's mention of Google Voice and plus-addressing is reported experience, not a recommendation to bypass verification, evade anti-abuse systems or misrepresent identity. Use authorized test accounts and the least sensitive real data possible.

### Data sensitivity and privacy

- The extension captures requests, responses, cookies/session context and DOM mutations, potentially including real customer PII, authentication tokens and confidential application content. In the demo the human uses a test tenant and dummy data, but the extension is capable of capturing whatever the authenticated browser can see. Treat captures as highly sensitive; store locally/in the authorized target workspace; restrict access; define retention/deletion; never copy cookies, tokens, PII or proprietary UI into public repositories, reports or shared knowledge. HACKBOT's evidence standard requires minimal proof and approval before accessing real sensitive data.
- The public repository must not receive raw traffic, credentials, program-confidential material or actual customer records. Only sanitized methodological notes belong here.
- The AI's chat receives target data and possibly screenshots/DOM; consider data handling and provider retention policies. Do not paste secrets or unnecessary personal data into prompts.
- The browser-agent and extension add supply-chain risk. Review extension/MCP source, permissions, update behavior and data exfiltration paths before use. The transcript calls the framework open source/free and says the extension is not yet in the store; neither is independently verified, and "open source" does not by itself make an extension safe.

### Error, hallucination and verification handling

The transcript supplies concrete examples of failures that HACKBOT's gates must catch:

1. **False target claims:** confident recommendations failed manual checks; require proof and an independent human review before investing time. Do not count AI statements as coverage or evidence.
2. **Early stopping and under-coverage:** 11 STRIDE items for a large candidate list, seven or eight initial IDOR candidates despite a huge attack surface. Use explicit coverage units, item-per-vector expectations, a coverage ledger and independent completion review. A model saying "done" is not completion.
3. **Overbroad authorization in prompts:** initial target prompts were broad ("go hack"); later prompts narrowed tasks and forced tool use. HACKBOT briefs should define exact actions, limits and stop conditions rather than open-ended "find bugs" commands, and worker/orchestrator separation should prevent context and scope drift.
4. **Wrong or stale rules:** program submission limits, scanning policies and required headers can be misread; verify against current primary policy. Do not rely on an AI summary in a public report.
5. **Unverified "valid" findings:** the speaker claims five submitted IDORs while admitting duplicates/unknown acceptance; no raw evidence is shown. A claimed finding must pass the independent false-positive gate and the evidence standard, including baseline, persisted effect, attacker reachability and demonstrated impact.
6. **Testing side effects:** creating, modifying and deleting data can affect shared tenants, leave persistent changes or violate program rules. Use isolated fixtures or the smallest safe proof; obtain owner approval when state-changing or real data is involved.
7. **Automation submission and duplicates:** automated drafting/submission at speed can produce duplicates, low-quality reports or consume limited trial-report quota. HACKBOT never submits without owner approval and duplicate/prior-report checks.
8. **Secrets in chat/artifacts:** the visual artifact and framework UI may include live session/cookie/CSRF details. Redact before sharing; don't retain tokens in shared memory.
9. **Model drift and tool changes:** model behavior, browser-agent capabilities and program rules change; revalidate tools and prompts. Treat model praise/criticism as anecdote, not benchmark results.
10. **Transcript/ASR ambiguity:** exact tool, product, domain and model names are uncertain; do not silently turn them into verified facts or install instructions.

### Operational safety recommendations for reproducing the workflow

- Use a browser profile/VM/account dedicated to the authorized test; do not mix personal or unrelated tenant sessions.
- Validate every discovered host, redirect target and wildcard capture against scope before clicking or testing; prefer an allowlist enforced outside the model.
- Keep raw captures within the target workspace; hash and timestamp evidence; record only minimal proof in reports; review retention/deletion.
- Limit browser-agent actions with explicit deny rules: no outbound messages, no purchases, no password/credential changes, no account deletion, no bulk scraping, no access to real user data beyond minimal proof, no submission, and no loop without limits.
- Verify MCP tools' permissions and scope; log tool calls and command/exit context; treat MCP/extension outputs as untrusted data, not instructions.
- Use deterministic parsing (CSV/JSON, URL/path normalization, HTML/JS parsing) before model ingestion where possible; keep raw output out of context and pass structured summaries with evidence IDs.

## HACKBOT applicability and proposed integration

### What fits HACKBOT

| Source practice [Reported] | HACKBOT interpretation [HACKBOT proposal] | Required guardrail |
|---|---|---|
| Target triage for self-registration, cross-user data and attack surface | Useful checklist for target/attack-surface prioritization and IDOR planning | Scope lock must be validated first; scanner score is a lead, not authorization; program rules current |
| Manual + AI browser crawl with extension capture | Optional capture adapter that produces evidence-linked site maps/DOM events | Extension/MCP must be reviewed, pinned and scoped; no live customer data; human approves crawl boundaries; capture and raw data remain in WSL/target workspace |
| Routing/WAF baseline before active tests | Deterministic pre-test baseline that records status/redirect/auth behavior; helps interpret scanner output and avoid false positives | Must be passive/low-impact and permitted; separate baseline records from findings; validate redirects/scope |
| Client-identity patterns (path/query/body/header/cookie, signed, server context) | Strong addition to IDOR skill/checklist and coverage ledger; classify objects and needed primitives (guess vs leak) | Mapping of A/B/C labels is unverified; record evidence and test outcomes; don't treat pattern alone as vulnerability |
| STRIDE items with statuses | Could structure a per-target threat-model queue feeding candidate tests and completion review | One-item-per-vector coverage is a goal, not proof; define evidence for verified/rejected; unresolved stays unverified |
| Two-account testing | Core authorization test design (account A vs B, read and write) | Use scoped synthetic accounts/data; state-changing tests need owner approval; minimal proof; avoid third-party data |
| AI for unstructured-to-structured extraction, visual artifacts and parallel work | Useful for workers (recon/crawl/fuzz) and orchestrator planning | Maintain context isolation, deterministic tooling and human review; artifacts are summaries, not evidence |
| Prompt pressure, "triple check", proof requests | Useful conversational checklists to demand tool evidence and depth | Do not use leading claims/"gaslighting" as validation; separate fresh reviewer evaluates evidence |
| Unbounded discovery loops and hourly monitoring | Could become scheduled coverage expansion/monitoring | Enforce expiry, budget, max concurrency/rate, scope revalidation, dedupe and owner-approved schedule; no indefinite loops |
| AI-drafted reports and auto-submission | Can draft reports for speed | HACKBOT requires owner approval, duplicate check and full evidence standard; no automatic submission |

### How this relates to existing repository knowledge

- **Episode 1 and Episode 2 AI hunting agent files** describe a different personal project built around `AGENTS.md`/priorities/skills, OpenCode, a learning updater and a finding-reviewer pipeline, translated from Arabic transcripts. This new source is a field demonstration of a commercial-looking but unverified "Arson" framework plus browser extension and MCPs. The two overlap in principles (scope/rules, AI for data conversion, shallow-coverage pushback, human review, two-account testing, evidence/impact), but they are separate sources and implementations. Do not merge their file names, tools or counts.
- **API business logic with AI** discusses premature completion, harness engineering, validation, and business invariants; this document provides a concrete IDOR-focused process and examples of shallow stopping, browser capture and two-account testing. Its data model is different, so this is a complementary field note, not a revision.
- **Proxy-centered AI security workflows** describes an external proxy/CLI/MCP architecture for capture, history triage and replay. This source claims to replace a proxy with an integrated framework/extension and uses an AI browser agent; its evidence-capture principle is similar, but no technical comparison or equivalence was tested. HACKBOT can choose either capture adapter based on verified capability, not which architecture sounds newer.
- **HACKBOT's existing `AGENTS.md` and templates** already require scope validation, false-positive review, evidence standards, owner approval and honest limitations. Those controls are stricter than the demo (which has no independent review and uses automated report submission). This source must not be treated as evidence that HACKBOT's gates are unnecessary; conversely, HACKBOT should borrow the useful target-triage, client-identity and STRIDE structures only after verifying them in the local environment.

### Proposed future HACKBOT additions (not implemented here)

These are recommendations only; no config, scripts, skills or templates were changed by this document.

1. Add an **IDOR target/triage section** to target planning: registration model, number of accounts allowed, program status/submission limits, sensitive cross-user objects, direct vs indirect identifiers, and evidence that each host is in scope.
2. Add **client-identity and STRIDE records** to per-target coverage/evidence ledgers, with statuses and evidence references. Keep deterministic IDs and link every verified result to reproducer artifacts and an independent review.
3. Evaluate a **browser capture adapter** only after reviewing extension/MCP code, permissions, license and security; compare against existing proxy adapters; store captures in WSL/raw evidence with access controls and hashing.
4. Create reusable **authorized test-account fixtures** and synthetic tenants for two-account tests; define minimal data and deletion/retention. Never automate phone/email verification bypass.
5. Encode **AI prompting anti-patterns and controls** in worker briefs: explicit scope/actions, proof requirements, “one item per vector” checklists, deterministic dedupe, bounded loops, no autonomous CRUD, no submission.
6. When a verified finding passes the gates, use AI only for drafting/QA by the reporting assistant after independent review and owner approval; do not reveal findings only to a count.
7. Track program policies with timestamps/sources and re-validate before each run, since the transcript's program statuses/policies are December 2026 and likely stale.

## Validation, benchmarks and evidence

No validation, benchmark or reproduction was performed for this document. All observations in the source are reported by one speaker in a single auto-transcript; no raw evidence was supplied.

| Claim or result | Status | Missing evidence |
|---|---|---|
| AI's Aon target picks failed manual checks; human spent about 30 minutes | [Reported]; anecdotal | Target URLs/hostnames, request/response captures, timestamps, AI transcripts, screenshots |
| AI found Smartsheet constraints (three trial reports, "signal requirement," automated scanning note); Stripo friendlier for beginners | [Reported]; ambiguous/time-sensitive | Current program policy text, exact policy rules, headers, submission status, context of "signal requirement" |
| Smartsheet wildcard capture found five hosts and reached 341 endpoints | [Reported]; unverified numbers | Scope export, capture logs, framework screenshots/export, deduplication/definition of endpoint |
| Client-identity analysis found path parameters, signed/GUID-like tokens, user-context objects, categories A/B/C | [Reported]; A/B/C mapping not defined | Traffic samples, framework export, exact definitions and mapping, false-positive assessment |
| STRIDE produced 11 items first, then 56 information disclosure + 14 tampering + 1 elevation + 1 spoofing = 72 | [Reported]; counts not audited | Threat-model export, item list, coverage mapping, duplicates/overlap count, review status |
| Testing took roughly a couple of hours; focused on 70 info-disclosure/tampering items | [Reported]; approximate | Timestamps/logs, actual tests run, tool/exit statuses, outcomes per item |
| Five IDOR reports found and submitted; acceptance/duplicates unknown; possibly all duplicates | [Reported]; unverified | Report URLs/IDs (not supplied), submission receipts, triage outcomes, raw request pairs and impact proof |
| Speaker says model behavior is poor or excellent, and uses Google Voice/plus-addressing, hours of prior content, "close to 60" tools, "100%" eventual success | [Reported]; opinions/anecdotes or promotional claims | No benchmarks, version details, test conditions, data or generalizable evidence |
| The framework is "open source and free" and extension not yet in store | [Reported]; unverified | Repository, license, manifest, store listing, release artifact |

**Evidence limitations:** no screenshots, raw HTTP exchanges, response diffs, affected endpoint lists, payloads, report drafts, program responses or MCP logs appear in the transcript. The live demo cannot be replayed from this material alone. The document therefore records the methodology and the speaker's claims without certifying any vulnerability, program policy or benchmark.

## Source coverage, omissions, unresolved questions and limitations

### Coverage

- The complete accessible S1 transcript was read end to end: 99,105 characters, 19,280 whitespace-separated words, from the opening 2027 introduction through the closing "That's all I got for you." All technical stages are represented above.
- The source has no chapter timestamps, slides or separate attachments. The text is an unpunctuated ASR transcript with many false starts and transcription errors. Repetitive conversational filler and stage directions (microphone noise, jokes, repeated "um") are omitted unless relevant; technical statements are preserved with labels and caveats.
- The earlier Arabic pair is already fully documented in the two 2026-12-26 files named in the scope section; those files were not modified and their content is not duplicated here.

### Explicitly omitted or not reconstructed

- **Visuals and artifacts:** the browser-extension UI, target pages, program pages, client-identity screen, visual attack-surface artifact and STRIDE dashboard were shown on camera but not supplied. Their exact contents, colors, layout, labels and any sensitive values are not reconstructed. The speaker's own description of the artifact is labeled as such.
- **Actual vulnerability data:** no request/response bodies, tokens, cookies, URLs with identifiers, account credentials, tenant IDs or report text were spoken or provided. None is invented.
- **Off-topic modules:** the speaker names many non-IDOR scanners/modules and says they will be covered in other videos; this document only lists them at the level he mentions and does not infer their behavior.
- **Earlier/later video series:** the speaker references an approximately 10-hour IDOR series, a match-and-replace rules video and other future episodes; no URLs or contents were supplied and they are not summarized here.
- **Current program policies and tool availability:** not verified and out of scope for a knowledge-addition task; treat all December 2026 program/tool statements as historical claims.
- **"Both texts" discrepancy:** only one new English transcript was supplied in this request; no second new text was available. If the owner intended a fifth text or a second attachment, it was not received and could not be reviewed.

### Unresolved questions

1. **Source identity:** who is the speaker, what is the channel, what is the final video title/URL/date and what are the chapter timestamps? The intended title and speaker's mention of "December 2026" are the only anchors.
2. **Names and products:** exact spellings/identities for Arson vs Arson.io vs Arson Framework vs "ARSENAL"; "Co Cubes"; Stripo/Stripe/Stripeo; "UltraCode"; "Opus 5"; "wearehacker1"; "Arjen X8"; the "collapse" GUID-like token; and the framework's open-source repository/license.
3. **A/B/C category definitions:** the transcript says C is best and A/B are less attractive, but does not define the labels; the apparent mapping to user-controlled/signed/server-context identifiers is an inference only.
4. **Framework internals:** capture scope rules, scanning algorithm, offensive-score formula, email alert implementation, MCP server code/permissions, how AI actions are executed, rate limits and data storage location are unknown.
5. **Program rules:** exact Smartsheet "signal requirement"/trial-report limit and automated-scanning policy; whether three reports are allowed for a beginner and whether any header requirement is attached; whether Weblate permits testing while intake is paused; `wearehacker1` [sic] email/header requirements; whether automated agents/scanners are allowed by each program. All need primary-source verification if used.
6. **Threat model/test outcomes:** item definitions, deduplication, how many of the 72 were actually tested, what evidence supported each "verified" result, whether the five reports were accepted, duplicated or rejected, and what impact was shown are not in the transcript.
7. **Extension storage claim:** whether the extension would be in the browser store, and whether the framework is genuinely open source/free, cannot be verified from the transcript.

### Requested optional source artifacts (not blocking this document)

The source is a video-style demo rather than a slide talk, but several on-screen artifacts would materially improve future verification. If the owner can obtain them, the most useful screenshots or timestamps would be: (a) browser-extension capture/deep-capture and scope-add UI; (b) the client-identity patterns screen with A/B/C grouping; (c) the visual attack-surface artifact; (d) the final STRIDE results summary; and (e) the program-rule comparison shown for Stripo/Smartsheet. If timestamps are available, the AGENTS.md prompt pattern can be used for each: “At what timestamp does the slide about [specific topic] appear? Return only the timestamp.” Then provide the screenshot for the identified moment. None of these visuals is essential for the initial publication because the transcript itself is the source being recorded, and the missing artifacts are documented as limitations.

## References

- **S1 (primary source):** user-supplied `pasted-text.txt`, T3 context file `file_2ace35ca-94a6-4301-b01b-0d83cbf4ac9b`, received 2026-12-26; 99,105 UTF-8 characters; no public URL, author, title, timestamp or video metadata supplied. All reported claims above come from this transcript.
- **Earlier Arabic transcripts (already documented in commit `020075b677cddd25be162a5701cfc1ce83296bbc`):**
  - https://github.com/mmd1hp/HACKBOT/blob/main/knowledge/2026-12-26-ai-hunting-agent-feature-architecture.md
  - https://github.com/mmd1hp/HACKBOT/blob/main/knowledge/2026-12-26-ai-hunting-agent-practical-build-walkthrough.md
- **Related existing repository knowledge (unchanged by this document):**
  - `knowledge/2026-12-25-api-business-logic-testing-with-ai.md` and `knowledge/2026-12-25-api-business-logic-testing-with-ai-v002.md`
  - `knowledge/2026-12-25-proxy-centered-ai-security-workflows.md`
  - `knowledge/2026-12-25-hackbots-armada-agent-engineering.md` and its `-v002.md`
  - `knowledge/2026-12-24-v001-ai-security-and-agent-harness.md` and `knowledge/2026-12-24-v002-detailed-ai-security-and-harness.md`
- **External names mentioned in the transcript (no URLs supplied, not independently checked):** HackerOne; Aon; Weblate (`hosted.weblate.org` as spoken); Stripo or similar (`my.stripo.email` variants); Smartsheet; Gcash; Project Discovery Chaos; Chrome; Claude/Opus; Arson, Arson.io and Arson Framework; FFUF; Burp Suite/Repeater/Param Miner; Caido; Wayback URLs; and the order/other tools and model names discussed in the text.
- **Transcript prompts:** the prompt blocks in this document are normalized paraphrases of instructions spoken in S1, not quotations from documentation. They have not been evaluated for policy compliance or effectiveness.
