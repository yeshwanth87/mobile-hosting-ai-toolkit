# Pre-Launch Mobile Hosting & Client Handoff Checklist

Use this checklist before releasing a mobile app to testers/stores or handing over a finished freelance project.

## 1. Security & Secrets
- [ ] No secret API keys (AI providers, Stripe/payments, admin tokens) are stored inside the mobile app code
- [ ] All backend/API endpoints use **HTTPS**
- [ ] Database and file-storage access rules are tested so users can only read/edit their own data
- [ ] File upload rules restrict allowed file types and maximum file sizes
- [ ] Test accounts and temporary admin passwords created during development are removed

## 2. Environments & Reliability
- [ ] **Development/testing** and **production (live)** environments are separated
- [ ] Automated database backups are turned on (and you know how to restore one)
- [ ] Basic error logging or crash reporting is enabled so failures don't go unnoticed
- [ ] App store builds point to the **production** API URL, not a local or test server

## 3. Cost & Abuse Protection
- [ ] Billing alerts and/or hard spending caps are configured on the hosting account
- [ ] Rate limiting is added to sensitive endpoints (login, OTP/SMS, AI requests, email sending)
- [ ] Free-tier limits (database rows, bandwidth, monthly active users) have been checked against expected launch traffic

## 4. Client Handoff Readiness
- [ ] Hosting, database, and domain accounts are under the **client's** billing/ownership (or transfer steps are scheduled)
- [ ] A plain-English handoff note lists: where each service is hosted, expected monthly cost range, and who to contact for support
- [ ] Credentials and environment variables are shared via a secure password manager—never committed to GitHub or sent in plain email
