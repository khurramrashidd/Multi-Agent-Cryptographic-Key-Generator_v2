# Multi-Agent Cryptographic Key Generator (CryptoKMS)

A web-based key management system that validates every AES, RSA and ECC key before issuing it. A key is returned only if it passes every check; after ten failed attempts the request fails and nothing is issued.

**Live demo:** https://cryptominiproject.web.app/ (sign-in required; the first key can take about a minute because the API runs on a free plan)

## How it works

| Component | Role |
|---|---|
| KeyGeneratorAgent | Generates AES, RSA and ECC (P-256) keys with PyCryptodome |
| MathModelAgent | Shannon entropy (Rule B threshold) and the NIST SP 800-22 Monobit test |
| AIEntropyAgent | Bit-transition ratio, a deterministic check for serial patterns |
| CryptoStrengthAgent | Security strength under NIST SP 800-57 |
| PerformanceAgent | Latency and retry count |
| DuplicateScreen | Refuses any key already issued, using a SHA-256 index held in memory |

All checks run on raw key material (AES bytes, ECC scalar or RSA modulus), not on PEM or DER text. "AI" here refers to the agent-based design; the acceptance rule is deterministic.

## Project structure

```
backend/     FastAPI service and validation agents
frontend/    React + Vite web app (Firebase Auth, Firestore and Hosting)
figures/     Evaluation figures
verify_cryptokms.py    Evaluation script
results_v2.json        Main evaluation results
EVALUATION.md          How to reproduce the results
```

## Run locally

```bash
cd backend
pip install -r requirements.txt
uvicorn app:app --reload
```

```bash
cd frontend
npm install
npm run dev
```

## Limitations

This is an academic project, not a certified key management product. Statistical tests detect faulty generators but cannot prove that a key is unpredictable. The duplicate index is cleared when the server restarts, and stored keys rely on Firestore access rules rather than application-level encryption.

## Team

Khurram Rashid, Kinza Zahra, Prapti Patil and Shreya Deshpande, Department of Computer Science & Engineering, Amity University, Mumbai. Project guide: Dr. Sarang M. Patil.
