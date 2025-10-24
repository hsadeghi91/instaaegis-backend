# Aegis Index API

A Next.js API backend with TypeScript, Prisma, and PostgreSQL for site management and monitoring.

## Features

- Site management (create, read, update, delete)
- Site verification system
- Agent-based site analysis
- Stripe webhook integration
- Weekly cron jobs for automated processing

## Setup

1. Install dependencies:
```bash
npm install
```

2. Set up environment variables:
```bash
cp env.example .env
# Edit .env with your actual values
```

3. Set up the database:
```bash
# Generate Prisma client
npm run db:generate

# Run migrations
npm run db:migrate
```

4. Start the development server:
```bash
npm run dev
```

## API Endpoints

### Sites
- `POST /api/sites` - Create a new site
- `GET /api/sites` - Get all sites
- `GET /api/sites/[id]` - Get a specific site
- `PUT /api/sites/[id]` - Update a site
- `DELETE /api/sites/[id]` - Delete a site

### Site Verification
- `POST /api/sites/[id]/verify` - Verify a site

### Agent Runs
- `POST /api/sites/[id]/agent/run` - Run agent analysis on a site

### Webhooks
- `POST /api/stripe/webhook` - Stripe webhook handler

### Cron Jobs
- `POST /api/cron/weekly` - Weekly automated processing

## Testing with cURL

See the `test-examples.md` file for detailed cURL examples.

## Database Schema

The application uses PostgreSQL with the following main entities:
- Sites
- Verifications
- Agent Runs
- Stripe Events

## Environment Variables

- `DATABASE_URL` - PostgreSQL connection string
- `STRIPE_SECRET_KEY` - Stripe secret key
- `STRIPE_WEBHOOK_SECRET` - Stripe webhook secret
- `CRON_SECRET_TOKEN` - Secret token for cron job authentication
- `AGENT_API_KEY` - API key for agent service
- `AGENT_BASE_URL` - Base URL for agent service
