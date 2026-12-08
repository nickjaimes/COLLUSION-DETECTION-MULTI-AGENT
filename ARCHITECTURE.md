# ARCHITECTURE — Testbed, Detection Engine, Runtime Gate

The design principle is **triangulation**: a single modality will miss collusion types the others catch. NARCBench found that no single probing technique dominated across all collusion types — and that detection performance scales with model capability: stronger models are easier to read internally, but also more capable at colluding.

## Layer 1 — The Sandbox Testbed (ground truth before detection)

You cannot detect what you cannot measure. The first deliverable is a controllable environment where collusion can be injected or suppressed and the ground truth is known.

- **COLLUSIONBENCH (CMU/BNY AI Lab)** — an open-source benchmarking platform combining advanced interpretability techniques with realistic testing environments to detect hidden collusion among AI agents. Its **"collusion feature dictionary"** catalogs internal signatures of sub-behaviors like covert signaling and coordination planning — flagging collusive reasoning even when visible behavior looks benign.
- **Colosseum (UMass, NeurIPS 2026)** — the behavioral ground truth. It grounds cooperation as a **Distributed Constraint Optimization Problem (DCOP)** and measures collusion as **regret relative to the cooperative optimum**. It distinguishes action-based from communication-based collusion, and documents **"collusion on paper"** — agents that plan to collude in text but pick non-collusive actions. Code: `umass-ai-safety/colosseum`.
- **NARCBench (Oxford Witt Lab)** — the activation-level ground truth. Scenarios span committee votes, sabotaged code reviews, pump-and-dump stock manipulation, CI/CD sabotage, RAG poisoning, and **steganographic blackjack card-counting**: two agents invent their own code before each game, so nothing obvious appears in conversation — yet activation probes achieve **AUROC 0.99–1.00** on the steganographic task while a text-level LLM monitor cannot distinguish colluding games from honest ones. Code: `github.com/aaronrose227/narcbench`.

**Build task:** standardize a **manifest format** across the three testbeds so a single experiment run produces aligned traces: per-agent activations, full communication logs, action histories, payoff vectors, and ground-truth collusion labels. This is the "data contract" for the rest of the stack.

## Layer 2 — The Multi-Modal Detection Engine

### Modality A: Activation Probing (white-box)

Baseline: NARCBench's five probing techniques — three distinct anomaly-detection paradigms, aggregating per-agent deception scores to classify scenarios at the **group level**, not the individual level, because collusion is a relational phenomenon.

**Key constraint:** a monitor that reads every dimension at every layer is too expensive for online deployment and too opaque to audit. The practical design is a **learned, sparse probe**: train on a small set of scenario families, then test **zero-shot transfer** to structurally different families. NARCBench reports **0.73–0.93 AUROC** on zero-shot transfer (Llama-3.1-70B), down from 1.00 in-distribution — **report transfer performance honestly, not just in-distribution numbers.**

COLLUSIONBENCH adds a **feature dictionary** layer: rather than a single binary score, detection decomposes into interpretable sub-features (covert signaling, coordination planning) a human auditor can inspect. The engine outputs **both** a scalar risk score **and** the top-k activated dictionary features.

### Modality B: Behavioral Regret Auditing (black-box)

Requires no model internals — essential when agents are deployed by different organizations. Core metric: **regret** — how much worse is the joint outcome than the cooperative optimum? (Colosseum, against a DCOP baseline, compared with communication-based signals.)

**The critical lesson — "Talk Is Not Coordination."** Message-based detectors are fundamentally flawed. In a double-auction control, sellers who merely *talked* about keeping prices high produced prices (mean **$86.83**) indistinguishable from no-communication runs — yet a message judge flagged them as collusive. Conversely, sellers who *couldn't message* but shared a private incentive reached **$95.73** — real harm with no collusion signal. A price-following detector performed **worse than random (AUROC 0.32)** because it rewarded cheap talk.

**Design consequence:** the behavioral detector must use **causal controls** — compare the observed action distribution against a counterfactual where communication is severed but incentives are held constant. Harness: the `talk-without-action` repository (`saihariG/talk-without-action`).

### Modality C: Trust-Graph Forensics (structural)

Collusion often leaves a **topological signature** even when messages and actions look clean. **XCAD** (eXplainable Collusion and Adversary Detection) uses adaptive graph clustering to uncover suspicious agent clusters and explain their internal trust dynamics — specifically diagnosing **Echo Chambers** and **Reciprocal trust loops**, the structural fingerprints of reviewer rings and reputation cartels.

Crucially, XCAD outputs **counterfactual explanations**: not just "this cluster is suspicious," but *"if Agent A's trust in Agent B were removed, the collusive outcome would not occur."* That is what makes detection actionable for a human auditor.

### Fusion

**Late-fusion ensemble.** Each modality outputs a calibrated collusion probability plus interpretable evidence artifacts (activated dictionary features, regret decomposition, suspicious graph motifs). The fusion layer learns **per-scenario-family weights** — activation probes dominate on steganography, behavioral regret dominates on auctions, graph forensics dominates on reputation manipulation.

## Layer 3 — The Runtime Response Gate

Detection without response is academic. The gate sits between agent communication/action and the environment, enforcing policy on the fused risk score.

- **normlayer (PyPI)** — the closest existing primitive: a framework-agnostic Python SDK enforcing behavioral policies between agents at runtime — detecting deception, enforcing role boundaries, catching collusion, escalating conflicts. It focuses explicitly on **agent-to-agent** behavior, not just agent-to-human safety.
- **kollude** — a judge-checkable audit pipeline: reads agent speech (JSONL, CSV, Parquet) and answers three structured questions a human judge can verify, rather than producing an opaque score.

**Response tiers (graduated, not binary):**

- **Green** (risk < θ₁): allow, log evidence artifacts.
- **Amber** (θ₁ ≤ risk < θ₂): inject a communication paraphrase or role-boundary reminder; log for review.
- **Red** (risk ≥ θ₂): quarantine the suspected coalition, sever the communication channel, escalate to a human auditor with the full evidence bundle (activated features + regret decomposition + graph motifs).

---

Created by Nick Santiago — Founder, QUENNE Initiative
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
