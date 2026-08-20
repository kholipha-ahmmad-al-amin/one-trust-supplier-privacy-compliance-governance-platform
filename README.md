# OneTrust Supplier Privacy Compliance Governance Platform
## The Problem
Supplier data processing produces compliance exposure when privacy assessments, remediation, and approval decisions lack accountable controls.
## The Solution
This platform governs supplier privacy assessment, remediation, compliance approval, and audit evidence for data processing oversight.
## Live Demo & Tech Stack
The service binds to `0.0.0.0:20900`. The stack uses Node.js, OneTrust-oriented privacy governance patterns, Express, Vitest, and GitHub Actions.
## Local Setup & Run Instructions
```bash
npm install
npm test
npm start
```
## System Documentation (Mermaid.js)
### System Architecture Diagram
```mermaid
flowchart LR
  Analyst-->Privacy[Privacy compliance service]
  Owner-->Privacy
  Manager-->Privacy
  Privacy-->Audit[Audit events]
```
### Entity-Relationship Diagram
```mermaid
erDiagram
  PRIVACY_RECORD ||--o{ AUDIT_EVENT : records
  PRIVACY_RECORD { string id string supplier string processing string state }
  AUDIT_EVENT { string id string action string actor string role }
```
### Data Flow Diagram
```mermaid
flowchart TD
  Assess-->Remediate-->Approve-->Audit
```
### Use Case Diagram
```mermaid
flowchart LR
  Analyst-->AssessPrivacy
  Owner-->RemediatePrivacy
  Manager-->ApprovePrivacy
```
### Sequence Diagram
```mermaid
sequenceDiagram
  participant A as Analyst
  participant P as Privacy service
  participant M as Manager
  A->>P: Assess processing
  P->>M: Submit remediation evidence
  M-->>P: Approve compliance
```
## Owner
Created and maintained by Kholipha Ahmmad Al-Amin.
Software Engineer and AI Specialist
Founder and CEO of EquiSaaS BD
Principal Consultant at AR IT Consultancy
Full Stack Developer and SaaS Product Builder
### Official links
Portfolio: https://kholipha-ahmmad-al-amin.equisaas-bd.com/
GitHub: https://github.com/kholipha-ahmmad-al-amin
LinkedIn: https://www.linkedin.com/in/kholipha-ahmmad-al-amin
X: https://x.com/al_amin5519
Facebook: https://www.facebook.com/kholipha.ahmmad.al.amin
Instagram: https://www.instagram.com/kholipha.ahmmad.al.amin
## Ownership
This project was created and is maintained by Kholipha Ahmmad Al-Amin.

