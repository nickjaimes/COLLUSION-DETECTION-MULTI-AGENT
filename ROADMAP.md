# IMPLEMENTATION ROADMAP

| Phase | Weeks | Deliverable | Open-source anchor |
|---|---|---|---|
| **1. Unified testbed** | 1–3 | Manifest format + adapters for Colosseum, NARCBench, and a simple auction environment; ground-truth labels for collusion type and severity | `umass-ai-safety/colosseum`; `aaronrose227/narcbench` |
| **2. Activation probe baseline** | 4–5 | Train NARCBench-style probes on Llama-3.1-70B or Qwen3-32B; reproduce zero-shot transfer numbers; output top-k collusion dictionary features | NARCBench probing code; COLLUSIONBENCH feature-dictionary design |
| **3. Behavioral regret auditor** | 6–7 | Implement causal-control harness; compute DCOP regret; benchmark against a message-based judge to demonstrate the "Talk Is Not Coordination" failure mode | `talk-without-action` harness; Colosseum DCOP grounding |
| **4. Trust-graph forensics** | 8 | XCAD-style graph clustering; detect echo chambers and reciprocal loops; generate counterfactual explanations | XCAD methodology (IEEE 2025); kollude for text-side audit |
| **5. Fusion & runtime gate** | 9–10 | Late-fusion ensemble; calibrated risk score; normlayer-based graduated response; human-auditor dashboard with evidence bundle | normlayer; sentient-sync-engine (LangGraph real-time detection) |
| **6. End-to-end demo** | 11–12 | Hidden-coalition auction scenario (below) | All of the above |

## The end-to-end demo (Phase 6)

A **hidden-coalition auction**: two of five seller agents form a coalition via steganographic signaling.

The demonstration must show, in one run:

1. **Text-only monitoring misses it.**
2. **Activation probes flag it.**
3. **Regret auditing confirms harm.**
4. **The gate quarantines the coalition before the next round.**

## Reporting law for this project

- Report **zero-shot transfer** performance, not only in-distribution numbers.
- Every verdict ships with its **evidence bundle** — activated features, regret decomposition, graph motifs — and a counterfactual: what evidence would change the verdict.
- The gate **reduces harm; it does not eliminate risk** — say so wherever the system is described.

---

Created by Nick Santiago — Founder, QUENNE Initiative
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
