# KanavuHelp Migration Plan: CodeIgniter 3 → Next.js + NestJS on AWS

## Goal Description
Migrate **KanavuHelp** from its current **PHP CodeIgniter 3 + MySQL (XAMPP)** monolith to a decoupled, type-safe **Next.js (Frontend) + NestJS (Backend API)** architecture in TypeScript on **AWS**. This preserves all existing workflows (fundraiser enquiries, token-based cause creation, cause verification, donor portals, transaction verification, PDF receipts, and admin analytics) while preparing the platform for future mobile apps, automated payments, and cloud scalability.

---

## User Review Required

> [!IMPORTANT]
> **Remaining Decisions Before Execution**
> 1. **Amazon RDS Engine**: Keep **MySQL 8.0** (fastest, zero-friction migration of existing `kanavu_help` data via `mysqldump`) or migrate to **PostgreSQL**? *(Recommendation: RDS MySQL 8.0 for Phase 1 parity, or PostgreSQL if starting clean.)*
> 2. **Donation Flow**: Switch fully to **Razorpay** automated checkout + NestJS webhook verification, or keep manual UPI transaction ID submission as a fallback?
> 3. **Repo Structure**: Use a **Turborepo/pnpm monorepo** (`apps/web` + `apps/api` + `packages/shared`) *(Recommended)* or two separate repositories?

---

## Target Architecture (Next.js + NestJS + AWS)

```mermaid
flowchart TB
    User[Public / Donor / Fundraiser / Admin] -->|HTTPS| Web[Next.js App Router - AWS Amplify / CloudFront]
    Web -->|SSR & Client REST/JSON| ALB[AWS Application Load Balancer]
    ALB --> API[NestJS API - AWS ECS Fargate / App Runner]
    API -->|Prisma ORM| RDS[(Amazon RDS - MySQL 8.0 / PostgreSQL)]
    API -->|Presigned URLs & PDFs| S3[(Amazon S3 - Images & Receipts)]
    API -->|Emails & OTP| Resend[Resend API]
    PG[Razorpay / Cashfree] -->|Signed Webhook| ALB
```

### CodeIgniter → NestJS Module Mapping

| Legacy CodeIgniter Controller | New NestJS Module (`apps/api/src/modules/`) |
| :--- | :--- |
| `Kanavuhelp.php` (auth/OTP), `Donors.php` (OTP) | `AuthModule` (JWT + Refresh Tokens + Resend OTP + RBAC Guards) |
| `Kanavuhelp.php` (enquiries & token creation) | `EnquiriesModule` (enquiry submission, approval tokens, hold/reject) |
| `Kanavuhelp.php` (causes/progress), `Donations.php`, `Data.php` | `CausesModule` (CRUD, category filtering, priority, progress updates) |
| `Kanavuhelp.php` (`processDonation`), `Donors.php` (`myhelps`/`mydonations`) | `DonationsModule` (Razorpay orders, webhooks, PDF receipts, donor history) |
| `Admin.php`, `Adminpanel.php` | `AdminModule` (dashboard KPIs, trend analytics, verification, manual entries, cleanup) |
| `Profile.php`, `Admin::users` | `UsersModule` (user/donor profiles, admin user management) |
| `Kanavuhelp.php` (file uploads) | `UploadsModule` (S3 presigned URLs for images, docs, and PDF receipts) |
| `Resend.php`, `Pdf.php` | `NotificationsModule` (Resend SDK + PDF generation) |

---

## Proposed Migration Phases

### Phase 1: Monorepo, AWS Infrastructure & Prisma Schema
Set up the TypeScript workspace, AWS core services, and normalized database schema.

- **[NEW] Monorepo (`kanavuhelp/`)**
  - `apps/web`: Next.js 15 (App Router, TypeScript, Tailwind CSS, `shadcn/ui`).
  - `apps/api`: NestJS (TypeScript, `@nestjs/config`, `@nestjs/swagger`, `class-validator` / Zod).
  - `packages/shared`: Shared TypeScript interfaces, enums, and validation schemas.
- **[NEW] AWS Core Resources**
  - **Amazon RDS**: Provision MySQL 8.0 (or PostgreSQL) inside a private VPC subnet; import existing `kanavu_help` dump.
  - **Amazon S3**: Bucket with `public/causes/` (served via CloudFront) and `private/receipts/` (presigned URL access).
  - **Compute**: **AWS ECS Fargate** (or **AWS App Runner**) for NestJS (`api.kanavu.org`) and **AWS Amplify Hosting** for Next.js (`help.kanavu.org`).
- **[NEW] Prisma Schema (`apps/api/prisma/schema.prisma`)**
  - Normalize existing tables (`user`, `individualform`, `fundraiser_enquiry`, `donation_for_cause`, `donor_profiles`, `contact_us`, `emailstatus`, `transactionemailstatus`) into typed Prisma models (`User`, `Cause`, `FundraiserEnquiry`, `Donation`, `DonorProfile`, `ContactSubmission`, `EmailAuditLog`).
  - Replaces runtime `ALTER TABLE` calls from `UserModel::ensure_fundraiser_enquiry_table()`.

---

### Phase 2: NestJS Auth, Core APIs & Next.js Public SEO Pages
Build authentication and public cause discovery.

- **[NEW] NestJS `AuthModule` & `UsersModule`**
  - JWT access + HTTP-only refresh cookie auth with `@Roles('ADMIN' | 'USER' | 'DONOR')` guards.
  - 4-digit/6-digit Email OTP flow via **Resend** (replacing `Kanavuhelp::send`, `verifyOtp`, `Donors::donorLogin`).
  - Password hashing with `argon2` / `bcrypt`.
- **[NEW] Next.js Public & SEO Pages (`apps/web/src/app/`)**
  - `/` (Home): Priority causes, trust stats, hero carousel (SSR via NestJS public API).
  - `/donate`: Category-filtered causes using URL search params (replacing `Donations::filterCauses` HTML string concatenation).
  - `/helpus/[slug]`: Cause detail page with `generateMetadata()` for dynamic OpenGraph/WhatsApp previews, top donors, and progress updates.
  - `/abouts`, `/blogs`, `/contactus`, `/privacy-policy`, `/terms-of-use`, `/sitemap.xml`.

---

### Phase 3: Fundraiser Enquiry & Tokenized Cause Creation
Migrate the fundraiser onboarding and campaign management flows.

- **[NEW] NestJS `EnquiriesModule`, `CausesModule`, `UploadsModule`**
  - `POST /enquiries`: Validates and stores enquiry, emails admins via Resend.
  - `GET /enquiries/token/:token`: Validates `approvalToken` and returns pre-fill data.
  - `POST /uploads/presign`: Returns S3 presigned `PUT` URLs for cover images and supporting docs.
  - `POST /causes`: Creates cause in `individualform` (`Cause`), marks `tokenUsed = true`, and links `causeId` inside a Prisma `$transaction`.
- **[NEW] Next.js Fundraiser UI**
  - `/fundraiser-enquiry`, `/create-cause/[token]`, `/my-fundraisers` (edit cause, post progress updates, delete unverified causes).

---

### Phase 4: Donations, Payment Gateway & PDF Receipts
Modernize `Kanavuhelp::processDonation`, `Admin::sendtransactionVerficationstatus`, and `Pdf.php`.

- **[NEW] NestJS `DonationsModule` & `NotificationsModule`**
  - `POST /donations/order`: Creates a pending `Donation` and Razorpay Order.
  - `POST /webhooks/razorpay`: Verifies webhook signature; on `payment.captured`:
    - Atomically marks donation `VERIFIED`, increments `Cause.raisedAmount`, and marks cause completed if `raisedAmount >= targetAmount`.
    - Generates PDF receipt (`pdfkit` or `@react-pdf/renderer`), uploads to S3 (`private/receipts/`), and sends receipt email via **Resend**.
  - *(Optional)* Manual UPI reference submission endpoint with `@nestjs/throttler` rate limiting.
- **[NEW] Next.js Donor Portal**
  - `/my-helps`, `/my-donations`, `/profile` (download S3 presigned PDF receipts and manage donor profile).

---

### Phase 5: NestJS Admin APIs, Admin UI & Cutover
Rebuild `Admin.php` and `Adminpanel.php` with strict RBAC.

- **[NEW] NestJS `AdminModule`**
  - `GET /admin/dashboard` & `GET /admin/trends?filter=week|month|year|custom`: KPIs and income analytics.
  - `PATCH /admin/enquiries/:id/approve|reject|hold`: Generates `approvalToken` and dispatches Resend approval email.
  - `PATCH /admin/causes/:id/verify|complete|priority`: Cause verification and priority ordering.
  - `PATCH /admin/transactions/:id/verify`: Manual verification trigger, PDF receipt generation, and `EmailAuditLog` recording.
  - `GET/DELETE /admin/users`, `GET /admin/contacts`: User cleanup and contact submission management.
- **[NEW] Next.js Admin UI (`/admin/**`)**
  - Protected admin layout with Recharts analytics, data tables, and verification modals.
- **Cutover & DNS**
  - Configure 301 redirects in `next.config.ts` for legacy CodeIgniter URLs (`/kanavuhome` → `/`, `/myFundraisers` → `/my-fundraisers`, `/myDonations` → `/my-donations`).
  - Final `mysqldump` → RDS sync and Route 53 DNS switch.

---

## Verification Plan

### Automated Tests
- **NestJS Unit & E2E (`jest` + `supertest`)**: Test `AuthModule` RBAC guards, `EnquiriesModule` single-use token enforcement, `DonationsModule` Prisma transactions, and Razorpay webhook signature verification.
- **Next.js E2E (`playwright`)**: Verify:
  1. Fundraiser enquiry → Admin approval → Tokenized cause creation → Admin verification.
  2. Donor browse `/donate` → Cause `/helpus/[slug]` → Donation checkout → PDF receipt download.
  3. OTP login → `/my-helps` & `/my-donations`.

### Manual Verification
- Verify OpenGraph meta tags on `/helpus/[slug]` for WhatsApp/Meta link previews.
- Confirm Resend SPF/DKIM records in Route 53 and test email + PDF receipt delivery.
- Verify legacy URL 301 redirects.
