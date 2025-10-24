# Database Setup Instructions

## 1. Set up PostgreSQL Database

First, make sure you have PostgreSQL installed and running. Then create a database:

```sql
CREATE DATABASE aegis_index;
```

## 2. Configure Environment Variables

Create a `.env` file in the root directory with the following content:

```env
# Database
DATABASE_URL="postgresql://username:password@localhost:5432/aegis_index"

# Stripe
STRIPE_SECRET_KEY="sk_test_..."
STRIPE_WEBHOOK_SECRET="whsec_..."

# App
NEXTAUTH_SECRET="your-secret-here"
NEXTAUTH_URL="http://localhost:3000"

# Agent Configuration
AGENT_API_KEY="your-agent-api-key"
AGENT_BASE_URL="https://api.agent-service.com"

# Cron
CRON_SECRET_TOKEN="your-cron-secret-token"
```

**Important:** Replace the placeholder values with your actual credentials:
- `username:password` - Your PostgreSQL credentials
- `sk_test_...` - Your Stripe test secret key
- `whsec_...` - Your Stripe webhook secret
- `your-secret-here` - A random secret string for NextAuth
- `your-agent-api-key` - API key for your agent service
- `your-cron-secret-token` - A secret token for cron job authentication

## 3. Run Database Migration

Once your `.env` file is configured, run the migration:

```bash
npx prisma migrate dev --name init
```

This will:
- Create the initial migration
- Apply it to your database
- Generate the Prisma client

## 4. Verify Setup

You can verify the setup by:

1. Starting the development server:
```bash
npm run dev
```

2. Opening Prisma Studio to view your database:
```bash
npm run db:studio
```

3. Testing the API endpoints with the examples in `test-examples.md`

## 5. Database Schema

The migration will create the following tables:
- `sites` - Stores website information
- `verifications` - Stores site verification results
- `agent_runs` - Stores agent analysis results
- `stripe_events` - Stores Stripe webhook events

## Troubleshooting

### Common Issues:

1. **Database connection error**: Check your `DATABASE_URL` in `.env`
2. **Migration fails**: Ensure PostgreSQL is running and the database exists
3. **Permission denied**: Make sure your PostgreSQL user has the necessary permissions

### Useful Commands:

```bash
# Reset the database (WARNING: This will delete all data)
npx prisma migrate reset

# View current migration status
npx prisma migrate status

# Generate Prisma client only
npx prisma generate

# Push schema changes without migration
npx prisma db push
```
