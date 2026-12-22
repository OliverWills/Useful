# AI-driven development guidebook (DS-930): English digest

Source: Digital Agency (Japan), Strategy and Organisation Group, *AI駆動開発実践ガイドブック: AIを活用した政府情報システム開発の実践的な指針* (AI-Driven Development Practice Guidebook: practical guidance for developing government information systems with AI), DS-930, version 1.0, 17 December 2026. 96 pages, classed as *Informative* (guidance, not a binding standard). Digest made 20 Dec 2026 from the PDF Oliver supplied.

https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/e2a06143-ed29-4f1d-9c31-0f06fca67afc/d6556305/20261217_resources_standard_guidelines_guideline_01.pdf

Reference: https://www.digital.go.jp/en/press/f6c7d91a-85ac-48ce-b5d8-c6dbb2495c79

This keeps every rule, setting and checklist item. Parts that only make sense inside the Japanese government (procurement, outsourcing contracts, budgets, approval forms, named laws) are cut to a line each and marked *(government only)*. Section numbers match the original. Numbers the guidebook calls "setting examples" are examples, not fixed standards.

The guidebook's own caveat: it reflects the technology available when written, AI tools change fast, check each tool's official documentation, and it neither endorses nor bans any product.

## 1. Thinking and rules

### 1.1 Introduction

**1.1.1 Background and purpose.** Generative AI and AI coding agents (tools that take a developer's instructions and plan and carry out work themselves: reading and writing files, running commands; for example Claude Code, Gemini CLI, Codex CLI, in a terminal or an IDE) now help across the whole development process, not only code completion. Terms used throughout:

- *AI tool*: any tool or service that uses generative AI.
- *AI development tool*: an AI tool used for software development (completion, AI review, test generation, coding agents).
- *AI coding agent*: an AI development tool that plans and acts on its own.

Used well, agents give working output early, so feedback comes sooner, rework drops, and small teams can build more. Token costs are new, but saved effort can be reinvested in security, quality and features. The risks are new too: handling of input data, accuracy of output, copyright, security, accountability. Attackers also use AI, so AI should be used for defence in every phase, finding vulnerabilities early. The aim is not to restrict AI but to use it "fast, safely and explainably" under proper governance.

**1.1.2 Where it sits.** It sits under the government's unified cybersecurity standards and the binding documents DS-100, DS-310 and DS-920 (the generative AI procurement and use guideline). If they conflict, those win. Using an AI coding tool counts as using a generative AI system, so DS-920 always applies. *(Government only: Gennai, the government AI platform, has its own standard that takes precedence.)*

**1.1.3 Scope.** Applies to planning, building, running and improving systems with AI, including just one phase (for example maintenance only). Examples in scope: new systems; extending or changing existing ones; internal tools; prototypes and proofs of concept, however small; test code and automation scripts; using AI for vulnerability testing; document-only work such as requirements and research. Someone building a small tool for their own work (a spreadsheet macro, a simple script) mainly needs 1.3. Maintenance changes and support work (drafting incident or enquiry responses) are in scope. **Letting AI operate production (applying changes to production, touching production data) is out of scope: coding agents are not given production rights (see 2.3.1).** Tool approval and input restrictions (1.3) apply to every use of AI. Logging and deliverable management (1.4.3, 1.5) mainly apply when AI output goes straight into a deliverable; lighter use (drafts, research) can keep lighter records.

Needs special care before starting: systems handling the national ID number (check the law first), and systems handling sensitive personal data such as medical history (check the information classification first, table 7). Out of scope entirely: state secrets and national security information. *(Government only: outsourcing is governed by the contract, see 1.4.2.)*

**1.1.4 to 1.1.5 Structure and readers.** Part 1 is principles and rules, part 2 is worked examples and checklists, part 3 is appendices. A table maps roles (all staff, project manager, developer, security, procurement, AI lead, legal) to the sections to read first.

**1.1.6 How to use it.** Don't apply it word for word: adapt it to the organisation's size, stack and work. Numbers (test coverage targets, change-size thresholds) are examples. Rules that come from higher standards cite their source. The baseline safety rules (a human checks and decides on AI output, credentials are protected, permissions are kept to the minimum) are stated as firm rules; everything else is recommendation. Organisations without a version control repository: see 1.5.

### 1.2 Purpose and principles

**1.2.1 What AI-driven development means.** AI (mainly coding agents) does most of the doing across the whole lifecycle, and people check and decide. AI is a collaborator, not a code generator, but its code and proposals must always be verified (AI review and tests count as part of verification), and a person takes responsibility for adopting, fixing or rejecting them. Occasional IDE completion or chat isn't the core of AI-driven development, but section 1.3 still applies to it.

Two cases:

- **Systems without AI inside**: AI is only the means of building.
- **Systems with AI inside** (including building AI agents): also consider output uncertainty, prompt injection, quality of the data the AI reads, inference cost and responsibility for output. DS-920's rules for AI systems apply as well.

Either way, quality assurance, security, operability and maintainability of AI-written code are required.

What AI should do:

- research and sorting: similar cases, ambiguities in requirements, existing code, impact of a change
- generation: repetitive code, drafts of tests, docs and specs, refactoring
- comparison and proposals: design alternatives and trade-offs
- verification support: code review, test cases and edge cases, checking from a different standpoint from the implementer, finding vulnerabilities rule-based tools miss, impact analysis and fixes for known vulnerabilities
- operations support: summaries of change impact, draft incident and enquiry responses

AI findings include false positives and misses, so a person decides, and AI review does not replace a third-party vulnerability assessment (1.6.6).

What people must do:

- talk to users and stakeholders
- own security, legal compliance and ethical judgement
- make the final architecture decisions
- answer for the quality of deliverables
- check what AI produced and decide whether to adopt it

For anything not listed, the project manager decides based on impact and risk, and a person is responsible.

**1.2.2 Four principles.**

| Principle | What it means | Target state |
|---|---|---|
| 1. Safety first | Security, privacy and legal compliance come first | AI is used in a controlled environment that accounts for AI-specific risks: agent permissions, prompt injection, external connections, credentials (2.3) |
| 2. Human-centred | AI does the work; a person checks results and key decisions (human in the loop); final judgement and responsibility always sit with a person | Staff can tell what to hand to AI and what to decide themselves |
| 3. Quality-oriented | Quality expected of a government system is kept when AI is used | Quality at least as good as before AI |
| 4. Continuous improvement | Lessons and cases are collected, shared and improved on | A working plan-do-check-act cycle |

**1.2.3 Related standards.** *(Government only: a table mapping the unified standards, IT procurement agreement, DS-100, DS-310, DS-920, DS-200 security by design, DS-202 CI/CD security, DS-203 supply chain risk, DS-221 vulnerability assessment, DS-222 log collection, DS-121 agile, DS-670.1 usability to the sections that use them.)*

### 1.3 Which AI tools and what information

**1.3.1 Approved tools.** Most AI tools (except ones that run only locally) are cloud services, so each needs approval under the organisation's cloud-service process, even for trials. Local-only models also need approval as installed software. Unapproved cloud services must not be used for work. Some approved tools are cleared for confidential information; others only for public (class 1) information. Class 2 information, which includes non-public designs and source code, may only go into tools cleared for confidential data.

Things to check before approving an AI tool (examples):

- the contract confirms input data is **not used to train models**
- for confidential data, the service meets the organisation's standard (in Japan, ISMAP registration; registration is a prerequisite, not a guarantee, and AI-specific points like training use aren't covered by it)
- where input is processed and stored (country, region) is known
- it is used through an **organisation-managed account** (business plan, or via a cloud platform), not a personal one
- the organisation controls users, admin rights, authentication and access, and can **suspend a user or the service** if something goes wrong
- an admin can see where inputs, outputs, chat history and uploaded files are kept, for how long, and **delete them** (records that must be kept follow 1.4.3)
- the conditions under which the provider or its subcontractors can see input (for example, temporary retention for abuse monitoring) are known
- the model provider and subcontractors are known, and for multi-model services, which models are allowed

Re-check approved tools whenever terms, data handling, models or features change, and periodically (example: **every 6 months**).

Example connection routes, not endorsements: Claude Code via Amazon Bedrock (Tokyo), Anthropic Team or Enterprise, or Bedrock pay-as-you-go; Gemini CLI via Vertex AI (Tokyo), Workspace Enterprise; Codex CLI via Azure OpenAI (Japan East). The region connected to and the region that runs inference can differ (1.8.2). Unlisted tools can be used once approved. Personal accounts (personal ChatGPT, Claude Cowork and so on) are not allowed for work; even approved tools should use organisation accounts. For tools that store data abroad, weigh foreign law and seizure risk. *(Government only: DeepSeek-style services need advice from the national cybersecurity office and the Digital Agency; supply-chain advice under the IT procurement agreement.)*

Rules for users of approved tools:

- use the organisation's account, tenant, workspace and repositories; never share an account; use the organisation's sign-in and **multi-factor authentication** where available
- don't use AI accounts or API keys you got yourself
- don't change data-handling settings (switching to external models, training use, history retention, sending feedback or usage data to the provider, public links, chat sharing) without permission; admins should lock them where possible
- new features that change where data goes, how it is kept or used for training, connections to outside services, or how far the AI acts on its own (connectors, agent features) are **not used until approved** (see 2.3.3 for connectors); other new features are covered by the 6-monthly review
- AI features built into document or project tools are treated the same way; check which pages, tickets or repositories they can read and don't grant more than needed

**1.3.2 What may and may not go into AI.**

| Class | Definition | Into AI? | Examples |
|---|---|---|---|
| Class 1 | Would not be withheld under freedom of information | Yes | Published laws and rules, open data, published designs |
| Class 2 (confidential) | Likely to be withheld | Only into approved tools cleared for confidential data | Personal data, unpublished workflows and designs, non-public source code, contract and budget details |
| Class 3 (confidential) | Must be handled as a secret document | Never (out of scope) | State secrets, diplomatic secrets, cabinet material |

1. **Class 2 tools.** Consumer services you join by accepting standard terms cannot take confidential data. Only tools contracted individually, with conditions checked (no training on input, storage location, access control) and cleared by the security officer.
2. **Personal data.** Only what the purpose needs. Leave out unneeded fields and mask the rest. **Masking must remove the data** (delete or replace characters), not cover it with a shape or black highlighting, and check the content before input. Whether input counts as disclosure depends on the service's terms, so consult the privacy lead. National ID numbers are never entered. Sensitive personal data (race, beliefs, medical history, criminal record) and identifiers (passport, driving licence and pension numbers) need careful judgement.
3. **Unclassifiable information.** If you can't tell its class or whether it may be entered, **don't enter it until you can**.
4. **Work in progress at a contractor.** *(Government only: set in the procurement spec.)*
5. **Other projects' information.** Follow any handling restrictions, including on AI input. If none are stated, check the confidentiality agreement, then ask the source. Never use work information to train AI or for other projects. AI can read whatever the user can, so narrow sharing and what the AI is pointed at; having access doesn't mean AI use is allowed.
6. **Controlling what the AI can reach.** AI will do anything within what it's allowed. **Anything a coding agent can read counts as information that may be sent to the AI.** Limit readable folders and repositories to what the task needs; copy only the needed files out of synced document folders into a working folder. The organisation or project should define the files and outside systems the AI can reach and the credentials and rights the agent uses, and **should not let the agent act on its own in an environment where those limits can't be enforced** (2.3.1, 2.3.2). If unsure, ask security.
7. **Secrets in code.** Design code so API keys and passwords aren't in it. Block AI access to `.env` and other files that hold credentials. **Never paste passwords, private keys or access tokens into a prompt.**

### 1.4 Responsibility and governance

**1.4.1 Who is responsible for what.** Using AI doesn't move responsibility for deliverables. Roles can be filled by existing teams; no new body is needed.

| Role | Main duties |
|---|---|
| Chief AI Officer | Sets and revises the organisation's AI use rules, receives incident reports, runs training |
| Security reviewer | Assesses and treats security risks of AI use |
| AI lead | Keeps the list of approved tools, answers questions, trains staff |
| AI environment admin | Decides in advance which AI services, models, connectors, uses and conditions are allowed; checks data location, retention, training use, authentication and rights; implements input controls, outbound-traffic controls, least privilege and audit logs; **regularly reviews connectors, service accounts, tokens and extensions**; suspends, blocks or revokes on abnormal or improper use |
| Programme office *(government only)* | Reviews AI use across projects, shares lessons |
| Project manager | Makes sure the project keeps the rules, owns the AI usage log, answers for all deliverables including AI-made ones |
| Developer | Keeps the rules, uses AI output responsibly, answers for any AI code they adopt |

Accountability: "the AI wrote it so I didn't check" and "the AI said it was right" are no excuse. When staff build it, the developer and project manager answer for the quality, security and function of AI code. *(Government only: contractors stay fully liable whatever their AI does, and the client's approval of AI use guarantees nothing; write both into the contract.)* After release, name who owns the business and technical side, and **when people change, hand over where the agent config files, prompts and AI usage logs are**.

**1.4.2 Applying it to contractors.** *(Government only: AI use by contractors is set by the procurement spec and contract: the client prepares rules before tendering, the contractor applies for approval of each tool, changes need re-approval, subcontractors are bound too, usage is reported, and on contract end data is deleted and deletion confirmed.)*

**1.4.3 AI usage logs.** Inputs, outputs and access history are logged to the extent the organisation requires. If a tool can't produce logs, say so and propose another way when applying to use it. Record per unit of work (task or pull request), not per prompt:

- date and time, user ID, tool and model
- a one or two sentence **summary of what the AI was asked to do** (for example "told it to add input validation to the X API"), without confidential details. A hash alone isn't enough. The full prompt may need keeping to investigate indirect prompt injection (attacks through content the AI reads)
- the highest information class entered (can be recorded automatically if each environment is fixed to a class); if personal data was entered, say so and what masking was done
- a summary of the output, including whether it was adopted
- project, pull request number or commit ID
- for agents acting on their own: the commands run, connector calls made, and which operations a person approved

Automatic records from the tool or platform (for example Bedrock), git commits, pull requests and tickets can stand in for some of these. Classification can't be automated; tools that detect personal data or credentials only help the pre-input check.

Suggested record levels:

- low-risk use such as completion: tool, model, related pull request
- use that shapes design or spec decisions: plus a summary of the exchange the decision rested on
- use involving confidential data: plus the class entered and the measures taken
- agents changing files or running commands: plus the execution record and the record of human approvals

With high-sensitivity data or wide agent rights, pick tools and settings that record which files the AI read, which commands it ran and where it sent traffic.

Retention:

- **period**: the same as the related project records; AI use doesn't get its own period
- **place**: an organisation-managed repository or log platform; **never only on someone's own machine**
- **tamper-proofing**: changing or deleting needs admin rights and a recorded reason
- **don't multiply sensitive data**: if prompts and outputs themselves are kept, keep only what's needed and restrict access
- **keep conversation history**: if the tool saves history locally and auto-deletes it, lengthen the retention or collect it centrally (for Claude Code, `cleanupPeriodDays`, see 2.3.2). If the platform logs everything, assume the logs contain whatever the AI read, and classify, restrict and time-limit them accordingly

**1.4.4 Improper use.** Examples: using an unapproved tool, entering confidential data without approval. On discovery, **stop using the tool, report to security, and work out the impact**. If it's a security incident (including a possible leak), follow 1.4.5. Missing records and other unmet recommendations: the project manager asks for improvement. *(Government only: contractual remedies and cost recovery from contractors.)*

**1.4.5 Incidents with AI-specific risk.** Information-security incidents follow the organisation's incident procedure; AI-specific risk cases follow the Chief AI Officer's procedure; where both apply, the security procedure leads.

1. **Contain at once.** Stop using the AI tool. Where needed, suspend accounts, API keys and connectors to stop further sending or spread. **Preserve evidence**: don't delete or change sessions, prompts, outputs, logs or history on your own judgement.
2. **First report** to your manager and security.
3. **Escalate.** Security judges severity, whether it's an AI-specific risk case, whether to tell the Chief AI Officer and whether to stop the project.
4. **Record** in detail when, into which AI tool, and what was entered. If it happened in a cloud service, report it to the provider and ask them to investigate.
5. **Legal reports and notifying people.** If personal data leaked or may have, work with the privacy lead; where the law requires, report to the data protection regulator and notify the people affected. *(Japan: preliminary report promptly, final report within 30 days, or 60 days if malicious.)*
6. **Help the investigation** (digital forensics; get data from providers if needed).
7. **Prevent recurrence.** Report the cause analysis and fixes.
8. **Resume** only after security confirms it's safe.

Examples of AI-specific risk cases (respond to suspected ones too):

- use of an unapproved tool, model or user
- unapproved information entered into AI (confidential data, ID numbers, sensitive personal data, **credentials**)
- data handled against the approval terms (training use, retention)
- a vulnerability or bad processing from AI-written code causing harm in production, or the risk of it (caught in review or testing, it's ordinary quality control, not an incident)
- **an agent doing something unintended: updating production, sending data out, deleting files**
- API keys or tokens published or leaked by mistake
- unapproved connectors (MCP servers and the like), excessive rights, unusual API use (bulk calls, unexpected destinations)
- a deliverable that may infringe someone's rights
- in systems with AI inside, discriminatory, inappropriate or false (hallucinated) output that harms users
- any of the above at a subcontractor

### 1.5 Managing deliverables

**1.5.1 Principles.** With AI, **agent config files and prompts are deliverables too**, alongside the code. The master copy of everything should live in an organisation-managed version control repository. Work in local clones is fine, but **commit and push at each break in work; don't leave work only on a local machine**. No storing or sharing in unapproved cloud storage, and **no personal-account repositories**.

| Deliverable | Where |
|---|---|
| Source code | Organisation repository |
| Shared prompts (project-wide settings, templates) | Organisation repository, in the project |
| Design and spec documents | Repository wiki or approved document platform |
| Test code and test data (**dummy data only**) | Organisation repository |
| CI/CD pipeline definitions | Organisation repository |
| Container images | The organisation's container registry |

*(Government only: what contractors must hand over when they used AI: a list of where AI was used and how it was checked; the tools and models used and when; the quality and security plan and its results; a record of third-party rights (OSS and licences); agent config files, prompt templates, AI procedures and checklists, generation settings and RAG build steps. Conversation history that shaped the client's decisions is handed over; the rest is kept for a set time and produced on request.)*

Repository rules:

- **changes go in only after someone else reviews them** (branch protection; see 2.3)
- **no hard-coded API keys or passwords**; use a secrets manager
- keep the repository for the retention period after the project ends

Environments and sharing:

- separate development, test and production where needed. **Don't use production data for development or testing**; if unavoidable, mask it and get approval. Check synthetic data made from production data can't re-identify anyone
- no public links, external sharing or web publishing by default. If needed, approve what, to whom, for how long and with what rights, and **stop sharing as soon as the work ends**
- external people get access only to the repositories and pages they need, not the whole workspace; check inherited permissions don't expose more than intended

### 1.6 Security, quality and ethics

**1.6.1 Information security.** Apply defence in depth (prevent, detect, respond, recover) to every phase. Four security principles:

1. **Least privilege**: AI gets only the information and rights the task needs.
2. **Follow the data classification**: decide before input what may go in and what the AI can reach.
3. **Verify output**: never trust AI output unconditionally; always check it by running it, reviewing it and so on.
4. **Audit trail**: keep the AI usage log (1.4.3) so you can answer an audit.

Credentials (API keys, tokens, private keys, certificates, passwords, connection strings) for AI tools, connectors and API links:

- keep them in the designated secrets manager. **Never in plain text** in code, config files, documents, tickets, chat, email or images, and never put them into AI. Settings that stop AI tools reading them: 2.3.2
- **one credential per user, system and purpose**; never shared between people
- minimum rights, scope, lifetime and source addresses
- **revoke** ones no longer needed (people leaving, projects ending) and **review them regularly**
- if one is published or leaked, **don't just delete it: revoke and reissue at once**, and report it (1.4.5)

**1.6.2 Quality basics.** Quality requirements and human responsibility for quality don't change with AI. AI creates two separate risks, to be handled separately:

1. Implementation outpaces verification (speed and volume gap).
2. People lose track of what was built. This can happen even without a speed gap, for example output adopted unchecked, or work that doesn't show in the diff (dependency changes, configuration changes) going unnoticed.

Give verification enough time even when building is faster. Don't just pile on more human checking: define where human judgement is needed based on quality requirements and risk, and automate the rest. Test plans, test-driven development, test automation, requirement traceability and refactoring were always recommended but often skipped; AI makes them cheap, so doing them thoroughly with AI can raise quality above traditional development. AI-written tests and traceability still need human checking.

**1.6.3 Quality assurance methods.** Normal quality management still applies. On top of it:

1. **Define the verification criteria first.** Before building, make requirements, specs and expected behaviour clear and check they're valid, using reviews (static testing), because tests after the fact can't prove the spec was right. Test-first helps: test cases state conditions, actions and expected results precisely, which narrows the gap between what people mean and what the AI understands. AI may draft test cases, but **a person checks the expected results against the requirements and confirms them, and the implementing AI is not allowed to change confirmed test cases**. **Never take the expected result from running the implementation**: that hides spec errors. Person-set expected results are for tests whose correctness comes from the spec (external inputs and outputs, business rules); tests that follow the internal structure are separate and are checked in a way a person can confirm works.
2. **Automate verification as well as implementation.** If only building is automated, checking becomes a formality. Watch for:
   - code written only to pass the given tests' inputs
   - hollow tests that check nothing real
   - tests and code that misread the spec the same way

   The basic answer is to **separate the means of making from the means of checking**, with verification independent of the implementation: held-back test cases not shown during implementation, mutation testing, or a separate verification-only AI designing tests from the human-set expected results. Its findings are AI output too and get human review; it narrows what people must check, it doesn't replace them. Pick methods to suit the system and risk. **Anything decidable by rules, types, expected values or known-good data is checked deterministically** (lint, SAST, type checking, tests, diff comparison). Use AI for semantic review, explaining differences and listing what people must check. **AI judgement alone should not be what passes a quality gate**; a person decides adoption and accepts risk. Logic errors slip past SAST, so combine: property-based tests, fuzzing, bug-hunting review by a different session or a different AI (a person judges its findings), and comparison with known-good data or the old system's output.
3. **Get the human role right.** **All AI output is subject to human checking**, but checking can mean checking how something was generated or checking the checking mechanism (for example, validating how hundreds of test cases were generated rather than reading each). Reading everything isn't required, and checking isn't an end in itself. Because volume makes review a formality, define in advance what people must check, and people decide those. **Key design decisions, accepting open risks and accepting deliverables are human decisions.** For things tests can't show (dependency changes, configuration changes, security, work outside the diff), **the person responsible must be able to explain it**; having them explain is a better check than having a reviewer read and approve. Non-code output (documents, summaries, designs, images) is checked for accuracy, completeness, currency and legality (facts, figures, laws, specs, sources, licences). **Nothing AI-made goes into production, public release, external answers, decisions or final official documents before a person has checked it.** Scale review to risk: for example, changes touching personal data, authentication, security or billing get more than one reviewer; small changes get one.
4. **Existing standards become machinery.** Design standards, coding rules and shared environments still apply, but turn them from documents people read into things built into the workflow:
   - mechanically checkable rules are **enforced automatically by lint, CI and hooks, not left to the AI's judgement**
   - standards live in the repository as the master copy and are **referenced from the agent config file**
   - people write and change the standards and approve exceptions

**1.6.4 Measuring quality.** Don't judge AI by speed or volume alone: if waiting for review, rework or bug fixing grows, nothing improved. Output trends shift with tool, model and prompts, so observe continuously. Useful measures:

- lead time overall and per phase
- throughput and queues in building versus verifying
- defects found by testing, and how effective the testing is
- rework, escaped defects and incidents
- time people spend checking (also shows whether QA itself has become a burden)
- AI cost (tokens, licences) and total effort

At minimum, keep collecting **lead time, review and verification effort, rework, escaped defects (bugs found after release) and AI cost**, and compare with before AI or similar projects. In a proof of concept, set a no-AI baseline and compare total effort including prompt tuning, reruns, human fixes and rework. Watch trends and collect automatically through CI. If checking falls behind, make prompts and criteria sharper or generate less at once, so review stays real.

**1.6.5 Quality targets (setting examples).**

| Aspect | Example target | How checked |
|---|---|---|
| Functional correctness | 100% conformance to spec | Tests, running it |
| Security | Each OWASP Top 10 item addressed; no SAST findings | SAST plus security review |
| Coverage | Branch coverage 80%+ (critical modules 90%+), set per project | Coverage tool |
| Coding rules | Follows organisation and project rules | Lint plus code review |

New builds: set targets from these. Changes to existing systems: target the changed code and raise it step by step. Short proofs of concept: agree interim targets, but **never skip secret scanning or SAST**. AI makes tests cheap, so higher targets are reasonable.

**1.6.6 Vulnerability testing and known vulnerabilities.**

1. **Third-party vulnerability assessment**, with or without AI, by a qualified vendor: platform (cloud config, servers, OS, middleware), web application and API, and mobile app assessments, each **when built or extended, and periodically**. Act on confirmed findings by their risk level whether or not they're on the known-exploited list.
2. **Known vulnerabilities.** Keep matching the SBOM of OS and middleware in servers and container images against new vulnerability data **continuously, even between assessments** (2.3.6). This finds vulnerable parts, not misconfiguration, so it doesn't replace assessment. Prioritise and set deadlines by risk: is it being exploited (CISA KEV list), can attacks be automated, what's the technical impact, **is the asset exposed to the internet**. CVSS is a reference for technical impact only. (Reference: CISA BOD 26-04.)

**1.6.7 Ethics (user-centred principles).**

| Principle | In practice |
|---|---|
| Transparency | Record which phases and outputs used AI and how they were checked |
| Fairness | Identify and manage the risk that outputs affect people with certain attributes (gender, age, nationality) unequally |
| Inclusion | Check everyone who needs the service can use it regardless of age, disability, language, culture, digital skill or connection |
| Explainability | Write architecture decision records (ADRs), and be ready to explain inputs, outputs, processing and interactions to users who ask |
| Human oversight | Review and approve AI-written code |
| Avoiding harm | Check output for discrimination and bias |

Usability steps that AI-driven projects tend to skip:

- **who uses it and how**: a person defines this before building and gives it to the AI as context
- **accessibility**: include it (screen readers and other assistive technology) as a condition in the AI's harness, meaning the instructions and checks that keep AI output within set conditions
- **real-world research**: don't replace it with guesses; AI can organise the findings
- **quality-in-use targets**: set them at planning, not after the fact, and keep measuring after release
- **screen designs**: prototypes are cheap but must be evaluated, using a design system, before going live
- **error prevention** (fail-safes, fool-proofing, validation): systematically missing from generated code, so keep a machine-readable UI checklist and combine automated tests with human review
- **user evaluation**, including assistive technology users: not skipped because "the AI tested it"
- **AI systems in service**: keep evaluating, not just once

**1.6.8 Copyright and licences.** *(Japanese law, but the practice applies widely.)* Pure AI output with no human creative input has no copyright: neither the user nor the provider owns it, so you may not be able to stop copying, and it may contain copied code, so check licences. Substantial human editing can create copyright in the edited parts. Code generated with existing OSS as reference may fall under that OSS licence: run a licence scanner. In practice:

- check with licence scanning that AI code doesn't derive from third-party work
- set rights in contracts *(government only)*
- for code that needs protecting, make the human contribution clear

Before feeding AI existing code, documents or images, make sure you have the right to input and copy them; make sure output isn't similar to what you fed it; **don't trust sources, quotes or licence information the AI gives you: check the original**. If infringement is possible, stop using that part, report it, and replace, rewrite or license it.

When to scan for licences (whenever existing OSS was explicitly shown to the AI, in GPL-strict areas like kernels, embedded and build tools, and wherever risk is high):

| Stage | Check |
|---|---|
| Implementation | Run the licence scanner before committing AI code |
| Before merging a pull request | Review CI scan results; no open findings |
| Before release | For public or delivered releases, check scan results and how findings were handled |

If a licence problem is found:

1. Stop the commit and keep the code out of the repository.
2. If it's copyleft (GPL and similar), stop using it and report it.
3. Consider a replacement (regenerate or write your own), and commit once scanning is clean.
4. Record the case and outcome in the AI usage log.

Publishing code (government suggests MIT or Apache 2.0): finish the licence scan with no copyleft code; check reasonably that no third-party work slipped in; meet the obligations of included OSS (copyright notices, attribution, licence texts, source disclosure) and ship the needed texts; **make an SBOM for each public release in a licence-capable format such as SPDX** and keep it with the licence check record. Contributing AI code to an outside OSS project: check you have the right, that nothing infringing or non-public is included, and the project's own rules on AI contributions and its CLA or DCO.

### 1.7 Development phases and how AI fits

**1.7.1 Phases.** Seven activities, the same for waterfall and agile, none skipped. Each runs a cycle of **use AI, verify, log**, and a person accepts the result.

| Phase | Activity | Main AI role |
|---|---|---|
| Planning | Set purpose, users and the problem; decide whether to start | Research similar cases, structure the problem, offer options |
| Requirements | Pin down the problem and users' needs (quality in use) | User stories, use cases, structuring needs, finding ambiguities |
| Design | System structure, interfaces, data model | Design options, trade-offs, security concerns |
| Implementation | Write the code | Completion, generation, refactoring |
| Testing | Verify expected behaviour, find defects | Test case design, test code, edge cases |
| Quality check | A person checks correctness, safety and quality (release decision) | Automated SAST, diff review, vulnerability findings (a person decides) |
| Release | Put verified work into production | Release notes, summary of change impact |

After release, AI can help draft incident first, update and recovery notices, sort enquiries and draft answers, write FAQs, spot fault trends, read existing code before a change, map impact and build regression tests. Fault data and logs follow the input rules in 1.3. **Final calls on incident handling, user impact, security response, external statements and go/no-go for release are made by a person**, through the set approval steps. Changes to existing features go through all the phases, like new work.

**1.7.2 Key outputs per phase** (on top of the usual ones):

| Phase | Outputs | Format |
|---|---|---|
| Planning | Plan (purpose, users, KPIs), problem notes, go decision | Markdown, tickets |
| Requirements | User stories, use cases, requirement list, **acceptance criteria** | Markdown, tickets |
| Design | Architecture, API definitions, data model, **ADRs** | Markdown, OpenAPI, schemas |
| Implementation | Code, **agent config files (CLAUDE.md etc.)**, prompts | In the repository |
| Testing | Test code, test case list, coverage report | Test files, CI output |
| Quality check | Review records, SAST and security scan results, how findings were handled | Pull request comments, CI logs |
| Release | Release notes, changelog, deployment record, **AI usage log** | Markdown, audit log |

**1.7.3 AI-ready outputs.** The better the AI can understand your documents and code, the better its output, reviews and maintenance. Four principles:

| Principle | Meaning | Example |
|---|---|---|
| Structured | Headings, tables, types a machine can parse | Design docs with Markdown heading levels; data as type definitions |
| Context stated | Write what, why and when in the thing itself; also say **what it is not**. Remove stale or obsolete information so it doesn't pollute the AI's context | One or two sentences at the top of each file on its purpose; decisions in ADRs with their background |
| Traceable | Requirement, design, code and test link up | Ticket and ADR numbers cross-referenced |
| Machine-readable | No vague words; meaningful names and labels | Type names like `UserId`, `ISODateString`; test `describe` labels |

It isn't about file format: Office files suit human agreement (plans, business requirements); Markdown suits things that need diffing, review and machine checks (detailed design, ADRs, agent config files). **One master copy per piece of information.** If you derive Markdown, CSV or JSON from an Office master for the AI, track source, version, checker and mapping, and never hand-edit the copy. Don't keep the same content by hand in two places. AI-ready Office files: standard heading styles, one record per table row, no needless merged cells, no meaning carried only by colour or position, important points that are only in a diagram also written in text, undecided items marked undecided (checklist D). Test how well your actual tools read Office files.

When AI designs databases, APIs or data exchange formats, define each field's name, meaning, type, unit, identifier, code list and relationships. Give the AI existing standards and data definitions; **don't let it guess what fields mean**. A person who knows the business checks the AI's data model. AI-ready also means readable by people: record design reasons in ADRs so others can change things after you've moved on.

**1.7.4 Concerns to settle at the start.** Speed is no reason to skip verification, records or maintenance. The common rule: **AI output is not the result, it is something to verify; invest in verification and records in proportion to how much faster you built.**

| Concern | Why it happens | Response |
|---|---|---|
| Plausible errors | AI returns what's likely, stated confidently even when wrong | **Check actual behaviour, not the AI's explanation**; build running it into the procedure |
| False-positive tests | Passing becomes the goal; tests that test nothing | A person checks that tests have assertions and the expected values are right |
| Misses from bulk output | Too much code at once outruns review | **Generate in small pieces**; automate mechanical checks (static analysis, rules, tests, AI review); focus people on 1.6.3; **don't accept output too large for a person to check the parts they must** |
| Unpredictable cost | Token billing grows with long conversations | Watch budget limits and context use; switch sessions when needed |
| Faster technical debt | Untidy code piles up as fast as code is generated | Set aside refactoring time in proportion to output |
| Confidential data sent out | Input goes to an external service and may be used for training | Decide input by classification; use approved tools where contract and settings rule out training |

**1.7.5 Estimating AI cost** (no settled method yet):

1. In a small proof of concept, measure average tokens per task and multiply by the model price.
2. Monthly estimate = cost per task × expected tasks × buffer (example **1.5 to 2.0**).
3. **Set a monthly spend limit per API key and per project, with over-limit alerts.**
4. Include the human effort for reviewing and verifying AI code (generation cost alone underestimates).
5. Include side costs: building, storing and searching RAG data, storing logs.

Decide in advance how to check monthly use and what to do near the limit. Limits too tight stop work midway, so match them to the work.

**1.7.6 How to work with AI.**

1. **Stop before starting** (shift left): research, then agree the approach, then build, then verify.

   | Step | What | Why |
   |---|---|---|
   | 1. Research | AI investigates what changes and what it affects (files, features, tests) | Find what would cause rework before starting |
   | 2. Agree approach | AI proposes how to build and how to verify; **a person approves** | Stop it going the wrong way |
   | 3. Build | Build to the approved approach (tests first if needed) | Keep work inside what was agreed |
   | 4. Verify | **A different agent** checks steps 1 to 3 did what was asked | Catch stray context, omissions, false positives |

2. **Stop when stuck.** **If the same fix approach fails twice, don't try it a third time.** Stop, recheck the assumptions and go back to research, or ask a person. AI proposes; people decide. **Put this stop rule, and "when unsure, stop and ask a person", in the agent config file.**
3. **Done means verified.**

   | Wrong definition of done | Right definition |
   |---|---|
   | The AI generated the code | A person reviewed it and confirmed it works |
   | Reporting "deployed" | Actually checked it runs as intended, then reported |
   | Tests passed | Tests have assertions, their validity was confirmed against expected results from the requirements, and they pass |

### 1.8 Choosing and procuring tools

**1.8.1 Principles.** Choose only from approved tools; nobody picks and installs tools on their own. Types: completion and chat; agents; tools built into the platform (pull request review, vulnerability detection in the repository or CI). For all of them check: where data is processed and stored, training on input, logging, authentication and rights, connectors, data export, and **how you'd move off the service if it ended**.

**1.8.2 Choosing the model platform.** Cloud or self-hosted (including local models). Local models keep input in-house, but check: **where the model came from and that it hasn't been tampered with** (official source, hash check, **avoid formats that can contain executable code**), the model's licence, output quality, compute, and whether you can log. Even local, what you may input is limited by the class the machine is cleared for. "No training on input" is guaranteed by contract and settings, not by region. Key questions: can requests and responses be logged for an audit trail, and can no-training be confirmed by contract or setting? With cross-region inference, the region you connect to may not be where inference runs; check the inference region range (for example Bedrock inference profiles). *(Government only: a table of Japanese regions.)*

**1.8.3 Getting access.** *(Government only: user asks the AI lead, is told whether the tool is approved and how it's bought, the admin issues an environment tied to the user's ID and rights.)*

## 2. Worked examples and checklists

Sections 2.1 to 2.3 are examples based on the tools as of December 2026; names, files, settings and prompts are illustrations, not requirements. Check each tool's current documentation. The checklists in 2.4 are for adapting.

### 2.1 Agent config files

**2.1.1 Why they matter.** Coding agents read a file in the repository (AGENTS.md, CLAUDE.md, GEMINI.md) at the start of work. It's the **first control point** for keeping the AI in line with policy: it stops practice drifting across a team, tells the AI how to build and test, the coding rules and basic security rules (don't output secrets, parameterise SQL), and is reloaded every session. But **it's context, not a guarantee**. Operations that must never happen are blocked technically, with permission settings, sandboxing and hooks the tool enforces (2.3.2). How these files work has changed a lot in the past year; review them regularly against current docs.

**2.1.2 Rules for running them.**

1. **One master copy.** With several tools, AGENTS.md (the cross-tool format) is the master; tool files (CLAUDE.md, GEMINI.md) import it. Don't copy text between files.
2. **Keep it under about 200 lines.** Long files make the AI drop instructions. Put directory-specific rules in path-scoped rule files and multi-step procedures in Skills (loaded only when needed). Ask of each line: "would the AI go wrong without it?" If not, delete it.
3. **When something goes wrong, add a concrete step or prohibition**, not "be careful". Emphasis words on an ignored rule do little; shorten the file, or enforce it with a hook or permission rule.
4. For critical logic (cost calculations, authentication, access rights), **write the pre-change check procedure in the file**.
5. Keep organisation and project config files in the repository and **change them only through reviewed pull requests**.
6. Settled working rules go in the repository's config file, not in someone's memory or personal settings. Personal files (CLAUDE.local.md) stay out of git and hold no team rules.
7. Settings exist at organisation, user and project level, with tool-specific precedence. **Settings that must always apply (permissions, sandbox, hooks, allowed MCP servers) are deployed by the admin as managed settings users can't override.**
8. **Config files, hooks, MCP settings and Skills in repositories from outside may contain malicious instructions: read them before use** (2.3.3).

**2.1.3 Files per tool.**

| Tool | Instruction file | Path-specific / AGENTS.md handling |
|---|---|---|
| All | AGENTS.md (master) | An AGENTS.md per directory; nearest wins |
| Claude Code | CLAUDE.md or .claude/CLAUDE.md; personal CLAUDE.local.md | `.claude/rules/*.md` with `paths` in YAML front matter. If CLAUDE.md exists, AGENTS.md isn't read, so put `@AGENTS.md` in CLAUDE.md |
| Gemini CLI | GEMINI.md (user-wide ~/.gemini/GEMINI.md) | Per-directory GEMINI.md; `context.fileName` in settings.json, or `@AGENTS.md` |
| Codex CLI | AGENTS.md (user-wide ~/.codex/AGENTS.md) | Per-directory; read by default |

Minimum template (AGENTS.md):

```markdown
# AGENTS.md: [project name]
## Overview
- Purpose of this repository: [1-2 sentences]
- Information class handled: [class 1 / class 2] (never class 3)
- Related documents: [where the design docs and ADRs are]
## Layout and commands
- Language and runtime: [e.g. Python 3.12 / Node.js 22]
- Install dependencies: [e.g. uv sync / npm ci]
- Tests: [e.g. pytest / npm test] (run after every change)
- Static analysis and SAST: [e.g. ruff check / npm run lint, semgrep]
## Tests and quality
- For new or changed features, write the test first and see it fail, then implement (TDD)
- For bug fixes, first write a test that reproduces the bug, then fix it
- Before changing existing code that has no tests, add tests that pin current behaviour (regression tests)
- Refactor only with tests passing, and commit refactoring separately from behaviour changes
- Put the requirement ID (e.g. REQ-001) in test names or commits so tests trace to requirements
- After changes, run all tests and static analysis and put the results (failures included) in the pull request
## Security
- Never put credentials or personal data in code, logs, commits or output
- Parameterise SQL. Validate external input at the system boundary
- Never skip authorisation checks. Escape output. No internal details (stack traces, SQL) in error messages
- No unsafe deserialisation or dynamic code execution (eval etc.)
- Use cryptographically secure random functions; use cryptography meeting the organisation's standard
- Run SAST before opening a pull request and fix what it finds
## Never do
- Read or commit .env or other files containing credentials
- Connect to production or use production data
- Change tests whose expected results a person has confirmed (if you think one must change, report why)
- Add dependencies without approval
## When to stop
- If the same failure repeats, the spec is ambiguous, or an action above becomes necessary, stop and ask a person
## Pull requests
- Describe the purpose of the change, what AI was used for, and the tests run
```

CLAUDE.md when Claude Code is also used:

```markdown
@AGENTS.md
## Claude Code only
- [anything only Claude Code needs]
```

Pre-change rule for critical logic (example):

```markdown
## Mandatory checks before changing
- **Any change touching cost calculation or money totals must be checked:**
  1. Compare results before and after on representative data
  2. Show the user the change and its impact before implementing
- **No direct operations on production (database updates, sending email, etc.)**
  → only after checking in staging and with the user's explicit approval
```

Language and framework rules (for example JavaScript's random function) go in path rules or per project.

### 2.2 AI use per phase, with prompt examples

What you paste must be of a class the tool may handle; mask personal data and credentials. With coding agents, don't paste code or diffs: point at files, branches or pull requests and let the agent read them.

**2.2.1 Basic principles for instructing AI.**

1. **Say what you want to achieve**, not just where to edit.

   | Avoid | Prefer |
   |---|---|
   | "Change the if on line 1020 of lambda_function.py…" | "Change the alert logic to work on differences: store the cost at the last alert and notify when the difference reaches the threshold." (purpose and expected result; the AI can then consider the impact) |
   | "Fix this bug" | "Users report they can't log in after the session expires. Investigate [the code], write a failing test that reproduces it, confirm it fails, then fix it. Then run [test command] including that test and show the result." |
   | "Test it properly" | "Run [test command] and keep fixing until everything passes. At the end show the commands you ran and their output." (a pass/fail check, with evidence) |
   | "Sort it out nicely" | "Only the requested change: no unrelated tidying, new features or new libraries." (limits scope) |
   | "List every problem" | "Against [spec], list only problems that affect correctness. Leave out wording and taste." (a yardstick and a scope) |
   | "IMPORTANT: be very careful and double-check everything" | "Done means [condition]. When finished, run [test command] and show the result." (emphasis and repeated checking don't raise accuracy; they add time and cost) |

   Include as needed: purpose and background (why the work and constraints exist); target (files, material, steps to reproduce); constraints (what mustn't change, what parts may or mayn't be used); completion condition (acceptance criteria, tests that must pass); how to check (tests or commands to run, how to show results); output format; **how to handle uncertainty (say so rather than guess, or ask)**. Common rules belong in the config file; individual prompts hold what's specific to the task. Ask for checking once, at the end. **If asking twice for the same fix doesn't help, don't keep piling on in the same session**: rewind to before the instruction (Claude Code checkpoints) and rephrase, or start a fresh session with what you've learned. Keep confidential data out of the context.
2. **Research, plan, agree, build, verify, in that order.** Use the agent's read-only planning mode (Claude Code plan mode) for research and planning so nothing changes before agreement. Send each step separately and check the result before the next:
   1. Research: "Look into the code and documents relevant to [issue] and summarise the current state. Don't change anything yet."
   2. Plan: "Set out the approach and steps, what it affects, the completion condition and how to check it."
   3. Agree: a person reviews, adjusts and approves the plan (not an AI step).
   4. Build: "Implement the approved plan. If you need to depart from it, stop and report."
   5. Verify: "Run the checks defined in the plan and show the commands and results."

   Someone who understands the feature's requirements checks the AI's test approach is valid and complete, adds missing tests, and then judges the implementation sound.
3. **Handover note** prompt: "Summarise the work so far as a handover note so a new session can resume: goal and completion condition; work done and how it was checked; work left and next steps; decisions and why, open questions; files, branches and pull requests involved. No confidential information."

**2.2.2 to 2.2.9 Prompt examples by phase** (condensed; the full Japanese prompts are in the original). Patterns that recur in all of them: name the output format; **mark anything that can't be decided from the input as "to confirm" instead of guessing**; separate what was checked in the code from what is inferred; exclude wording and taste from reviews; ask for the commands run and their output as evidence.

- **Planning**: structure the problem into as-is, to-be, target users, KPI candidates, what stakeholders want to avoid, and constraints; list missing information as questions. Research similar systems **with a checkable source (title, URL) for each; leave out anything without a source**; a person checks the sources before use. Lay out several approaches with trade-offs and rough cost.
- **Requirements**: have the AI interview you ("ask me questions until I could write the requirements": about 3 at a time, with options; always cover users, data handled, exceptions, what's out of scope, and non-functional needs: performance, availability, security, accessibility, operations, migration). A person confirms the draft, and **implementation starts in a new session from the confirmed requirements**. User stories as "As a…, I want…, because…, I want to avoid…", with exceptions (bad data, after deadlines, no permission) and include diverse users such as assistive technology users. Find ambiguity, contradictions, missing exception handling and untestable statements. Acceptance criteria as "when…, then…" (simplified Given-When-Then), with error and no-permission cases.
- **Design**: list test cases before implementation: normal, validation errors per field, authentication and authorisation errors, boundaries (max length, zero, negative, empty), external failures (database, timeouts), concurrency and ordering, malicious input; each with input, action, expected result, or "to confirm". A person confirms expected results. Compare 2 or 3 architectures (pros, cons, operations impact, cost), recommend one and draft its ADR (context, decision, consequences). Threat analysis: assets and their class, threats and attack paths (external, insider, via suppliers), countermeasures and residual risk. AI-readiness review of an existing document (structure, meaning only in colour or diagrams, vague terms, undecided items not marked, missing ID and version), without judging the content.
- **Implementation**: investigate before changing (files and functions involved, what a change affects, what existing tests do and don't cover, checked versus guessed). Plan before building (files, small steps, completion condition, checks, risks), and a person approves. TDD build prompt: make these tests pass; start minimal; **no hard-coding to the test inputs**; inject side effects (database, external APIs) as parameters; **don't change the test code (if you think a test is wrong, report why)**; nothing outside scope; finish by running the tests and showing the result. Bug fixing in three steps: facts and cause first (from logs and data, masked; facts separated from guesses; **a failing test that reproduces it**; cause with evidence; same cause elsewhere?; options), then a person agrees, then fix and run everything.
- **Quality check** (**in a session separate from the one that built it**): check against the spec (each requirement implemented, partly, or not; tests for each exception; behaviour that isn't in the spec). Code review against: security (OWASP Top 10, input validation, authentication and authorisation, secrets, crypto); correctness (errors, boundaries); missing tests; performance; usability and accessibility (the project's standard, for example **WCAG 2.2 AA**); licences (copied third-party code, notices needed). Rate each finding critical (fix before release), needs action, or minor, with the location. Bug hunt: inputs where the code differs from the spec (boundaries, empty, duplicates, order, concurrency, errors, races, malicious input), with code evidence.
- **2.2.7 TDD split between AI and people**: AI writes tests only; **a person confirms the expected results**; AI runs them and shows they fail; AI writes the minimum code to pass without touching the tests; AI refactors keeping them green. Check test effectiveness with mutation testing.
- **2.2.8 Test pyramid**: L1 pure functions (cost calculation, conversion, validation; quick, big coverage gain); L2 aggregation (reports, totals); L3 external dependencies mocked (APIs, database, notifications; up to the boundary, not the network itself); L4 end-to-end scenarios from the entry point.
- **2.2.9 Release and operations**: before changing code, write tests that **pin current behaviour** (record current input and output as expected, prioritise externally visible behaviour; a person separately checks whether that behaviour is actually right). Release notes in plain words for users, and for operators: config changes, data migration, rollback steps. Fault log analysis: likely causes ranked with log evidence, steps to confirm, temporary and permanent fixes, unknowns stated.

### 2.3 Security and CI/CD settings

Examples; tool names, values and thresholds are illustrations.

**2.3.1 Coding agents acting on their own: risks and limits.** The special risk is side effects with no human check. *(DS-920 requires organisations to restrict, or require reporting of, agents that run tasks without judging whether output is appropriate.)* Build in a way for people to check output.

Permission levels:

| Level | What | Condition | Example settings |
|---|---|---|---|
| Read only | Research, investigation, proposals | none | Claude Code plan mode; Codex `sandbox_mode = "read-only"` |
| Read and write files | Generate and change code | Writes limited to the project directory | Claude Code acceptEdits mode with sandbox; Codex `workspace-write` |
| Run commands | Build, run tests | **Test environment only; never directly on production** | Claude Code sandbox and permission rules; Codex `workspace-write` (network only when needed) with `approval_policy = "on-request"` |
| Approval by a classifier | A classifier judges each action in place of a person | Combine with sandbox and permission rules; the organisation decides whether to allow it | Claude Code auto mode |
| ~~Full rights~~ | Skip all checks and limits | **Never used; disable in managed settings** | Claude Code bypassPermissions; Codex danger-full-access |

Asking for approval on every action stops harmless ones too and makes the AI try workarounds, which can increase use and time. Classifiers are improving, so classifier approval combined with sandbox and permission rules is a reasonable option.

Recommended limits:

- **no write access for agents to production databases, secrets or infrastructure config files**
- **no direct push to main or master**
- **a human review point before and after large changes (example: more than 10 files or 300 lines)**
- **never disable hooks or security settings**; if unavoidable and temporary, get a manager's approval and record it. Hooks and permissions the organisation requires should be in managed settings users can't turn off
- never use the skip-everything modes
- **unattended runs (CI, scheduled jobs)**: "ask" can't work, so every action is allow or deny, with minimal rights. **Set limits on run time and cost. Keep outward actions (push, posting, sending) out of the unattended run**; do them in a separate step after a person approves
- **deleting files, changing permissions, sending or publishing externally, deploying, anything that costs money (creating cloud resources, bulk paid API calls) and updating production need human approval first.** Enforce this with technical measures the AI can't lift itself (sandbox, network controls, permissions), not with instructions or config files
- if prompts, responses, tokens or personal data end up in agent logs or history, set who can read them, how long they're kept and how they're deleted
- **agent credentials are separate from human ones**, identifiable per agent and environment, with minimum rights
- **production credentials and data can't be reached from development environments or agents** (leave no path to production even from test)
- keep execution logs so commands, file operations and outbound traffic can be traced afterwards

Prompt injection (malicious instructions hidden in content the AI reads, such as web pages or documents; see also the OWASP Top 10 for LLM Applications):

| Risk | Countermeasure |
|---|---|
| Malicious instructions embedded in outside content | Don't mix outside content with the system prompt; treat fetched content as **data**, clearly separated from instructions |
| The AI follows them and does something unintended | Minimal agent rights; **a person approves tool calls made after outside content has been fetched** |

OWASP Top 10 for LLM Applications (2025) mapped to AI-driven development:

| # | Risk | Main measures |
|---|---|---|
| LLM01 | Prompt injection | Separate outside content from instructions; human approval of tool calls after fetching; watch for instructions planted in RAG data |
| LLM02 | Sensitive information disclosure | Decide input by class; never input credentials; set access and retention for logs and history |
| LLM03 | Supply chain | Only approved tools and models; check MCP servers and extensions and use only approved ones; track libraries the AI added via the SBOM |
| LLM04 | Data and model poisoning | Control the scope and updating of RAG data, check imported documents; tools that don't train on input |
| LLM05 | Improper output handling | Never run or adopt AI output (code, commands) unchecked; commands only in test environments; code adopted after review and tests |
| LLM06 | Excessive agency | Set permission levels; no production or secret access; sandbox file and network access; minimum-rights connector tokens |
| LLM07 | System prompt leakage | No credentials or connection details in config files or prompts; enforce access with tool permissions and sandbox, not with prompt text |
| LLM08 | Vector and embedding weaknesses | Apply the source's access controls to reference data; chunks and embeddings get the same class as the source |
| LLM09 | Misinformation | Verify output; check for non-existent libraries and deprecated APIs; check sources and licences against the original |
| LLM10 | Unbounded consumption | Monthly spend limits and alerts per key and project; human approval for anything that costs money |

**2.3.2 Permissions and sandbox (Claude Code example).** Combine three technical controls:

- **permission rules**: deny, ask or allow per tool call (read, write, command, web, MCP tool); enforced by the tool, the AI can't change them
- **sandbox**: the OS confines the file access and network of shell commands the AI runs. Built-in tools (Read, Edit, WebFetch) are outside the sandbox and follow permission rules, so use both
- **hooks**: the organisation's checks run before or after tool calls and stop non-compliant actions

For stronger isolation, run the AI tool itself in a container or VM. Required settings go out as **managed settings** that user and project settings can't loosen; where that isn't possible, pass settings in the launch command. The sandbox works on macOS, Linux and WSL2, not native Windows.

Project settings shared by the team (`.claude/settings.json`). Deny reading credentials, network, pushing and production changes; ask for reversible actions; allow read-only ones; sandbox shell commands; block production in a hook too:

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "defaultMode": "default",
    "disableBypassPermissionsMode": "disable",
    "deny": [
      "Read(./.env)", "Read(./.env.*)", "Read(./secrets/**)",
      "Bash(curl *)", "Bash(wget *)", "Bash(git push *)",
      "Bash(terraform apply *)", "Bash(kubectl * --context=*prod*)"
    ],
    "ask": ["Bash(git commit *)", "Bash(rm *)"],
    "allow": ["Bash(npm run lint)", "Bash(npm run test *)", "WebFetch(domain:docs.python.org)"]
  },
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false,
    "filesystem": {
      "denyRead": ["~/.aws", "~/.ssh", "~/.config/gcloud", "~/.azure", "~/.kube/config", "~/.gnupg"]
    },
    "network": {
      "allowedDomains": ["registry.npmjs.org", "pypi.org", "files.pythonhosted.org", "github.com", "api.github.com"]
    }
  },
  "hooks": {
    "PreToolUse": [
      { "matcher": "Bash",
        "hooks": [ { "type": "command", "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-production.sh" } ] }
    ]
  },
  "cleanupPeriodDays": 90
}
```

Notes on it:

- deny rules are evaluated before ask and allow
- `disableBypassPermissionsMode: "disable"` removes the skip-everything mode
- credential locations are blocked twice: `sandbox.filesystem.denyRead` for shell commands, `permissions.deny` Read rules for the tools
- don't use `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` on a workstation (it's meant for CI such as GitHub Actions and can stop other settings working)
- `allowUnsandboxedCommands: false` forbids re-running outside the sandbox; `failIfUnavailable: true` refuses to start without a sandbox
- `cleanupPeriodDays` matches local conversation retention to the organisation's retention period (1.4.3)

Organisation-wide managed settings (`managed-settings.json`), the minimum floor; projects add their own permissions on top:

```json
{
  "permissions": { "disableBypassPermissionsMode": "disable", "deny": ["Read(~/.aws/**)", "Read(~/.ssh/**)"] },
  "sandbox": { "enabled": true, "failIfUnavailable": true, "allowUnsandboxedCommands": false }
}
```

- To allow only approved MCP servers, use the managed MCP allowlist (`allowManagedMcpServersOnly`). Denying `mcp__*` in permission rules would also block approved servers, because deny is evaluated first.
- Whether to allow classifier approval (auto mode) is the organisation's call. With sandbox and permission rules, the risk is small. To forbid it, set `disableAutoMode: "disable"` in managed settings.

Hook example (`.claude/hooks/block-production.sh`), which checks a shell command before it runs and stops it (exit code 2, reason returned to the AI) if it touches production:

```bash
#!/bin/bash
# Block commands that connect to production (adjust host and context names)
COMMAND=$(jq -r '.tool_input.command // ""')
if echo "$COMMAND" | grep -Eqi 'prod\.|production|--context[= ]?prod'; then
  echo "Commands that connect to production are not allowed" >&2
  exit 2
fi
exit 0
```

Hooks are a backstop: string matching can be dodged. The main measure is that **agents can't reach production credentials at all**.

Principles:

- **sort by reversibility**. Deny anything irreversible or that sends information out (force push, discarding history, reading credentials). Ask for big but reversible actions (adding a library). Allow read-only and local actions (diff, tests, static analysis).
- rules that narrow command arguments (allowing one URL, say) are easy to dodge by rewording. Limit shell network and readable paths with the sandbox, and tool file access and web access with permission rules.
- two models of organisational control: (a) **only organisation settings count** (`allowManagedPermissionRulesOnly`, `allowManagedHooksOnly`, `allowManagedMcpServersOnly`, `allowManagedDomainsOnly`), so project settings and hooks stop applying; or (b) organisation settings are a floor that projects add to. The examples use (b).

**2.3.3 MCP and other connectors.** MCP connects AI tools to outside services and data. It spread fast, but its security (authentication, authorisation, scope, tokens, audit logs) is immature, so safety depends on implementation and operation (NSA, *MCP: Security Design Considerations for AI-Driven Automation*, May 2026). **Use only connectors the work needs**, and check:

1. **Provider**: trustworthy? Source public and auditable? Still maintained, not archived?
2. **Changes after approval**: **pin the version**; on update, check tool definitions, requested permissions and behaviour haven't changed (approved servers have been seen widening their features or access later).
3. **Clear operations**: is it clear which of read, write, delete, send or execute it does, and can each be permissioned separately?
4. **Cut off from production**: no production access, or limited to staging or read-only.
5. **Separate by data class**: connectors handling sensitive data kept apart from public-only ones, with limited destinations and tools; prefer servers running in your own environment for sensitive data.
6. **Limit outbound traffic** from the server to needed destinations (proxy).
7. **Responses are data, not instructions**; tool execution is confined (sandbox).
8. **Token scope**: minimum rights only.
9. **No unapproved connectors**: MCP servers (including local ones on your machine), connectors, plugins and extensions are started, registered or connected only once approved.
10. **Check outside configuration**: never run or load downloaded config files, manifests, scripts or prompts without reading them.
11. **Data and records**: know what data is sent, how it's kept, and whether operation logs (caller, parameters, result per call) exist.
12. **When you stop using it**: disconnect, remove rights, **revoke tokens**, delete the config.

Also restrict with tool settings (Claude Code: managed allowlist of approved servers, `allowManagedMcpServersOnly`; per-tool deny or ask rules like `mcp__<server>__<tool>`). **Regularly review allowed connectors, service accounts, tokens and extensions**, and stop, block or revoke unused or misbehaving ones; track MCP server versions and vulnerabilities and update promptly; check regularly for unapproved MCP servers on your network and machines. If your system provides an MCP server or acts as a client, also design in input validation, per-user authentication and authorisation, isolated tool execution, protection against message tampering and replay, and logging.

**2.3.4 API and automation links.** Before linking an agent or automation to other systems by API, webhook, SDK, CLI or batch, settle and get approval for: purpose, source, destination and owner; data fields and their class; frequency, rights granted and where data is stored; encryption, logging and what happens on failure; and what happens when it ends (disconnect, revoke credentials, delete data). Don't forward data from a link to unapproved destinations or reuse it elsewhere. Test in an environment separate from production, without production data.

**2.3.5 Data the AI reads (RAG, indexes).**

1. **Managing the data**: scope, storage, access rights, update and deletion methods are defined.
2. **Sources and updates**: know each source, version and update time, and trace which document and version an answer used. When the source changes or is deleted, update derived data (chunks, embeddings, indexes, caches) so stale content isn't served.
3. **Permissions carry over**: users can't get, through the AI, information they couldn't read directly.
4. **Derived data** keeps the source's class, access control, purpose, provider terms, reuse limits and retention.
5. **Outside documents** may carry prompt injection.

**2.3.6 CI/CD pipeline.**

1. **Branch protection**: no direct push to main or master; updates only via a pull request (GitLab: merge request) that passed review and automated checks.
2. **Order** (static analysis first): push, then lint (ruff, ESLint), security static analysis (bandit, CodeQL), secret scanning (gitleaks), dependency vulnerability scanning (Dependabot, Trivy), tests with coverage (pytest, jest), then deploy **only if everything passed**.
3. **Checks on every pull request**:

   | Check | Example tools | Required? |
   |---|---|---|
   | Lint | ESLint, Pylint, golangci-lint | Required |
   | SAST | CodeQL, Semgrep, Bandit | Required |
   | Secret scanning | gitleaks, GitHub Advanced Security | Required |
   | Dependency vulnerabilities | Dependabot, Trivy, Snyk | Required |
   | Coverage | Istanbul, pytest-cov, JaCoCo | Required |
   | Container image scanning | Trivy, Grype | Recommended with containers |
   | Infrastructure-as-code scanning | Checkov, tfsec | Recommended with IaC |

4. **Security checks before merge.** AI code volume beats human review, so on every pull request automatically run both **rule-based SAST** (known patterns, embedded secrets) and **an AI-based scan** (risks from data flow or combinations of weaknesses that rules miss). Results visible to the approver as well as the developer. Fix findings before merging as a rule; if not, record the risk and plan, go through approval, and log it as an issue. A person judges AI scan findings.
5. **OWASP CI/CD Security Top 10**:

   | # | Risk | Measure |
   |---|---|---|
   | 1 | Insufficient flow control | Branch protection, required review |
   | 2 | Inadequate identity and access management | Least privilege, regular access review |
   | 3 | Dependency chain abuse | Dependabot, pinned lock files |
   | 4 | Poisoned pipeline execution | No secrets for pull requests from outside |
   | 5 | Insufficient pipeline-based access controls | Minimum rights and secrets per job |
   | 6 | Insufficient credential hygiene | Secrets manager, no hard-coding (gitleaks) |
   | 7 | Insecure system configuration | Harden and update runners, disable unused features |
   | 8 | Ungoverned third-party services | **Pin external actions by commit SHA**, not tags like @v4, which can be moved |
   | 9 | Improper artifact integrity validation | Code signing, SBOM |
   | 10 | Insufficient logging and visibility | Keep audit logs (tied to the AI usage log) |

6. **SBOM.** AI sometimes adds libraries you didn't intend, so **generate an SBOM on every pull request** in a standard format (CycloneDX tends to be used for vulnerabilities, SPDX for licences; many tools do both). **Keep matching it against newly published vulnerabilities and alert someone**, so a later vulnerability's reach is known without rebuilding the SBOM.
7. **CBOM (cryptography bill of materials).** AI can produce broken algorithms (MD5, SHA-1), short keys, home-made crypto or keys in code. List algorithms, key lengths, protocols, certificates and libraries (CycloneDX 1.6+), compare against the organisation's approved crypto list, and use it to plan migration, including to post-quantum crypto. Tools are immature, so pair it with SAST rules for weak crypto.

**2.3.7 Mandatory review points for AI code.** AI code tends to call APIs or libraries that don't exist, swallow exceptions, **change the spec to make tests pass**, and leave out logging and monitoring. Review for:

1. **Correctness**: works to spec, including edge cases.
2. **Security**: input validation, authentication, authorisation, encryption and logging (OWASP Top 10); secure coding rules; SAST (including AI scan) findings dealt with; approved crypto.
3. **Performance**: needless loops, N+1 queries, memory leaks.
4. **Readability and maintainability**: coding rules, naming, comments.
5. **Dependencies**: licence and vulnerability status of libraries the AI suggested.
6. **Data structures and migration**: compatibility with existing data; loss, duplication or inconsistency; unique identifiers; effect on other systems. For irreversible changes (deleting data, type conversion, code list changes), impact, migration method and **recovery method are checked beforehand**.
7. **Hard-coding**: no secrets or connection details in the code.
8. **LLM inside the system**: prompt injection, LLM output used unchecked downstream, excessive LLM rights (OWASP Top 10 for LLM Applications).
9. **Operability**: logs, monitoring and alerts show the system's state and the causes of failure; for systems with AI inside, inference usage and cost are monitored and capped.

### 2.4 Checklists

**A. Before the project starts** (project manager)

Tools and environment:

- [ ] The AI tools are on the approved list
- [ ] They're used through organisation-managed accounts
- [ ] The model platform is approved and its processing and storage locations are known

Project setup:

- [ ] The project plan states how AI will be used
- [ ] The information class (1 to 3) is confirmed and what may go into AI is decided
- [ ] How the AI usage log is recorded and kept is decided (tool, fields, location)
- [ ] Everyone on the team has had the organisation's AI training *(contractors: as the spec requires)*

Repository and CI/CD:

- [ ] An organisation-managed repository exists, with suitable access rights
- [ ] Branch protection is on (pull request required, automated checks required)
- [ ] The pipeline includes SAST, secret scanning, dependency scanning and coverage
- [ ] Every pull request runs SAST and, where available, an AI scan automatically, with results visible to the approver
- [ ] An SBOM is generated automatically and continuously matched against vulnerability data, with alerts
- [ ] (If the system uses cryptography) a CBOM shows what crypto is used
- [ ] The AI tool's sandbox, or equivalent permissions, restricts access to credential directories and limits network destinations
- [ ] Permission rules deny reading credentials, outbound traffic and production operations, and the organisation's managed settings are confirmed to apply
- [ ] Credentials aren't passed to subprocesses the AI tool starts (where the tool supports it)
- [ ] **The commands the AI runs are recorded, by the tool's hooks or OS audit logs (auditd)**
- [ ] An agent config file (AGENTS.md as master, imported by each tool's file) at the project root states the mandatory security rules
- [ ] The AI plan was shared with and checked by security

*(Government only: outsourcing setup: AI terms, approvals, subcontractors, handover items, reporting, end-of-contract deletion, onboarding, prompt ownership, conversation history, guest repository access, VPN, cloud costs, log submission.)*

**B. Before release** (developer, checked by the project manager)

Code review:

- [ ] For AI code, people checked what people must check (design decisions, security, dependencies, configuration changes) and checked the verification mechanism for the rest (1.6.3)
- [ ] **No deprecated APIs or non-existent libraries** (hallucination check)
- [ ] Algorithms the AI proposed were compared with alternatives
- [ ] Third-party licences meet policy
- [ ] No secrets or API keys hard-coded (confirmed by secret scanning too)

Tests and quality:

- [ ] All required pipeline checks (SAST, secret scan, dependency scan) passed
- [ ] Unit and integration tests pass and meet the coverage target
- [ ] AI-written tests have assertions with concrete expected values
- [ ] **No false-positive tests** (always pass, test nothing)
- [ ] **Test data is dummy or synthetic only** (no real personal or confidential data)
- [ ] **No duplicate function definitions left behind** (AI sometimes adds a new function instead of fixing the old one; ruff F811 for Python, ESLint no-redeclare for TypeScript)
- [ ] File and line counts of AI changes were checked beforehand; changes over the threshold (example: 10 files or 300 lines) were split or given an extra review point
- [ ] Logic with external known-good answers (calculations, totals) was **compared against real data** as well as tested
- [ ] For data migrations or schema changes: record counts, identifier uniqueness and referential integrity compared before and after; migration rehearsed; **rollback confirmed**
- [ ] Logic errors checked with property-based tests, AI bug hunting and the like

Security:

- [ ] SAST (and AI scan) findings fixed, or risk and plan recorded, approved and logged as an issue
- [ ] Security reviewer approval, where there are security requirements

Usability and accessibility (when UI, screens, labels or help text changed):

- [ ] Someone other than the developer (ideally a real or representative user) completed the main tasks **without explanation**; if they couldn't, release is held until fixed
- [ ] Main procedures have validation and confirmation before irreversible steps, and error messages make sense to users (with generative AI features: a fallback when it doesn't understand)
- [ ] Automated and manual accessibility checks done, **including completing the main procedures with a screen reader**
- [ ] Quality-in-use targets, if set, and the results above are recorded

**Apps built by "vibe coding"** (AI-generated through conversation without detailed code review) must also pass these three, **or release is stopped** until the developer and security agree a fix:

- [ ] **Authentication**: only the intended users can get in (authentication and authorisation in place)
- [ ] **Tenant separation**: with several users or teams, they can't see each other's data
- [ ] **No exposure route**: no endpoint is unintentionally reachable from the internet

Records:

- [ ] Everything is committed and versioned in the organisation repository (nothing left only locally)
- [ ] The AI use record (tools, purpose, what was adopted) is in the project record
- [ ] The organisation's go-live procedure (design, accessibility, privacy, communications) was followed

**C. During an incident** (tick off the 1.4.5 steps)

- [ ] Stopped the AI tool; suspended accounts, API keys and connectors where needed
- [ ] Preserved sessions, prompts, outputs, logs and history without deleting or changing them
- [ ] Reported to manager and security
- [ ] Security assessed severity, AI-specific risk, escalation and whether to halt the project
- [ ] Recorded when, which tool and what was entered (cloud events reported to the provider)
- [ ] For personal data leaks: checked whether reportable; reported to the regulator and notified people as the law requires
- [ ] Helped the investigation (forensics)
- [ ] Reported cause analysis and prevention
- [ ] Resumed only after security confirmed

**D. AI-readable documents**

Code and config files:

- [ ] Each file opens with one or two sentences on its purpose and place
- [ ] Type names carry meaning (`UserId`, `ISODateString`)
- [ ] Public APIs document what they return and any side effects
- [ ] Error types and their meanings are listed
- [ ] Test files have `describe` labels saying what's tested
- [ ] Agent config files are under about 200 lines, split into path rules and Skills, and state the mandatory security rules
- [ ] Important architecture decisions are recorded as ADRs
- [ ] Agent config files and prompt definitions are in the repository
- [ ] Key design decisions, how bugs were solved, and "why it's like this" are recorded in the config file or ADRs

Office documents:

- [ ] Purpose, assumptions, constraints, exceptions and expected results are stated
- [ ] Document ID, version, owner, approval status and related documents are given
- [ ] No important meaning carried only by colour, position or unwritten understanding
- [ ] Undecided items are marked undecided (not left for the AI to guess)
- [ ] One master copy; derived Markdown or CSV is tracked against it
- [ ] Confirmed the AI environment reads the document correctly, tables and diagrams included
- [ ] Word: standard heading styles; no needless merged cells or nested tables; specs that are only in diagrams also written in text
- [ ] Excel: one record per row with clear column names, units and IDs; table feature, no merged cells in data; formulas, references and conditions visible
- [ ] PowerPoint: each slide has a clear title and theme; meaning of shapes, arrows, borders and colours given in a legend or labels; notes hold assumptions and links to detailed specs

ADR template:

```markdown
# ADR-[number]: [title]
## Status
Accepted / Deprecated / Superseded by ADR-XXX
## Context
Why this decision was needed (background, constraints, technical problem)
## Decision
What was chosen (one sentence)
## Consequences
- Good: ...
- Bad: ...
- Open questions: ...
## AI involvement
(say so if AI instructions or AI design judgements were involved)
```

**E. Quick approval for a low-risk trial of an unapproved tool** (proof of concept only, public data only, no production data)

- [ ] Purpose limited to a proof of concept, prototype or technical test
- [ ] Confirmed no confidential (class 2 or 3) information will be entered
- [ ] Only class 1 information is used
- [ ] Period, purpose and project are stated
- [ ] Everyone involved knows production data won't be used

## 3. Appendices

**Appendix A, references.** *(Government only: the Japanese standards, laws and specifications cited.)* Outside sources worth knowing: OWASP Top 10, OWASP Top 10 for LLM Applications (2025), OWASP CI/CD Security Top 10, NSA *MCP: Security Design Considerations for AI-Driven Automation* (May 2026), CISA KEV and BOD 26-04, CVSS (FIRST), CycloneDX, SPDX (ISO/IEC 5962), WCAG 2.2.

**Appendix B, glossary and FAQ.** The glossary defines the terms used above. FAQ:

1. **Who is responsible for AI-written code?** Whoever adopts it, plus the project manager. "The AI generated it so I didn't know" is no excuse; adopt only code you understand and have verified.
2. **Can I use a personal ChatGPT account for work questions?** No, not even for general or public questions. Use an approved tool through an organisation account.
3. **Must AI use be recorded?** Yes: the AI usage log, plus which phase, tool and purpose in ADRs or the project diary.
4. **Can AI code go straight to production?** Only after review and verification: run it, security-check it, review it, and understand it.
5. **Learning prompting?** Training, the tools' official docs, and 2.2.
6. **What if the AI tool updates?** The AI lead assesses updates. Don't switch versions or services on your own. If you notice new features or changed data handling, tell the AI lead before using them more widely.
7. **What if AI produces discriminatory or inappropriate code?** Don't adopt it; report it. If adopted code affects users, treat it as an incident (1.4.5). Record the tool, input and output when reporting.
8. **Contractors?** *(Government only: write the requirements into the spec and contract.)*
