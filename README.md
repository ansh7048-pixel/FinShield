# FinShield

## FinShield Smart Transaction & Fraud Anomaly Engine

FinShield is a smart transaction monitoring and fraud anomaly detection engine that scores transactions in real time and routes each one to an **Approve**, **Challenge OTP**, or **Block** decision.

## How it works

- **XGBoost + Isolation Forest** ensemble for supervised fraud classification and unsupervised anomaly detection.
- **SHAP** explainability so every risk score can be explained feature by feature.
- **FastAPI** backend serving real-time transaction scoring.
- **PostgreSQL** for transaction, alert, and audit data.
- **Android** client for customer-facing transaction verification.
- **React SOC dashboard** for security operations monitoring, alerts, and case review.

## Decision flow

1. **Approve** — low-risk transactions pass through.
2. **Challenge OTP** — medium-risk transactions require one-time-password verification.
3. **Block** — high-risk transactions are blocked and flagged for review.

## Results

- **14ms** scoring latency.
- **0.96 PR-AUC**.
- **62% false-positive reduction**.

## Author

Ansh Jainath Sharma — B.Tech CSE Final Year, Chhatrapati Shivaji Maharaj University, Mumbai.
