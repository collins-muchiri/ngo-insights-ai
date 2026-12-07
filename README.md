# NGO Insights AI

**What:** A TypeScript NGO research web application with Python source-governance and outreach-approval components. **Why:** Help teams prepare reviewable organisation research and draft outreach without allowing unattended messages.

Independent portfolio project. It does not represent an NGO commission or an operational beneficiary register.

## Screenshot

> **Screenshot pending:** Add a screenshot of the current local web application after checking that it contains no private records or credentials.

## Problem and intended users

NGO partnership and programme teams need to organise public organisation information, capture enquiries and prepare research or outreach material for human review. The repository combines a web-app foundation with controls for source selection and outreach approval.

## Current scope

**Implemented code and application foundation**

- Next.js and TypeScript application with pages and API routes.
- Lead-capture and pricing data structures using Prisma and PostgreSQL.
- A Python source allowlist for governed organisation research.
- A Python outreach gate that refuses to create an outbound message unless a named human approval matches the draft.
- Tests and governance documents for source use and privacy.

**Planned phases, not claimed as complete**

- Automated research brief generation from uploaded reports and surveys.
- Compliant lead discovery and shortlist dashboards.
- CRM integrations and analytics integrations.
- Full outreach-draft review interface and reporting workflow.

Check the phase and status notes in the repository before treating any planned item as a shipped feature.

## Stack

- Next.js, React and TypeScript
- Node.js API routes
- Prisma and PostgreSQL
- Python for source allowlist and outreach approval logic
- Docker Compose for local PostgreSQL
- pytest for the Python control layer

## 60-second quickstart

Start in the web application directory:

```bash
git clone https://github.com/collins-muchiri/ngo-insights-ai.git
cd ngo-insights-ai/apps/web
docker-compose up -d
cp env.example .env
```

Edit `.env` so `DATABASE_URL` points to the local database:

```dotenv
DATABASE_URL=postgresql://postgres:pass@localhost:5432/ngo_ai
```

Install, prepare the database and start the web app:

```bash
npm install --legacy-peer-deps
npx prisma generate
npx prisma migrate dev --name init
npm run dev
```

Open `http://localhost:3000`. The Prisma seed script is optional:

```bash
node prisma/seed.js
```

The commands above start the web application and local database. They do not mean that all planned research, discovery or outreach phases are complete.

## Architecture

```text
Public organisation sources / user-submitted enquiries
                    |
                    v
       Next.js web application and API
                    |
                    v
            Prisma + PostgreSQL

Python governance components:
  source_allowlist.py -> permitted-source check
  outreach_gate.py    -> named human approval check
                    |
                    v
        Reviewable data and message draft
                    |
                    v
          Human decides and sends
```

## Results

**Implemented and checkable:** the web-app foundation, Prisma data model, Python source allowlist, and approval function are present in the repository. The approval function refuses missing, automated or draft-mismatched approval and writes a JSONL audit record.

**Not claimed:** the repository does not prove a completed end-to-end NGO intelligence service, measured discovery accuracy, verified beneficiary identification, automated message delivery or deployed production use.

## Data sources

- The project documents public NGO registration records, IATI publisher/activity data, ReliefWeb listings and organisation websites as candidate organisation-level sources.
- The source allowlist currently contains a placeholder `example.org` terms URL for the national registration-register entry. Replace and review that URL before using that source.
- LinkedIn harvesting and purchased contact lists are explicitly prohibited by the repository policy.
- Use only sources whose access terms, lawful basis and permitted purpose have been reviewed. A code allowlist is not a legal-compliance certification.

## Limitations

- The roadmap describes multiple features that are not yet verified as implemented.
- The current source allowlist includes a placeholder terms URL that needs correction.
- The web project requires local PostgreSQL configuration and environment setup.
- The outreach gate creates an approved message object; it does not itself prove an external WhatsApp, email or LinkedIn delivery.
- Keep personal data to a minimum. Do not add beneficiary-level or special-category data without a documented lawful basis, purpose, controls and review.

## Roadmap

1. Replace placeholder source terms and add source-by-source provenance checks.
2. Add explicit source review dates and automated tests for allowlist enforcement.
3. Complete the research-brief workflow and publish evidence of output quality.
4. Complete lead discovery using only reviewed public organisation sources.
5. Add draft review history and a clear approval UI while retaining the fail-closed Python gate.
6. Add integration tests for database migrations and lead-capture routes.
7. Document retention and deletion behaviour against the implemented code, not policy text alone.

## Licence

MIT. See [LICENSE](LICENSE).
