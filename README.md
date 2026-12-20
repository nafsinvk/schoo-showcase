# Schoo

**School management for schools, tuition centres and tutors in the Gulf, in English and Arabic.**

[Website](https://schoo.ae) · [Live demo](https://app.schoo.ae/try) · [Documentation](https://schoo.ae/docs/) · [التوثيق بالعربية](https://schoo.ae/docs/ar/)

> This repository is a public overview of the product and its architecture. The source code is private. A separate, earlier school system is public as [schoo-demo](https://github.com/nafsinvk/schoo-demo).

## What it does

- **Registers and the school day.** A register for every lesson, a Today page showing every class, and families told about an absence by app, email, WhatsApp or SMS.
- **Fees and online payments.** Bill whole classes in one run or on a monthly schedule, with sibling and scholarship discounts, reminders and online payment. Amounts are tracked to the fils.
- **Timetables, marks and report cards.** British, CBSE and Ministry programmes side by side, a timetable that refuses to double-book a teacher, grading scales per programme, and PDF report cards.
- **Multi-tenant.** Each school or tutor organisation lives at its own subdomain, such as `alwaha.schoo.ae`, with six roles that each see only their own part.
- **Bilingual.** English and Arabic throughout, with right-to-left layout and documentation in both languages.

## Architecture

```mermaid
flowchart LR
    U["Browser / PWA<br/>(Nuxt 4, EN + AR)"] --> CF["Cloudflare DNS<br/>*.schoo.ae"]
    CF --> WEB["CloudFront + S3<br/>static PWA"]
    CF --> API["AWS Lambda<br/>Hono API (TypeScript)"]
    API --> PG[("Serverless PostgreSQL<br/>row-level security per tenant")]
    U -. sign-in .-> COG["Amazon Cognito<br/>behind Schoo's own screens"]
    DOCS["Public docs<br/>static HTML"] --> CF
```

Key design decisions:

- **Tenant isolation in the database.** Every query runs inside a tenant context, and PostgreSQL row-level security enforces the boundary. An automated test suite checks that isolation.
- **One codebase, many subdomains.** Each organisation gets its own subdomain, and sign-in is shared across `*.schoo.ae`.
- **Shared types end to end.** Zod schemas in a shared package validate data in both the API and the web app.
- **Static front end, serverless API.** The PWA is prerendered to S3 behind CloudFront, and the API runs on Lambda, so idle cost stays close to zero.
- **Infrastructure as code.** Separate CloudFormation stacks cover email, auth, budget alarms, the app and the docs.

## Stack

TypeScript · Nuxt 4 · Vue · Hono · AWS Lambda · PostgreSQL (serverless, row-level security) · Amazon Cognito · CloudFront · S3 · CloudFormation · Cloudflare · pnpm workspaces

## Author

Built and run by [Nafsin Vattakandy](https://www.linkedin.com/in/nafsin).
