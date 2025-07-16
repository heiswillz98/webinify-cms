# Webiny CMS – Serverless Headless CMS on AWS

This is a personal portfolio implementation of [Webiny](https://www.webiny.com/), a serverless headless CMS deployed on AWS using Lambda, DynamoDB, S3, CloudFront, and Pulumi.

> ⚠️ This project is not associated with any company or client. It is intended for learning, experimentation, and DevOps showcasing purposes.

---

## 🚀 Features

- ✅ Fully serverless architecture
- ✅ Deployed on AWS with Pulumi via Webiny CLI
- ✅ Admin App hosted via S3 + CloudFront
- ✅ GraphQL API using AWS Lambda + API Gateway
- ✅ Content stored in DynamoDB
- ✅ Custom domain support (e.g. `cms.example.dev`)
- ✅ Role-based user management
- ✅ Scaffolding for Admin modules, GraphQL APIs, and CI/CD

---

## 📦 Tech Stack

| Layer          | Tools                                           |
| -------------- | ----------------------------------------------- |
| CMS Engine     | [Webiny](https://www.webiny.com/) (v5.43+)      |
| Infrastructure | AWS (Lambda, S3, CloudFront, DynamoDB, Cognito) |
| IaC            | Pulumi via Webiny CLI                           |
| Frontend Admin | React (hosted on S3 + CDN)                      |
| Backend API    | GraphQL + Lambda                                |
| Deployment     | Webiny CLI (`yarn webiny deploy`)               |
| Environment    | `.env`-based config                             |

---

## 🗂 Project Structure

```text

webiny-cms/
├── apps/
│ ├── admin/ # Admin panel (React)
│ ├── api/ # GraphQL API
│ ├── website/ # Public site (optional)
│ └── core/ # Infrastructure layer
├── packages/ # (Optional) custom packages
├── .env.dev # Local dev config
├── webiny.config.ts # CLI + plugins
├── webiny.project.ts # Project metadata

```

---

## 🛠 Getting Started

### 1. Clone the Repo

```bash
git clone https://github.com/heiswillz98/webinify-cms.git
cd webiny-cms
yarn
```

## 2. Set Up AWS Access

Use one of the following:

```
aws configure # for IAM credentials
aws sso login --profile your-profile-name # for SSO
```

Create a .env.dev file:

```
WEBINY_ENVIRONMENT=dev
AWS_PROFILE=your-aws-profile
WEBINY_ADMIN_APP_URL=https://cms.example.dev
WEBINY_WEBSITE_APP_URL=https://www.example.dev
```

## 3. Deploy to AWS

```
yarn webiny deploy --env dev
yarn webiny deploy website --env dev
```

## 🌐 Custom Domain & SSL

This setup supports custom domains and automatic SSL (via AWS ACM + CloudFront).

To configure cms.example.dev:

Set WEBINY_ADMIN_APP_URL in .env.dev

Run:

```bash
yarn webiny deploy apps/admin --env dev
```

Update your DNS (e.g. via GoDaddy, Namecheap, or Route 53)

ACM will issue the SSL certificate once DNS validation completes

## 🧪 Testing the Setup

Once deployed:

Open the Admin App URL from terminal or .env.dev

Register the first user

Create content models (e.g., Blog, Product)

Test CRUD operations via GraphQL and Admin panel

## 📁 Environment Configuration

You can create multiple .env files like:

env

# .env.staging

```
WEBINY_ENVIRONMENT=staging
AWS_PROFILE=your-profile
WEBINY_ADMIN_APP_URL=https://cms.staging.example.dev
WEBINY_WEBSITE_APP_URL=https://staging.example.dev
```

Deploy with:

```bash
yarn webiny deploy --env staging
```

## ⚠️ Security Notes

❌ Do NOT commit .env files or AWS credentials

✅ You may commit a redacted .env.example for reference

✅ Keep .pulumi/ in .gitignore to avoid leaking state
