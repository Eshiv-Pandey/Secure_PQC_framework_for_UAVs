# How to Proceed in This Project (PQC Framework for UAVs)

This section is meant to help anyone visiting this repository understand:
- what concepts are used
- why they are used
- and how to proceed step by step in this project

---

## What are PKE and KEM?

### PKE (Public Key Encryption)

PKE is an older way to encrypt data using public/private key pairs.

- Data is encrypted directly using the receiver’s public key
- Example: RSA encryption

This approach is no longer preferred in modern secure systems.

---

### KEM (Key Encapsulation Mechanism)

KEM is a modern and safer replacement for PKE.

- Preferred by NIST
- Cleaner design
- More secure
- Easy to combine with symmetric encryption (AES)
- Used **only to exchange a secret key**, not to encrypt data directly

Most modern post-quantum systems use **KEM + AES** instead of PKE.

---

## Mandatory Stages to Implement the Framework

To implement this project correctly, the following stages must be followed **in order**:

1. **Understand requirements**
   - Who is communicating? (UAV ↔ UAV, UAV ↔ Ground Station)
   - What are the threats?
   - This defines the **design scope and threat model**

2. **Map security needs to cryptographic stages**
   - Key Exchange
   - Encryption
   - Digital Signatures

3. **Select PQC family and algorithms**
   - NIST-selected algorithms
   - Example:
     - Key Exchange: Kyber
     - Digital Signatures: Dilithium
     - Encryption: AES

4. **Design the UAV communication architecture**
   - Decide where each algorithm is used

5. **Analyze security and practicality**
   - Quantum resistance
   - Power consumption
   - Latency
   - Trade-offs

---

## Example: How to Proceed (Step-by-Step)

### Assumptions / Requirements

- **Scenario:** UAV ↔ Ground Control Station (GCS)
- **UAV constraints:**
  - Low power
  - Limited CPU
  - Limited memory
- **Attacker capabilities:**
  - Eavesdrop wireless traffic
  - Inject fake commands
  - Record traffic for future (quantum) decryption
- **Goal:** Future-proof (post-quantum safe) security
- **Scope:** Design and justification only (no hardware implementation)

---

### Step 1: Translate Requirements → Security Needs

From the assumptions:

- Eavesdropping → **Encryption**
- Fake commands → **Authentication**
- MITM attack → **Secure key exchange**
- Quantum future → **Post-Quantum Cryptography**

So we need exactly **three stages**:
- Key Exchange
- Encryption
- Digital Signatures

---

### Step 2: Decide What Crypto Goes Where

#### Encryption Stage

- Continuous data (telemetry, commands)
- Must be fast and low power

**Decision:**
- Use **AES**
- ❌ No PQC here (too heavy for continuous encryption)

---

#### Key Exchange Stage

- Happens once at session start
- Must be quantum-safe

**Decision process:**
- Requires public-key cryptography
- Must be efficient for UAVs
- Prefer NIST-standard algorithms

**Choice:**
- PQC Family: **Lattice-based**
- Algorithm: **CRYSTALS-Kyber (KEM)**

---

#### Digital Signature Stage

- Required to verify GCS identity
- Prevent fake commands
- Happens occasionally

**Decision process:**
- Must be quantum-safe
- Signature size and speed matter

**Choice:**
- PQC Family: **Lattice-based**
- Algorithm: **CRYSTALS-Dilithium**
- Fallback: **Hash-based SPHINCS+**

---

### Step 3: Put It Together as a Framework

#### Communication Flow

1. **Authentication**
   - GCS signs messages using Dilithium
   - UAV verifies the signature

2. **Key Exchange**
   - UAV and GCS run Kyber KEM
   - Shared secret is established

3. **Session Key Derivation**
   - Shared secret → AES session key

4. **Secure Communication**
   - All data encrypted using AES
   - PQC is not used again until rekeying

---

### Step 4: Justification (Why This Design Works)

- AES is used because it is fast and low power
- PQC is used only where necessary (key exchange and signatures)
- Lattice-based PQC is chosen due to best trade-offs and NIST selection
- The framework is modular, so algorithms can be replaced if broken in the future

---

## Final Note

This project focuses on **designing a secure and future-proof framework**, not inventing new cryptographic algorithms.
