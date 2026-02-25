# ML Data Pipeline Threat Patterns

## Table of Contents
1. Training Data Poisoning
2. RAG Corpus Attacks
3. Embedding Vulnerabilities
4. Model Supply Chain
5. Fine-tuning Risks

---

## 1. Training Data Poisoning

Malicious modification of training data to influence model behavior.

**Attack types:**

### Backdoor Insertion
- Trigger-based: Model behaves maliciously only when specific trigger is present
- Clean-label: Poisoned examples have correct labels but wrong associations

### Data Integrity Attacks
- Label flipping: Changing labels on training examples
- Feature manipulation: Subtle changes to input features
- Distribution shift: Biasing training data systematically

**Attack surfaces:**
- Public datasets used in training
- User-contributed data
- Web-scraped content
- Data augmentation pipelines

**Mitigations:**
- Data provenance tracking
- Statistical anomaly detection on training data
- Robust training techniques
- Data validation and cleaning pipelines
- Trusted data source policies

---

## 2. RAG Corpus Attacks

Exploiting retrieval-augmented generation systems.

**Attack patterns:**

### Corpus Poisoning
- Injecting malicious documents into knowledge base
- Manipulating existing documents to include payloads
- Optimizing poisoned content for high retrieval scores

### Retrieval Manipulation
- Query manipulation to retrieve specific documents
- Adversarial queries designed to surface malicious content
- Embedding space attacks to influence retrieval

### Context Window Attacks
- Flooding context with adversarial content
- Displacing legitimate context with poisoned content
- Cross-document prompt injection

**High-risk scenarios:**
- User-editable knowledge bases (wikis, shared docs)
- Web-scraped corpora
- Multi-tenant RAG systems

**Mitigations:**
- Content review before corpus ingestion
- Access control on corpus modifications
- Retrieval result validation
- Source attribution and trust scoring
- Corpus integrity monitoring

---

## 3. Embedding Vulnerabilities

Attacks targeting embedding models and vector stores.

**Attack patterns:**

### Embedding Inversion
- Reconstructing original text from embeddings
- Privacy leakage through embedding similarity

### Adversarial Embeddings
- Crafting inputs with misleading embeddings
- Collision attacks (different texts, similar embeddings)
- Steganographic payloads in embedding space

### Vector Store Attacks
- Index poisoning
- Nearest neighbor manipulation
- Metadata injection

**Mitigations:**
- Embedding model hardening
- Vector store access controls
- Similarity threshold tuning
- Encryption of sensitive embeddings

---

## 4. Model Supply Chain

Risks from third-party models and components.

**Threat vectors:**

### Malicious Models
- Backdoored pre-trained models
- Trojaned weights in model repositories
- Compromised model hosting services

### Dependency Risks
- Vulnerable ML libraries
- Malicious model cards/configs
- Tampered checkpoints

### Update Attacks
- Model update hijacking
- Gradual backdoor insertion across versions

**Mitigations:**
- Model provenance verification
- Cryptographic signing of model artifacts
- Security scanning of ML dependencies
- Trusted model registries
- Version pinning and change detection

---

## 5. Fine-tuning Risks

Security considerations when fine-tuning models.

**Threats:**

### Data Leakage
- Training data extractable from fine-tuned model
- Overfitting to sensitive examples
- Membership inference on fine-tuning data

### Capability Degradation
- Fine-tuning removes safety training
- Guardrail erosion from domain adaptation
- Unintended capability unlocking

### Poisoning via Fine-tuning
- Malicious fine-tuning datasets
- Backdoor insertion during adaptation
- Safety bypass through targeted fine-tuning

**Mitigations:**
- Differential privacy in fine-tuning
- Safety evaluation after fine-tuning
- Fine-tuning data review and sanitization
- Capability testing post-training
- Access control on fine-tuning APIs
