# TTAviationServices

TT Aviation Services is a passenger services app for Piarco International Airport, Trinidad and Tobago. Passengers book special assistance and fast track; airport staff manage live queues; terminal managers and admins work in a separate admin portal. Two airlines use the platform and their data is kept strictly separate. An AI chatbot (AWS Bedrock with Guardrails) answers questions from airport guides and can book assistance for the signed-in passenger only. Airlines read their assistance lists through a partner API.

The requirements were written security by design and vetted by product owner, security engineer and enterprise architect reviews. All data is simulated. Hosting is AWS US East.

## Contents

- `docs/Aviationtt.png`: the original concept diagram
- `docs/architecture/1-system-context.drawio`: system context (C4 level 1)
- `docs/architecture/2-containers.drawio`: containers (C4 level 2), with security boundaries
- `docs/architecture/3-data-flows.drawio`: data flows and trust boundaries
- `docs/architecture/5-aws-deployment.drawio`: AWS deployment (prod, test and logging accounts)

Open the `.drawio` files at https://app.diagrams.net or in the draw.io desktop app.

## Key design decisions

- Passkeys for passengers; phishing-resistant MFA for staff and admins; no SMS-only MFA
- Admins have no default access to health data (break-glass only)
- Partner API uses OAuth plus mTLS, rate limited to 60 requests a minute
- Pooled tenancy with Postgres row-level security and a KMS key per airline
- Amazon Cognito, Aurora PostgreSQL, ECS Fargate, Bedrock with Guardrails
- Real-time queue feeds (under 2 seconds at p95)
- Pen-test builds use synthetic data and simulated airline and airport systems only
