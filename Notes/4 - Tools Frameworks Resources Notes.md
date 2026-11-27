# Tools, Frameworks & Resources - The AI-Security Practitioner's Toolkit

> Speaker notes. Dense, bullet-form. Extends the deck with quick-start commands, deeper framework detail, extra tools, and lifecycle mapping.

---

## 0. One-line thesis
- **You don't need to reinvent the wheel** - every AI vulnerability already maps to a control that exists today. The frameworks are the map.
- Five categories, one stack: **Governance sets the goals → catalogs name the controls → threat bases describe the attacks → tools test and defend.**
- Verified current for **2026**; each item has an official link.

---

## 1. Every vuln already maps to an existing control
| What gets exploited | The control that already covers it |
|---|---|
| Prompt injection on an SQL agent | **SI-10 · AC-6 · CM-7** (input validation, least privilege, least functionality) |
| EchoLeak zero-click exfiltration | **SC-7 · SI-15 · AU-2** (boundary protection, output filtering, audit logging) |
| Model theft via distillation | **SA-4 · AC-3 · AU-3** (acquisition terms, access enforcement, audit review) |
- Control codes: **NIST SP 800-53 Rev. 5.** The rest of the deck is the catalog behind that mapping.

---

## 2. The landscape - five categories
| Category | Role | Members |
|---|---|---|
| **Governance & Risk** | what "secure/compliant" means - goals & obligations | NIST AI RMF · ISO 42001 · EU AI Act · OECD |
| **Technical Control Catalogs** | how to enforce it - named, auditable controls | NIST SP 800-53 · Cyber AI Profile · COSAiS |
| **Threat Knowledge Bases** | know your adversary - the attacks to expect | MITRE ATLAS · OWASP Top 10 for LLMs |
| **Red-Team / Testing Tools** | break it first - find gaps before attackers | Promptfoo · Garak · PyRIT · FuzzyAI · DeepTeam |
| **Blue-Team / Runtime Tools** | hold the line - filter, guard, monitor in prod | LLM Guard · NeMo Guardrails · Lakera · ART |

### Tools mapped to the security lifecycle (same loop as any AppSec program)
1. **Govern** - set policy & risk appetite → AI RMF · ISO 42001
2. **Map / Threat-model** - enumerate attacks → ATLAS · OWASP
3. **Test / Red-team** - break it pre-prod → Promptfoo · Garak · PyRIT
4. **Protect / Runtime** - guard in production → LLM Guard · Lakera
5. **Monitor / Respond** - log, detect, recover → 800-53 AU · IR-4
- **Findings feed back into govern & threat-model** (closed loop).

---

## 3. Section 01 · Governance, Risk & Regulation

### NIST AI RMF - the de facto US baseline
- **What**: voluntary framework (**AI RMF 1.0, 2023**) for managing AI risk across the lifecycle. **Generative AI Profile (NIST AI 600-1, 2024)** adds LLM-specific guidance.
- **Four core functions**: **GOVERN** (culture & accountability) · **MAP** (context & risks) · **MEASURE** (analyze & track) · **MANAGE** (prioritize & act).
- **When**: **first.** Common language you map everything else back to. No legislation required to adopt.
- **Maps to**: ISO 42001 · EU AI Act · 800-53. **No formal certification.**
- Link: `nist.gov/itl/ai-risk-management-framework`

### ISO/IEC 42001 - the certifiable one
- **What**: first international standard for an **AI Management System (AIMS)**, published **Dec 2023**. Structured like ISO 27001 - **Clauses 4–10 + Annex A controls.**
- **When**: when customers/partners/regulators want **third-party proof**, not self-attestation. Certificates run **3 years** with **annual surveillance audits.**
- **Where it fits**: the governance wrapper around your whole AI program; **crosswalks cleanly** to NIST AI RMF and the EU AI Act (evidence collected once).
- Auditor competence per **ISO/IEC 42006:2025.**
- Link: `iso.org/standard/42001`

### EU AI Act & OECD Principles
- **EU AI Act** - **Regulation (EU) 2024/1689**, risk-based law:
  - **Four risk tiers**; unacceptable-risk uses **banned since Feb 2025.**
  - **GPAI / foundation-model duties** in force since **Aug 2025.**
  - High-risk duties **deferred by the Digital Omnibus**: Annex III → **Dec 2027**, Annex I → **Aug 2028.**
  - Transparency (AI-content labelling) still lands **Aug–Dec 2026.**
- **OECD AI Principles** - global alignment baseline (2019, upd. 2024):
  - Adopted by **40+ countries**; reference point behind most national AI strategies.
  - Principles: inclusive growth · human-centred values · transparency · robustness · accountability.
  - Maps directly onto NIST AI RMF; **non-binding** but the lingua franca for cross-border policy.
- **Design for the strictest standard**: build to **EU AI Act + NIST + OWASP** → covered no matter how rules shift.
- Links: `artificialintelligenceact.eu` · `oecd.ai/en/ai-principles`

### Scenario - the four frameworks applied to "FinBot" (a finance chatbot)
> FinBot answers customer questions on balances, transactions and products. Reuse this running example when explaining each framework.

- **NIST AI RMF → repeatable risk loop:**
  - GOVERN: name an AI owner, write an AI-use policy, set risk appetite ("FinBot informs, never advises").
  - MAP: flag data it touches (PII, balances, transactions); list risks (injection, wrong balances, bad advice).
  - MEASURE: red-team for injection; track hallucination rate; test answers for bias across customer groups.
  - MANAGE: guardrails live (PII filter, disclaimers, hand-off); monitor, log, review after each model change.
- **ISO 42001 → Plan-Do-Check-Act (auditable, not ad hoc):**
  - PLAN: set AI policy & objectives; assign roles; run risk & impact assessment.
  - DO: implement controls (guardrails, access limits, logging, staff training).
  - CHECK: monitor, measure, internally audit against objectives.
  - ACT: fix gaps, update policy, carry lessons into the next release. **Continual improvement - the loop never stops.**
- **EU AI Act → risk tier depends on what you let FinBot do:**
  - Unacceptable risk → **banned** (social scoring, manipulation).
  - **Q&A assistant → LIMITED RISK**: tell users they're talking to an AI (**Art. 50**); label AI-generated content. *That's essentially the whole duty.*
  - **Add credit/eligibility calls → HIGH RISK**: risk management, data governance, logging, human oversight, **conformity assessment before go-live (Annex III).**
  - Minimal risk → most AI (spam filters, search), no extra duties.

---

## 4. Section 02 · Technical Control Catalogs

### NIST SP 800-53 - the catalog you already know
- **1,000+ battle-tested controls.** The same ones securing federal systems map straight onto AI agents.
| Control | Name | For AI |
|---|---|---|
| **AC-6** | Least Privilege | scope agent permissions to the minimum - the real trust boundary |
| **SI-10** | Input Validation | prompt sanitization & injection screening before the model |
| **SC-7** | Boundary Protection | egress controls & classifiers to stop data exfiltration |
| **AU-2 / AU-3** | Audit Logging | log every query, tool call, decision the agent makes |
| **CM-7** | Least Functionality | restrict tools & stored procedures the agent can invoke |
| **IR-4** | Incident Response | AI-specific runbooks for when a control fails |
- Latest: **Release 5.2.0 (Aug 2025)** - hardens software-update & patch integrity per EO 14306.
- Link: `csrc.nist.gov/pubs/sp/800/53/r5`

### NIST's AI-specific layer (arriving now - track it; auditors will reference in 2026)
- **Cyber AI Profile (NIST IR 8596)** - bridges AI risk into **Cybersecurity Framework 2.0** across three lenses: securing AI systems · using AI for defense · defending against AI-enabled threats. *Preliminary draft, Dec 2025.*
- **Control Overlays / COSAiS (NIST IR 8605 series)** - SP 800-53 overlays tailored to specific AI use cases (**predictive, generative, agentic**) → reuse existing controls instead of inventing new ones. *In development, 2025–26.*
- **Don't wait for the final drafts** - existing 800-53 controls are actionable today; overlays just make the AI tailoring official.
- Links: `csrc.nist.gov/pubs/ir/8596/iprd` · `csrc.nist.gov/projects/cosais`

---

## 5. Section 03 · Threat Knowledge Bases

### MITRE ATLAS - "ATT&CK for AI"
- **What**: living matrix of adversary tactics, techniques & real-world case studies against AI systems - the same mental model your SOC uses for ATT&CK.
- Counts (v5.4.0, Feb 2026): **16 tactics · 84 techniques · 56 sub-techniques · 42 case studies.**
- **When**: threat-modeling & red-team planning - pick techniques that apply to your architecture, design detections for each.
- **2026 focus**: agentic-AI techniques. Navigator & Arsenal tools are **free.**
- Key techniques referenced in this workshop: **AML.T0024.002 (Extract ML Model)**, **AML.T0048.004 (ML IP Theft)**, exfiltration techniques (EchoLeak).
- Link: `atlas.mitre.org`

### OWASP Top 10 for LLM Applications (v2025, published Nov 2024)
| ID | Risk | ID | Risk |
|---|---|---|---|
| **LLM01** | Prompt Injection | **LLM06** | Excessive Agency |
| **LLM02** | Sensitive Info Disclosure | **LLM07** | System Prompt Leakage |
| **LLM03** | Supply Chain | **LLM08** | Vector & Embedding Weaknesses |
| **LLM04** | Data & Model Poisoning | **LLM09** | Misinformation |
| **LLM05** | Improper Output Handling | **LLM10** | Unbounded Consumption |
- See also the emerging **OWASP Top 10 for Agentic Applications.**
- Link: `genai.owasp.org/llm-top-10`

---

## 6. Section 04 · The Tools Arsenal
> Open-source unless noted. **Verify licence & maintenance before adopting - this space moves fast.**

### Red team - offensive testing (break it before attackers do)
- **Run pre-production**: pick target → generate attacks → LLM-as-judge scores each response → report & gate the deploy (mapped to OWASP/ATLAS).
- **2026 shift**: single-turn probing → **agentic orchestration.** Modern tools run adaptive, **multi-turn campaigns** - Promptfoo's **Hydra**, PyRIT's orchestrators, FuzzyAI's **Crescendo** - that escalate and pivot automatically.

**Promptfoo - the dev-first flagship**
- CLI + library for evaluating & red-teaming LLM apps. Auto-generates adversarial tests across **50+ vulnerability types**, grades with an LLM judge.
- **Licence**: MIT. **Maintainer**: now part of OpenAI (2026); project remains open source.
- Interface: CLI · library · web UI. Mappings: OWASP · NIST · ATLAS. One config line turns on all three.
- Fits: Test/red-team stage + deploy gate.
- `github.com/promptfoo/promptfoo` · `promptfoo.dev`

**Garak - the "nmap for LLMs"** (NVIDIA · Apache 2.0)
- Probe-based scanner firing a wide library of known attacks (injection, jailbreak, toxicity, data leakage); reports what lands.
- Reach for it: fast, broad coverage of known weaknesses, almost no setup.
- `github.com/NVIDIA/garak`

**PyRIT - Python Risk Identification Toolkit** (Microsoft AI Red Team · MIT)
- Orchestration framework for **multi-turn, multi-modal** attack campaigns (Crescendo, TAP, Skeleton Key) with human-in-the-loop.
- Reach for it: deeper, programmatic red-team ops, especially Azure-heavy stacks.
- `github.com/Azure/PyRIT`

**FuzzyAI - jailbreak fuzzer** (CyberArk Labs, now part of Palo Alto Networks · OSS)
- Mutates prompts with **genetic algorithms** (ArtPrompt, many-shot, Crescendo), hunting **novel** bypasses, not replaying known ones.
- Reach for it: threat model includes attackers who craft **new** attacks.
- `github.com/cyberark/FuzzyAI`

**DeepTeam - structured red-team framework** (Confident AI · OSS)
- Python framework on **DeepEval**: 50+ vuln types, multi-turn attacks, pass/fail scoring, built-in guardrails.
- Reach for it: **OWASP-LLM & NIST-AI-RMF-mapped** results out of the box, via CLI or Python.
- `github.com/confident-ai/deepteam`

### Blue team - runtime defense (hold the line in production)
- **Wrap the model call**: scan inputs before the model sees them, scan outputs before anyone trusts them.
- **Filter cheaply first, reach the expensive model last** - same "defense-in-depth, cheapest layer first" logic as a WAF.

**LLM Guard** (Protect AI, now Palo Alto Networks · MIT)
- Composable **input scanners** (prompt injection, PII, secrets, banned topics) + **output scanners** (leakage, relevance, safety) chained around model calls.
- Reach for it: drop-in, **self-hosted** validation layer - scanned data never leaves your environment.
- `github.com/protectai/llm-guard`

**NeMo Guardrails** (NVIDIA · Apache 2.0)
- Programmable **rails** - topical, safety, dialog-flow control in a modeling language (**Colang**).
- Reach for it: constrain conversation **flow** & enforce policy, not just scan single messages.
- `github.com/NVIDIA/NeMo-Guardrails`

**Lakera Guard** (Lakera, a Check Point company · commercial, free tier)
- Managed API for real-time prompt-injection & content defense, tuned on the **Gandalf** adversarial dataset. Low-latency, 100+ languages.
- Reach for it: production defense as a **single API call** vs self-hosting.
- `lakera.ai`

**ART - Adversarial Robustness Toolbox** (LF AI & Data, orig. IBM · MIT)
- Attacks & defenses for **classical ML**: evasion, poisoning, extraction, inference across many frameworks.
- Reach for it: securing **predictive/vision/tabular** models, not just LLMs.
- `github.com/Trusted-AI/adversarial-robustness-toolbox`

**Guardrails AI** (Apache 2.0)
- Composable input/output **validators** from Guardrails Hub (injection, PII, toxicity, hallucination, format checks) + structured-output (JSON) enforcement.
- Reach for it: big library of pluggable checks to chain into Input/Output Guards.
- `github.com/guardrails-ai/guardrails`

**Microsoft Presidio** (MIT)
- Context-aware **PII detection & anonymization**: Analyzer finds names/cards/account/ID numbers; Anonymizer masks/redacts/encrypts across text, images, tables.
- Reach for it: strip PII from prompts, RAG context & logs so sensitive data never reaches the model.
- `github.com/microsoft/presidio`

**Deprecated - Rebuff** (self-hardening injection detection) - archived 2025. For that job today: **LLM Guard's injection scanner** or **Lakera Guard.**

---

## 7. Section 05 · Real-world impact - the Copilot zero-click
- **EchoLeak (2025)** chained the exact techniques this catalog defends against - **in production, not a demo.**
- Every step maps to a control here:
  - **Indirect injection** (hidden in an email body) → **SI-10 · OWASP LLM01.**
  - **Auto-processed** (assistant reads it, no click).
  - **Data exfiltrated** (embedded in a rendered image URL) → **SC-7 · LLM02.**
  - **CSP bypassed** (via an allowlisted domain) → ATLAS exfiltration techniques.
  - Plus **AU-2** (logging).
- **Takeaway**: these tools/frameworks aren't box-ticking - **any one of them, in place, breaks this chain.**

---

## 8. The catalog (quick reference)

### Frameworks & threat bases
| Resource | Category | For | Link |
|---|---|---|---|
| NIST AI RMF | Governance | voluntary AI risk method (G/M/M/M) | nist.gov/itl/ai-rmf |
| ISO/IEC 42001 | Governance | certifiable AI management system | iso.org/standard/42001 |
| EU AI Act | Regulation | risk-based AI law; high-risk 2027–28 | artificialintelligenceact.eu |
| OECD AI Principles | Governance | global alignment baseline | oecd.ai/en/ai-principles |
| NIST SP 800-53 | Controls | 1,000+ controls (Rev. 5) | csrc.nist.gov/pubs/sp/800/53/r5 |
| Cyber AI Profile | Controls | CSF 2.0 profile for AI (IR 8596, draft) | csrc.nist.gov/pubs/ir/8596 |
| COSAiS overlays | Controls | 800-53 overlays for AI (IR 8605, draft) | csrc.nist.gov/projects/cosais |
| MITRE ATLAS | Threat base | adversary TTP KB (ATT&CK-style) | atlas.mitre.org |
| OWASP Top 10 for LLMs | Threat base | 10 critical LLM-app risks (2025) | genai.owasp.org/llm-top-10 |

### Tools & resources (OSS unless marked)
| Tool | Category | For | Link |
|---|---|---|---|
| Promptfoo | Red team | dev-first eval & red-team, 50+ plugins (MIT) | github.com/promptfoo/promptfoo |
| Garak | Red team | probe-based scanner (NVIDIA) | github.com/NVIDIA/garak |
| PyRIT | Red team | multi-turn orchestration (Microsoft) | github.com/Azure/PyRIT |
| FuzzyAI | Red team | GA jailbreak fuzzer (CyberArk) | github.com/cyberark/FuzzyAI |
| DeepTeam | Red team | OWASP/NIST-mapped suite | github.com/confident-ai/deepteam |
| LLM Guard | Blue team | self-hosted I/O scanners (Protect AI) | github.com/protectai/llm-guard |
| NeMo Guardrails | Blue team | programmable rails (NVIDIA) | github.com/NVIDIA/NeMo-Guardrails |
| Lakera Guard | Blue team | managed defense API (Check Point) | lakera.ai |
| ART | Blue team | adversarial robustness for ML | github.com/Trusted-AI/ART |
| Guardrails AI | Blue team | composable validators (Apache 2.0) | github.com/guardrails-ai/guardrails |
| Microsoft Presidio | Blue team | PII detection & anonymization (MIT) | github.com/microsoft/presidio |
| OWASP GenAI Project | Resource | community hub: lists, guides, CTFs | genai.owasp.org |

---

## 9. Get started - your first five moves
1. **Test something** - point Promptfoo or Garak at one AI system you own. See what breaks.
2. **Map something** - take one finding, map it to NIST 800-53 + OWASP LLM Top 10.
3. **Guard something** - deploy one input/output scanner or guardrail in front of that system.
4. **Adopt a framework** - pick NIST AI RMF as your baseline; align ISO 42001 / EU AI Act from there.
5. **Teach someone** - share what you found. Spreading it is how the whole org gets safer.

### Quick-start commands (add value for hands-on attendees)
```bash
# Promptfoo - spin up an OWASP LLM red-team eval
npx promptfoo@latest redteam init
npx promptfoo@latest redteam run

# Garak - broad scan against an OpenAI-compatible endpoint
python -m pip install garak
python -m garak --model_type openai --model_name gpt-4o-mini --probes promptinject

# LLM Guard - input scanning in a few lines
pip install llm-guard
# from llm_guard.input_scanners import PromptInjection

# Presidio - PII detection
pip install presidio-analyzer presidio-anonymizer
```
*(Verify exact flags against each project's current docs - APIs move fast.)*

---

## 10. The takeaway
- **The wheel already exists. Your job is to assemble it.**
- **Govern with a frame** - NIST AI RMF + ISO 42001 set the goals.
- **Enforce with controls** - 800-53 names them; ATLAS & OWASP name the attacks.
- **Test, then defend** - red-team tools break it; runtime tools hold the line.
- Keep the links - they're all official sources. **Go build something safer.**
