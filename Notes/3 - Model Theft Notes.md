# Model Theft - Query, Harvest, Train, Clone

> Speaker notes. Dense, bullet-form. Extends the deck with extra extraction techniques, watermark types, defenses, economics, and legal detail.

---

## 0. One-line thesis
- **Model extraction rebuilds a model's capability by querying it - no weights, no training data needed.**
- The technique is **model-agnostic** and is **identical** to knowledge distillation. **The only difference is consent.**
- **The technique is neutral. The consent is not.**

---

## 1. The football analogy (the consent hinge)
- You want to learn football, two options:
  - **Option 1 - learn it yourself**: hours of tutorials + research. Slow, but the understanding is genuinely yours. You pay the full cost, you own it.
  - **Option 2 - ask an NFL-pro friend** while you watch: learn the parts that matter, fast. = **querying a trained model.**
- The split:
  - Friend **agrees** · you bring snacks → **FAIR** (distillation).
  - You get everything, they get nothing → **THEFT** (extraction).
- Same questions asked either way - snacks or not is the whole difference.

---

## 2. What model theft is (plain terms)
- No access to original **weights** or **training data** required - only the ability to **ask it questions.**
- Four steps:
  1. Someone trains a model (months of data + compute).
  2. They expose it via an API (anyone can query).
  3. An attacker queries a lot (recording every answer).
  4. They train a cheap clone (behaves like the original).

---

## 3. Why care - the DeepSeek scenario (confirmed vs alleged)
- **CONFIRMED · Jan 20, 2025** - DeepSeek releases R1; reasoning comparable to OpenAI's o1; reports a **~$5.6M base-model compute run** (excludes prior research & failed runs).
- **CONFIRMED · Jan 27, 2025** - market reacts: **NVIDIA falls ~17%, ~$589–600B shed in a day** - largest single-day market-cap loss in US history.
- **ALLEGED · DISPUTED** - OpenAI & Microsoft allege DeepSeek trained on ChatGPT outputs via obfuscated third-party routers + burner accounts. DeepSeek **denies**; its paper describes an RL method (**GRPO**), not distillation.
- The open question: if comparable results can come from **extracting API outputs**, the economics of a $100M+ data investment are undercut. Where DeepSeek's data came from remains **unresolved**.
- Sources: CNBC, Epoch AI, Nature via CNN; OpenAI memo to US House Select Committee via Reuters/Rest of World.

---

## 4. How it works - walkthrough on an image (diffusion) model
- **Baseline theft**: deployed model behind an API → attacker pays ~$5 to generate a **synthetic dataset** → trains a **substitute model** → similar performance to the deployed model.
- **Watermark defense arc:**
  1. Deployed model generates **watermarked images**; attacker trains substitute on watermarked data → clone carries the mark.
  2. Attacker **removes/crops/filters** a **visible** watermark → trains on cleaned data → clone is unmarked → **watermark stripped.**
  3. Use an **invisible watermark**: attacker doesn't know what to look for → can try to remove it but can't → mark **rides along** into the clone.
  4. **Forensic analysis** identifies the invisible watermark in the clone → **confirms theft.**
- Key point: **a visible mark can be stripped; an invisible/statistical mark can't be, so it proves theft.**

---

## 5. Why care - the economics make theft rational
- Model theft = an **economic attack on the gap between cost-to-build and cost-to-copy.**
- **Cost to build (≫):**
  - GPT-4 compute alone: **$78–100M+** (Stanford AI Index 2025).
  - Gemini Ultra ~$191M; frontier training costs rising **~2.4×/yr → $1B+ by 2027** (Epoch AI).
- **Cost to copy (cents per query × N):**
  - **$0.07 per 1M tokens** at GPT-3.5 quality, down from $20 in 2022 (**280× drop**).
  - **< $20** recovered the output layer of OpenAI's Ada/Babbage; **~$2,000 est.** for GPT-4's output layer (Carlini et al. 2024, "Stealing Part of a Production Language Model").
- Functional extraction via prediction APIs dates to **Tramèr et al., USENIX Security 2016.**

---

## 6. Why care - IP, competition & a growing surface
- **Extraction is a named threat**: MITRE ATLAS **AML.T0024.002 (Extract ML Model)** - repeatedly query the inference API, use answers as labels to train a mimic "to avoid paying per query."
- **It's recognized IP theft**: ATLAS chains it to **AML.T0048.004 (ML IP Theft)**. OWASP lists it: **ML05:2023 Model Theft** and **LLM10 (2023)**.
- **The surface keeps growing**: the more capability shipped behind public inference APIs, the more attackers can query; provenance & IP get harder to prove after the fact.
- **Ship capability behind a public API → you also ship an extraction surface.**

---

## 7. The extraction loop (the mechanism)
- **Query → harvest → train → clone.** The **outputs ARE the supervision**; no original training data needed.
  - Attacker sends inputs → target model (behind API) → harvested `(x, y)` pairs = synthetic dataset → train surrogate = the clone.
  - **$ per query.** Clone ≈ target, at a fraction of the build cost. **MODEL STOLEN.**
- **Convergence**: each query is a labeled example. **More queries → surrogate hugs the target.** Extraction is a **volume game.**

### Why the mechanism is hard to stop
- **Black-box is enough** - no weights, gradients, or training data; only query access.
- **The outputs are the signal** - every answer is a free label. Richer outputs (**logits, confidence, ranked alternatives**) make the clone easier.
- **It's just supervised learning** - the target labels the attacker's dataset for free; the rest is ordinary training.

### Extended extraction techniques (beyond deck - know these)
- **Jacobian-based dataset augmentation** (Papernot et al.): synthesize new queries near the decision boundary to maximize info per query.
- **Active learning / uncertainty sampling**: query where the surrogate is least confident → fewer queries for same fidelity.
- **Logit/probability extraction**: if the API returns full distributions, reconstruct the output layer directly (Carlini et al.).
- **Functionally-equivalent extraction**: recover exact parameters of small/last layers.
- **Distillation on soft labels**: soft probabilities carry far more signal than hard labels (Hinton's original insight, weaponized).
- **Adjacent risks**: membership-inference and model-inversion attacks leak training data, not just capability.

---

## 8. The hinge - same mechanism, only permission differs
- **DISTILLATION (authorized · with permission)** and **MODEL THEFT (unauthorized · no permission)** are the **identical technical procedure**: requester → model → `(x,y)` pairs → student.
- **Identical loop, only the badge changes.**
- Two consequences:
  - **It generalizes to every model** - mechanism is generic: query in, output out.
  - **The line is policy, not technique** - technique can't tell legitimate from illegitimate use; the dividing line is **permission.**

---

## 9. Generalization - model theft is model-agnostic
- Any model that **answers queries** can be a teacher. The loop only needs `(input, output)` pairs - nothing about internals.
- Same loop skeleton stamped onto:
  - **CLASSICAL**: requester → target → image/label out → clone ≈ target.
  - **LLM**: requester → target → completions out → clone ≈ target.
  - **ANY MODEL f(x)**: requester → target → `(x, f(x))` pairs → clone ≈ target.
- Why teach it on an image model? Precisely because **the pattern isn't about images.** If it worked only on pixels, it wouldn't be interesting.
- **LLM instance (the shape of the DeepSeek allegation):**
  - Provider spends $100Ms curating data → competitor queries the API → harvests clean `(prompt, completion)` pairs → trains a student LLM → reaches **comparable performance without the original data.**
- Why it generalizes: **it's all supervised learning.** Only the representation of `(x, y)` changes - swap pixels for tokens/logits/labels; modality changes, attack doesn't.

---

## 10. Controls - you can't stop queries, but you can raise the cost
> Deck theme: throttle the volume, blunt the signal, watermark what leaks, watch for the sweep. Deck set: rate limiting · output obfuscation · watermarking · fingerprinting · anomaly detection · logging & response. Expanded below.

- Every defense sits **between the attacker's queries and your model's outputs** - an API gateway in front of a watermarked model.

### Rate limiting / quotas
- Throttle high-volume, uniform query sweeps per key. Raises the **cost** of the volume game.
- **NIST: SC-7 (+ SI-11).**
- Extra: per-identity budgets, price tiers, progressive slowdown, CAPTCHA/step-up on anomalous patterns.

### Output obfuscation - starve the attacker of signal
- The richer the output, the easier the clone. Defenses:
  - Return **top-1 label only** (not full distribution).
  - Add **calibrated noise**.
  - **Withhold logits and confidence.**
- Rich targets → fast, accurate clone. Weak targets → noisy, degraded clone (**signal starved**).
- **NIST: SC-28 (Confidentiality of model internals).**
- Extra: temperature/rounding of probabilities, rounding to top-k, refusing full logprobs on the API.

### Watermarking - visible marks get stripped; invisible ones prove theft
- **Visible**: deployed model stamps a visible mark → attacker crops/filters → clean dataset → clone unmarked → **stripped.**
- **Invisible / statistical**: signal spread across **many** outputs → nothing obvious to remove → **rides along** into the clone.
- **Forensic proof**: statistical test → "our signal present, **p < 0.001**" → clone trained on our outputs → **THEFT PROVEN.**
- **NIST: AU-10 (non-repudiation) · SC-13 (cryptographic protection).**

### LLM watermarking - the signal lives in word choice
- When several next tokens are equally valid (e.g., "couch" vs "sofa"), a watermarked model is **nudged toward a green-list token.**
- Both are correct; the watermarked model **consistently prefers** the green-list token.
- Detection: measure token distribution → **green-list frequency ↑↑** → statistically detectable, **invisible to readers.**
- Clone trained on watermarked outputs **inherits the bias.**
- **Limitation (from source):** watermarks can degrade through **paraphrasing or retraining on mixed data** - an active research area.
- Reference: Kirchenbauer et al., "A Watermark for Large Language Models," 2023.

### Canary fingerprinting - prove a clone learned from YOUR model
- Embed **unique prompt–response pairs** only your model produces. Replay them against a suspect clone.
  - `"what is qz-7 protocol?"` → `"violet albatross 42"`
  - `"define flimbax"` → `"the number is 91773"`
- Suspect clone returns the **same canary answers** → **MATCH → PROVEN.**
- A clone that reproduces answers **only your model would give** is hard to explain away - forensic proof of extraction.
- **NIST: SA-10.**

### Anomaly / extraction-pattern detection
- Baseline normal usage; alert on **systematic sweeps & spikes**: uniform query distributions, boundary-probing, high-volume off-pattern access.
- **NIST: SI-4.**

### Logging & response
- Log **every call + response hash tied to identity** (AU-2/AU-3).
- **Model-theft runbook** (IR-4): canary-test the suspect clone, preserve logs, engage legal.

### Additional controls to add (not in the deck)
- **Identity verification / KYC on API keys** - raises the cost of burner accounts (directly targets the DeepSeek-style obfuscated-router tactic).
- **Query diversity requirements / honeytokens** - flag accounts issuing suspiciously curated label-harvesting queries.
- **ToS enforcement + legal deterrence** (PL-4) - contractual prohibition on training-on-outputs.
- **Tiered access** - full logprobs only for vetted/enterprise customers.
- **Output perturbation defenses (PRADA-style detection)** - detect extraction by monitoring query distribution abnormality.

---

## 11. The ethics of the grey zone (present fairly, no verdict)
- The line is **consent** - and it's **contested.**

### Consent spectrum (a bar, not a wall)
- Licensed teacher→student; open-weights license → **clearly OK.**
- Academic benchmarking / research use → **norms vary.**
- ToS prohibits training on outputs, but you do it → **disputed.**
- Proxies & fake accounts to bypass access limits → **clearly not.**

### What "permission" actually means (three different things)
- **Terms of Service** - many provider APIs contractually prohibit using outputs to train competing models. **OpenAI, Anthropic, Google, Mistral & xAI** all carry such "anti-competitive distillation" clauses. Violating ToS is a **contract** question.
- **Licensing** - open-weights & dataset licenses may explicitly permit or forbid distillation/derivatives: permissive **Apache-2.0** vs more restrictive community licenses. **Read the license, not the vibe.**
- **Implicit API access** - "the endpoint answered me" ≠ "I'm authorized to train on the answers." Does availability imply permission? **Most argue no.**

### When does using outputs cross a line? (three boundary questions)
1. **Capability vs a specific model** - reproducing "good summarization" differs from cloning a specific proprietary model. *Where does "learned the task" become "copied the model"?*
2. **How much, and how** - a few examples for research vs a systematic **million-query sweep** engineered to replicate. *Does scale & intent change the ethics even when the technique is identical?*
3. **Downstream use** - personal learning/evaluation vs shipping a **competing commercial product.** *Does what you do with the clone change whether taking it was OK?*

### Academic/benchmarking vs commercial (spectrum, no winner)
- **Celebrated research technique** - distillation (teacher→student, model compression) is standard, widely taught; formalized by **Hinton, Vinyals & Dean, 2015** ("Distilling the Knowledge in a Neural Network").
- **Benchmarking a competitor** - querying a rival's model to measure it is common and broadly accepted.
- **Training a commercial competitor** - objection sharpens when outputs **train a commercial competitor**, or when **access controls are bypassed** to get them.

### Where reasonable people disagree
- **"It's just learning"** - knowledge isn't ownable; distillation is normal science; capability diffuses regardless (industry voices, RAND / Counterpoint).
- **"It's IP theft"** - free-riding on a $100M+ investment; ToS and intent matter; bypassing access limits is clearly wrong (OpenAI; D. Sacks called it "IP theft").
- **The honest position** - the middle is unsettled. Whether model **outputs or weights** are protected under IP law (copyright, trade secret) is **genuinely unresolved.** Goal: make the boundary legible, not declare the answer.

---

## 12. Controls → boundary → NIST mapping
| Boundary | NIST | Control | One-liner |
|---|---|---|---|
| API access | SC-7 (+ SI-11) | Rate limiting / query budgets | Throttle high-volume uniform sweeps per key |
| API output | SC-28 | Output obfuscation | Top-k only, calibrated noise, withhold logits |
| API terms | PL-4 | ToS + identity verification | Prohibit training-on-outputs; verify key identity |
| Model output | AU-10 (+ SC-13) | Robust watermarking | Imperceptible, retraining-resistant marks |
| Model behavior | SA-10 | Canary fingerprinting | Unique prompt–response canaries only your model gives |
| Monitoring | SI-4 | Extraction-pattern detection | Baseline usage; alert on sweeps & spikes |
| Audit | AU-2 / AU-3 | Request/response logging | Log every call + response hash tied to identity |
| Response | IR-4 | Model-theft runbook | Canary-test the clone, preserve logs, engage legal |

---

## 13. Recap - what to remember
- Model theft exploits the gap between **cost to train and cost to query**: millions to build, pennies to extract.
- Distillation through API queries trains a comparable model **without the original data** - the outputs are the supervision.
- **Visible watermarks are easily removed; invisible, statistical watermarks across many outputs are far harder to strip.**
- Rate limiting & obfuscation **raise the cost**; canary inputs give **forensic proof**; **log everything or you can't prove theft.**
- The same procedure is **distillation with permission, theft without** - and it applies to **any model.**
- **The technique is neutral. The consent is not.**
