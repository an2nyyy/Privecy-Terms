**Last updated:** December 2026

## 1. Purpose
This application is a **strictly private, personal-use integration** connecting my own bank account(s) via the Enable Banking PSD2 API to my self-hosted AI assistant. It is not offered to the public and does not serve third-party users.

## 2. Data Collected & Scope
- Access is strictly **read-only** (account balances and transaction history).
- No payment initiation or account modifications are performed.
- Credentials and banking passwords are never stored; authentication is handled exclusively via Enable Banking and the bank's official authorization flow.

## 3. Storage & Third Parties
- Retrieved data is processed and stored solely on my private, self-hosted infrastructure.
- No data is sold, shared, or transferred to external third parties for marketing or analytics.

## 4. Data Retention & Deletion
Access tokens/sessions expire automatically per PSD2 regulations (after a maximum of 90 days) and can be revoked at any time directly through the bank or by deleting the local session data.
