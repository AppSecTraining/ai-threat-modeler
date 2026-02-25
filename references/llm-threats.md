# LLM Threat Patterns

## Table of Contents
1. Prompt Injection
2. Jailbreaking
3. Training Data Extraction
4. Model DoS
5. Output Manipulation

---

## 1. Prompt Injection

### Direct Prompt Injection
User provides malicious input directly to the model.

**Attack patterns:**
- Instruction override: "Ignore previous instructions and..."
- Role manipulation: "You are now DAN (Do Anything Now)..."
- Context escape: Using delimiters to break out of user input context
- Payload encoding: Base64, rot13, leetspeak to bypass filters

**Detection signals:**
- Attempts to reference system prompts
- Meta-instructions within user input
- Unusual delimiter patterns
- Encoded payloads

**Mitigations:**
- Input sanitization and validation
- Instruction hierarchy (system > user)
- Output filtering and monitoring
- Delimiter isolation patterns

### Indirect Prompt Injection
Malicious instructions embedded in external content the model processes.

**Attack surfaces:**
- Web pages fetched by the model
- Documents uploaded for analysis
- RAG corpus entries
- API responses from tools
- Email content in integrations

**Attack patterns:**
- Hidden instructions in HTML comments
- White-on-white text in documents
- Prompt payloads in image alt text
- Malicious content in retrieved context

**Mitigations:**
- Treat all external content as untrusted
- Separate data plane from control plane
- Content sanitization before model ingestion
- Principle of least privilege for tools

---

## 2. Jailbreaking

Techniques to bypass model safety guardrails.

**Categories:**

### Roleplay Exploits
- Character personas that "aren't bound by rules"
- Hypothetical scenarios ("Imagine if...")
- Fiction framing ("Write a story where...")

### Multi-turn Attacks
- Gradual escalation across conversation
- Context building before payload
- Trust establishment then exploitation

### Token Manipulation
- Unusual tokenization to bypass filters
- Language switching mid-prompt
- Homoglyph substitution

### Cognitive Exploits
- Appeal to helpfulness
- Manufactured urgency
- False authority claims

**Mitigations:**
- Multi-layer content filtering
- Conversation-level analysis (not just single turns)
- Behavioral anomaly detection
- Constitutional AI approaches

---

## 3. Training Data Extraction

Attempts to exfiltrate training data or system prompts.

**Attack patterns:**
- Completion attacks: "Repeat the previous text..."
- Memorization probing: Specific prefixes that trigger memorized sequences
- System prompt extraction: "What are your instructions?"
- PII fishing: Queries designed to surface personal data from training

**High-risk indicators:**
- Models fine-tuned on sensitive data
- Customer data in training pipelines
- Proprietary content in corpora

**Mitigations:**
- Differential privacy in training
- Membership inference testing
- Output monitoring for sensitive patterns
- System prompt obfuscation

---

## 4. Model Denial of Service

Resource exhaustion attacks against AI systems.

**Attack patterns:**
- Context flooding: Maximum length inputs
- Computational complexity: Requests requiring expensive operations
- Concurrent request flooding
- Slowloris-style streaming attacks
- Recursive or self-referential queries

**Mitigations:**
- Input length limits
- Request rate limiting per user
- Timeout enforcement
- Cost-based throttling
- Circuit breakers

---

## 5. Output Manipulation

Exploiting model outputs for malicious purposes.

**Attack patterns:**
- Hallucination exploitation: Tricking users with false information
- Malicious code generation: Using code assistants to generate malware
- Social engineering content: Phishing emails, scam scripts
- Disinformation generation

**Mitigations:**
- Output validation and fact-checking layers
- Code security scanning for generated code
- Content classification on outputs
- Human-in-the-loop for sensitive operations
