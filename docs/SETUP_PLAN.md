# KanavuHelp Complete Setup Plan (Next.js + NestJS + AWS)

This guide provides the end-to-end setup steps to bootstrap the **Next.js (Frontend) + NestJS (Backend API) + Prisma (MySQL 8.0) + AWS** monorepo from scratch, migrate data from the existing XAMPP `kanavu_help` database, and deploy to AWS.

---

## 1. Prerequisites

Install the following tools on your development machine:

| Tool | Recommended Version | Purpose |
| :--- | :--- | :--- |
| **Node.js** | `20.x LTS` or `22.x LTS` | Runtime for Next.js & NestJS |
| **pnpm** | `9.x` (`npm i -g pnpm`) | Fast monorepo package manager |
| **NestJS CLI** | `10.x` (`npm i -g @nestjs/cli`) | Scaffolding NestJS modules |
| **AWS CLI v2** | Latest | Provisioning & testing AWS resources |
| **Docker Desktop** | Latest | Running local MySQL 8.0 / container builds |
| **MySQL Client** | `8.0` (or XAMPP `mysqldump`) | Exporting `kanavu_help` & importing to RDS |

---

## 2. Monorepo Initialization

Create a new directory alongside (or inside a fresh branch/repo for) the new stack:

```powershell
mkdir kanavuhelp-v2
cd kanavuhelp-v2
git init
pnpm init
```

### 2.1 Workspace Configuration
Create `pnpm-workspace.yaml`:
```yaml
packages:
  - "apps/*"
  - "packages/*"
```

Create `turbo.json` (install Turborepo: `pnpm add -D -w turbo typescript`):
```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": [".next/**", "dist/**"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    },
    "lint": {},
    "test": {}
  }
}
```

### 2.2 Scaffold Apps & Shared Package
```powershell
mkdir apps, packages

# 1. Frontend: Next.js 15 (TypeScript + Tailwind + App Router)
cd apps
pnpm create next-app@latest web --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"

# 2. Backend: NestJS
nest new api --package-manager pnpm --strict

# 3. Shared types/validation package
cd ..\packages
mkdir shared
cd shared
pnpm init
```

Install core dependencies:
```powershell
# In apps/api
cd ..\..\apps\api
pnpm add @nestjs/config @nestjs/jwt @nestjs/passport @nestjs/swagger @nestjs/throttler passport passport-jwt argon2 class-validator class-transformer cookie-parser helmet resend @aws-sdk/client-s3 @aws-sdk/s3-request-presigner razorpay pdfkit
pnpm add -D prisma @types/passport-jwt @types/cookie-parser @types/pdfkit
pnpm add @prisma/client

# In apps/web
cd ..\web
pnpm add axios lucide-react recharts react-hook-form zod @hookform/resolvers
pnpm dlx shadcn@latest init
```

---

## 3. Database Setup & Legacy Data Migration

### 3.1 Export Existing XAMPP Database
From your existing XAMPP MySQL (`kanavu_help`), create a clean SQL backup:
```powershell
C:\xampp\mysql\bin\mysqldump.exe -u root kanavu_help > kanavu_help_backup.sql
```

### 3.2 Local Development Database
Run a local MySQL 8.0 container (or use XAMPP MySQL on port `3306`):
```powershell
docker run --name kanavu-mysql -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=kanavu_help -p 3306:3306 -d mysql:8.0
```
Import the backup into the local MySQL instance:
```powershell
Get-Content kanavu_help_backup.sql | docker exec -i kanavu-mysql mysql -u root -proot kanavu_help
```

### 3.3 Initialize Prisma in `apps/api`
```powershell
cd apps\api
npx prisma init --datasource-provider mysql
```
Set `DATABASE_URL` in `apps/api/.env` and introspect the existing tables:
```powershell
npx prisma db pull
npx prisma generate
```
> [!TIP]
> After `prisma db pull`, map legacy table names (`user`, `individualform`, `donation_for_cause`, `fundraiser_enquiry`, `donor_profiles`, `contact_us`, `emailstatus`, `transactionemailstatus`) to clean camelCase model names using `@@map("...")` and `@map("...")` in `prisma/schema.prisma`, then run `npx prisma migrate dev --name baseline` to start versioned migrations.

---

## 4. Environment Configuration

### 4.1 Backend (`apps/api/.env`)
```env
NODE_ENV=development
PORT=4000
CORS_ORIGIN=http://localhost:3000

# Database (Local or Amazon RDS)
DATABASE_URL="mysql://root:root@localhost:3306/kanavu_help"

# Auth & Security
JWT_ACCESS_SECRET="replace-with-64-char-random-string"
JWT_REFRESH_SECRET="replace-with-64-char-random-string"
JWT_ACCESS_EXPIRES_IN="15m"
JWT_REFRESH_EXPIRES_IN="7d"

# Resend Email
RESEND_API_KEY="re_xxxxxxxxxxxxx"
EMAIL_FROM="The Kanavu Trust <support@help.kanavu.org>"

# AWS S3
AWS_REGION="ap-south-1"
AWS_S3_BUCKET="kanavuhelp-assets-prod"
AWS_ACCESS_KEY_ID="AKIA..."
AWS_SECRET_ACCESS_KEY="..."
CLOUDFRONT_ASSETS_URL="https://dxxxxxxxx.cloudfront.net"

# Razorpay
RAZORPAY_KEY_ID="rzp_test_xxxxxxxx"
RAZORPAY_KEY_SECRET="xxxxxxxx"
RAZORPAY_WEBHOOK_SECRET="xxxxxxxx"
```

### 4.2 Frontend (`apps/web/.env.local`)
```env
NEXT_PUBLIC_API_URL=http://localhost:4000/api/v1
NEXT_PUBLIC_SITE_URL=http://localhost:3000
NEXT_PUBLIC_RAZORPAY_KEY_ID=rzp_test_xxxxxxxx
NEXT_PUBLIC_GA_ID=G-JF0Q147F1Y
```

---

## 5. AWS Infrastructure Setup (Production)

Recommended Region: **`ap-south-1` (Mumbai)** for lowest latency to Indian donors and Razorpay.

### 5.1 Amazon RDS (MySQL 8.0)
1. Open **AWS RDS → Create database → MySQL 8.0** (Free Tier / `db.t4g.micro` or `db.t4g.small` for prod).
2. Place in a **private subnet** within your VPC; attach a Security Group allowing inbound TCP `3306` **only** from your ECS/App Runner security group (and temporarily your IP for initial `mysqldump` import).
3. Enable automated backups (7-day retention) and encryption at rest.
4. Import `kanavu_help_backup.sql` into RDS and run `npx prisma migrate deploy`.

### 5.2 Amazon S3 + CloudFront (Media & PDF Receipts)
1. Create S3 bucket `kanavuhelp-assets-prod` in `ap-south-1` with **Block all public access = ON**.
2. Folder structure inside the bucket:
   - `public/causes/` — Cause cover images & progress photos (served publicly via **CloudFront Origin Access Control (OAC)**).
   - `private/receipts/` — Official PDF transaction receipts (accessed only via NestJS-generated **S3 Presigned GET URLs**).
   - `private/documents/` — Supporting cause verification documents (admin-only presigned URLs).
3. Configure S3 **CORS** to allow `PUT` from `https://help.kanavu.org` and `http://localhost:3000` for direct browser presigned uploads.
4. Migrate existing files from `d:\xampp\htdocs\kanavuhelp\assets\individualform_img\` and `uploads\` to S3:
   ```powershell
   aws s3 sync d:\xampp\htdocs\kanavuhelp\assets\individualform_img s3://kanavuhelp-assets-prod/public/causes/
   aws s3 sync d:\xampp\htdocs\kanavuhelp\uploads s3://kanavuhelp-assets-prod/private/receipts/
   ```

### 5.3 Backend Deployment (NestJS on AWS ECS Fargate or App Runner)
1. Create `apps/api/Dockerfile` (multi-stage Node 20 Alpine build running `prisma generate` + `nest build`).
2. Push image to **Amazon ECR** (`kanavuhelp-api`).
3. **Option 1 (Simpler): AWS App Runner** — Connect to ECR image, attach VPC connector to reach RDS, set environment variables from **AWS Secrets Manager**, and map custom domain `api.kanavu.org`.
4. **Option 2 (Full Control): AWS ECS Fargate + ALB** — Create ECS Cluster, Task Definition (with IAM Task Role having S3 permissions), and Application Load Balancer with ACM SSL certificate for `api.kanavu.org`.

### 5.4 Frontend Deployment (Next.js on AWS Amplify Hosting)
1. Push monorepo to GitHub.
2. Open **AWS Amplify Hosting → Host web app → Connect GitHub** (`apps/web` as monorepo app root).
3. Add `apps/web` environment variables in Amplify Console (`NEXT_PUBLIC_API_URL=https://api.kanavu.org/api/v1`, etc.).
4. Attach custom domain `help.kanavu.org` via Route 53 (Amplify provisions ACM SSL automatically).

### 5.5 Email & DNS (Route 53 + Resend)
1. In **Resend Dashboard**, add domain `help.kanavu.org`.
2. Copy the generated **SPF, DKIM, and DMARC** TXT/MX records into **AWS Route 53** for `help.kanavu.org`.
3. Verify domain status in Resend before going live.

---

## 6. Local Development & Verification

### 6.1 Root `package.json` Scripts
Add to root `package.json`:
```json
{
  "scripts": {
    "dev": "turbo run dev",
    "build": "turbo run build",
    "lint": "turbo run lint",
    "test": "turbo run test"
  }
}
```

### 6.2 Run Locally
```powershell
pnpm dev
```
- **Next.js Frontend**: `http://localhost:3000`
- **NestJS Backend API**: `http://localhost:4000/api/v1`
- **Swagger API Docs**: `http://localhost:4000/docs`

### 6.3 Pre-Launch Checklist
- [ ] `npx prisma migrate deploy` succeeds against RDS MySQL 8.0.
- [ ] Legacy `kanavu_help` rows verified (users, causes, donations, enquiries).
- [ ] S3 presigned upload + CloudFront image rendering works.
- [ ] Resend OTP & PDF receipt emails deliver without SSL bypass.
- [ ] Razorpay test webhook (`payment.captured`) verifies donation, updates `raisedAmount`, and saves PDF receipt to S3.
- [ ] Legacy URL 301 redirects configured in `apps/web/next.config.ts` (`/kanavuhome`, `/myFundraisers`, `/myDonations`, `/helpus/:slug`).
