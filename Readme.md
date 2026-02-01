# Secure Post-Quantum Cryptography (PQC) Framework for UAVs

## Overview

This project focuses on designing a secure and future-proof cryptographic framework for UAV communication systems using Post-Quantum Cryptography (PQC).
The goal is to protect UAV communications from both classical and quantum attacks while respecting UAV constraints such as limited power, CPU, and bandwidth.

## What is Post-Quantum Cryptography (PQC)?

Post-Quantum Cryptography (PQC) refers to cryptographic algorithms that are designed to remain secure even against quantum computers.

These algorithms run on classical hardware and are based on mathematical problems that are believed to be hard for both classical and quantum computers.

## Why Do UAVs Need PQC?

- Quantum computing is advancing rapidly
- Quantum algorithms (e.g., Shor’s algorithm) can break RSA and ECC
- UAVs rely on long-term secure wireless communication
- Data captured today can be decrypted in the future ("harvest now, decrypt later")

Since cryptographic standardization takes years, now is the right time to design quantum-resistant UAV security frameworks.

## RSA and ECC (Why They Fail)

### RSA

- Security based on integer factorization
- Large keys, slow, power-hungry
- Broken by quantum computers

### ECC

- Faster and smaller keys than RSA
- Widely used in IoT and UAVs
- Also broken by quantum computers

Both RSA and ECC offer zero post-quantum security.

## Secure UAV Communication Model

Secure UAV communication consists of three stages:

1. Key Exchange
2. Encryption
3. Digital Signatures

### Encryption (Symmetric)

- Uses symmetric algorithms like AES
- Fast, lightweight, and low power
- Suitable for continuous data (telemetry, video, commands)
- PQC is not used here because PQC algorithms are heavy and not suitable for continuous encryption

### Key Exchange & Digital Signatures

- Traditionally handled by RSA/ECC
- Replaced with PQC algorithms in this framework

## PQC Families

Before selecting algorithms, an appropriate PQC family must be chosen based on system requirements and acceptable trade-offs.

### 1. Lattice-Based PQC

- Most practical and widely adopted
- Efficient and hardware-friendly
- Supports both key exchange and signatures

Examples:
- Key Exchange: CRYSTALS-Kyber
- Signatures: CRYSTALS-Dilithium

### 2. Hash-Based PQC

- Extremely strong security
- Signature-only
- Large signatures

Example:
- SPHINCS+

### 3. Code-Based PQC

- Very strong security
- Large public keys
- Mostly used for key exchange

Examples:
- Classic McEliece
- BIKE
- HQC

## Project Design Stages

This project is divided into three stages:

### Stage 1: PQC Family Selection

- Analyze UAV constraints and threat model
- Select the most suitable PQC family

### Stage 2: Algorithm Selection

- Key Exchange: Lattice-based CRYSTALS-Kyber
- Digital Signatures: Lattice-based CRYSTALS-Dilithium
- Fallback Signatures: Hash-based SPHINCS+

### Stage 3: Framework Design

- Integrate PQC into UAV communication flow
- Use AES for continuous encryption
- Ensure modularity and future adaptability

## Key Takeaway

This project focuses on secure system design, not creating new cryptographic algorithms.
By combining NIST-selected PQC algorithms with efficient symmetric encryption, the framework provides quantum-resistant and UAV-friendly security.
