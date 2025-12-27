# Local Development Setup

This guide will help you set up a local development environment for the TLC Survey platform.

## Prerequisites

- Node.js 18+ and npm
- Cloudflare account (for D1 databases)
- Wrangler CLI: `npm install -g wrangler`
- Git

## Step 1: Clone and Install

```bash
git clone https://github.com/TLC-Community-Survey/Survey.git
cd Survey
npm install
```

## Step 2: Create Local D1 Databases

```bash
# Login to Cloudflare
npx wrangler login

# Create local staging database
npx wrangler d1 create tlc-survey-db-staging-local

# Create local production database
npx wrangler d1 create tlc-survey-db-prod-local

# Create KV namespace for rate limiting
npx wrangler kv namespace create "RATE_LIMIT_KV_LOCAL"
```

**Note:** Copy the database IDs and KV namespace ID from the output - you'll need them for `wrangler.toml`.

## Step 3: Configure Local Environment

Create a `wrangler.toml.local` file (or update your local `wrangler.toml`):

```toml
[[d1_databases]]
binding = "DB_STAGING"
database_name = "tlc-survey-db-staging-local"
database_id = "your-local-staging-database-id"

[[d1_databases]]
binding = "DB_PROD"
database_name = "tlc-survey-db-prod-local"
database_id = "your-local-production-database-id"

[[kv_namespaces]]
binding = "RATE_LIMIT_KV"
id = "your-local-kv-namespace-id"
preview_id = "your-local-kv-preview-id"

[vars]
RATE_LIMIT_PER_HOUR = "100"  # More lenient for local development
```

## Step 4: Run Migrations Locally

```bash
# Apply migrations to local staging database
npx wrangler d1 migrations apply tlc-survey-db-staging-local --local

# Apply migrations to local production database
npx wrangler d1 migrations apply tlc-survey-db-prod-local --local
```

## Step 5: Set Up Environment Variables

Create a `.env.local` file (this file is gitignored):

```env
# Optional: Notion integration (only if you want to test Notion sync)
# VITE_NOTION_API_KEY=your_notion_token_here
# VITE_NOTION_DB_1=your_database_id_here

# Admin password for testing admin endpoints
ADMIN_PASSWORD=dev-password-change-me
```

## Step 6: Start Development Server

### Frontend Only (for UI development)

```bash
npm run dev
```

The app will be available at `http://localhost:5173`

**Note:** API endpoints won't work in this mode.

### Full Development Server (with API endpoints)

```bash
npm run dev:full
```

The app will be available at `http://localhost:8788` with full API functionality.

## Step 7: Run Tests

```bash
# Run all tests
npm test

# Run tests with UI
npm run test:ui

# Run tests with coverage
npm run test:coverage
```

## Troubleshooting

### Database Not Found
- Verify database IDs are correct in `wrangler.toml`
- Ensure you've created the databases with `wrangler d1 create`

### Migrations Fail
- Check that database IDs match what's in `wrangler.toml`
- Try running migrations with `--local` flag for local development

### API Endpoints Not Working
- Use `npm run dev:full` instead of `npm run dev`
- Check that Wrangler is running and databases are linked

### Rate Limiting Too Strict
- Increase `RATE_LIMIT_PER_HOUR` in your local `wrangler.toml` or `.env.local`

## Next Steps

- Read the [Testing Guide](./Testing-Guide.md)
- Review the [Database Schema](./Database-Schema.md)
- Check out [Project Structure](./Project-Structure.md)

