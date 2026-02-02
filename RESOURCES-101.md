# Background & Key References

This project is primarily inspired by and grounded in the following two research papers.
They are useful resources for understanding Post-Quantum Cryptography (PQC) and its application to UAV systems.

> If you do not wish to read the full papers (although you should), you can follow the concise summaries below to get the required conceptual clarity.

---

## Paper 1: A Survey of Post-Quantum Cryptography: Start of a New Race (2023)

**Google Scholar link:**  
https://scholar.google.com/scholar?q=A+Survey+of+Post-Quantum+Cryptography%3A+Start+of+a+New+Race

### Key Points & Outcomes

- Classical cryptography (RSA, ECC) will be broken by quantum computers using Shor’s algorithm.
- Post-Quantum Cryptography (PQC) provides quantum-resistant security using classical hardware.
- NIST initiated a multi-round process to standardize secure and practical PQC algorithms.
- PQC algorithms are categorized into families such as lattice-based, hash-based, and code-based.
- Lattice-based cryptography emerged as the most practical and efficient family.
- CRYSTALS-Kyber was selected by NIST for key exchange (KEM).
- CRYSTALS-Dilithium and Falcon were selected for digital signatures.
- Hash-based SPHINCS+ was selected as a conservative fallback signature scheme.
- Hardware and embedded evaluations show PQC is feasible on constrained systems.
- **Outcome:** PQC is mature enough for real-world deployment and must replace RSA/ECC.

---

## Paper 2: Future-Proofing Security for UAVs With Post-Quantum Cryptography: A Review

**Google Scholar link:**  
https://scholar.google.com/scholar?q=Future-Proofing+Security+for+UAVs+With+Post-Quantum+Cryptography%3A+A+Review

### Key Points & Outcomes

- UAVs rely on wireless communication and are highly vulnerable to cyber and quantum attacks.
- Existing UAV security frameworks are based on RSA/ECC and are not future-proof.
- Quantum adversaries enable “harvest now, decrypt later” attacks on UAV data.
- UAVs face strict constraints in power, computation, latency, and memory.
- Security must be carefully designed rather than maximized blindly.
- PQC should be used only for key exchange and authentication, not continuous encryption.
- Symmetric encryption (AES) remains efficient and suitable for UAV data protection.
- Lattice-based PQC offers the best trade-off for UAV environments.
- Hybrid cryptographic frameworks are recommended during the transition period.
- **Outcome:** A modular PQC-based security framework is essential for future UAV systems.

---

## How These Papers Help This Project

- Paper 1 provides the **cryptographic foundation** and explains why PQC is needed and which algorithms are viable.
- Paper 2 applies PQC concepts specifically to **UAV systems**, highlighting constraints, threats, and design considerations.
- Together, they justify:
  - Using PQC for key exchange and digital signatures
  - Retaining AES for continuous encryption
  - Choosing lattice-based PQC for practical UAV deployment
