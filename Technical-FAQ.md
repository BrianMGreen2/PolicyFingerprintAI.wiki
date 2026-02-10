### ❓ Technical FAQ: PolicyFingerprint™

#### **1. Why not just use a standard database log for policy tracking?**

Standard logs are **mutable** and **isolated**. A database administrator or a sophisticated attacker can alter a log entry to retroactively "authorize" a malicious action. PolicyFingerprint™ uses **Policy State Hashing (PSH)** to create a cryptographic bond between the policy and the action. If the fingerprint is tampered with, the audit trail breaks immediately—making the governance record immutable and verifiable.

#### **2. How does this differ from traditional "Guardrails"?**

Guardrails (like LlamaGuard or NeMo) are often **probabilistic**; they "guess" if an action is safe based on a model's interpretation. PolicyFingerprint™ introduces a **Deterministic Veto**. It doesn't ask the model if the action "feels" safe; it checks if the action's PSH matches the strictly canonicalized policy bundle. If there is no match, the system kernel blocks the command—zero guesswork involved.

#### **3. Does calculating a PSH introduce significant latency?**

No. By using **JSON Canonicalization Scheme (RFC 8785)** and SHA-256, the overhead is measured in microseconds. For agentic workflows where LLM inference takes seconds, the cryptographic verification layer is effectively instantaneous.

#### **4. What if my policy bundle contains sensitive "Secret" data?**

This is where **Selective Disclosure** via Merkle Trees becomes critical. You can hash individual components of your policy (e.g., specific retrieval rules or API keys). When an auditor needs proof of compliance, you provide a **Merkle Proof** that confirms the sensitive rule was followed without ever revealing the secret content itself.

#### **5. Is this a new Blockchain?**

No. While it uses blockchain-adjacent primitives (hashes, Merkle Trees, immutability), PolicyFingerprint™ is a **governance standard**, not a distributed ledger. It is designed to be integrated into existing runtimes like **OpenClaw** or enterprise cloud environments without the overhead of a decentralized network.

---
