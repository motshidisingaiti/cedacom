# Double A.G Innovation Management Platform
Independent from-scratch development baseline for an innovation repository, evaluation and post-award lifecycle.

## Run locally
Requires Node.js 20+.
```bash
cp .env.example .env
npm install
npm start
```
Open http://localhost:3000. SQLite database is created in `data/`.

## Demo accounts (local testing only)
| Role | Email | Password |
|---|---|---|
| Administrator | admin@doubleag.local | AdminDemo!2026 |
| Screening officer | screening@doubleag.local | ScreenDemo!2026 |
| Evaluator | evaluator@doubleag.local | EvaluatorDemo!2026 |
| Panel member | panel@doubleag.local | PanelDemo!2026 |
| Consultant | consultant@doubleag.local | ConsultDemo!2026 |
| Applicant | applicant@doubleag.local | ApplicantDemo!2026 |

Demo accounts seed only when `ALLOW_DEMO_SEED=true` and no users exist. Change/remove them before any shared deployment.

## Included
Applicant registration and idea submission; roles; screening status changes; blind evaluator identity masking; conflict declarations and evaluator recusal; six-dimension independent evaluation; panel creation, comments and decisions; lifecycle phases (screening, evaluation, adjudication, award, incubation, piloting, commercialisation); milestones; notifications; reports; user administration; support messages; hash-linked audit records.

## Important: development baseline, not certified production
This package is a substantial functional foundation for testing and iteration. It is not yet a complete enterprise production release. Before real confidential data or deployment: configure HTTPS and secure cookies, rotate secrets, add MFA/OTP delivery and password recovery, malware-scanned object storage for uploads, PostgreSQL migrations for multi-instance deployment, stronger panel quorum and score reveal rules, full stage transition policies, pagination, data retention, accessible/localised UI, automated end-to-end tests, load tests, threat modelling and independent security review. Hash-linked logs need independent anchoring and protected backups to be tamper-evident against privileged database alteration.

## API overview
`/api/auth/register`, `/api/auth/login`, `/api/me`; `/api/ideas`; `/api/ideas/:id/status`; `/api/ideas/:id/conflicts`; `/api/ideas/:id/reviews`; `/api/panels`; `/api/panels/:id/comments`; `/api/panels/:id/decision`; `/api/phases/:id`; `/api/phases/:id/milestones`; `/api/reports/overview`; `/api/audit`; `/api/notices`; `/api/chat`; `/api/admin/users`.

## Push to GitHub
```bash
git init
git add .
git commit -m "Initial independent innovation platform"
git branch -M main
git remote add origin YOUR_REPOSITORY_URL
git push -u origin main
```
