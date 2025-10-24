# API Testing Examples with cURL

## Prerequisites

Make sure your Next.js server is running on `http://localhost:3000` and you have a valid database connection.

## 1. Create a Site

```bash
curl -X POST http://localhost:3000/api/sites \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com",
    "name": "Example Site",
    "description": "A sample website for testing"
  }'
```

## 2. Get All Sites

```bash
curl -X GET http://localhost:3000/api/sites
```

## 3. Get a Specific Site

```bash
# Replace SITE_ID with the actual ID from the create response
curl -X GET http://localhost:3000/api/sites/SITE_ID
```

## 4. Update a Site

```bash
curl -X PUT http://localhost:3000/api/sites/SITE_ID \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Updated Site Name",
    "description": "Updated description",
    "status": "VERIFIED"
  }'
```

## 5. Verify a Site

```bash
curl -X POST http://localhost:3000/api/sites/SITE_ID/verify \
  -H "Content-Type: application/json" \
  -d '{
    "verificationData": {
      "ssl": true,
      "accessibility": true,
      "performance": "good"
    }
  }'
```

## 6. Run Agent Analysis

```bash
curl -X POST http://localhost:3000/api/sites/SITE_ID/agent/run \
  -H "Content-Type: application/json" \
  -d '{
    "agentConfig": {
      "analysisType": "full",
      "includeSecurity": true,
      "includePerformance": true
    },
    "parameters": {
      "depth": 5,
      "timeout": 30000
    }
  }'
```

## 7. Test Stripe Webhook

```bash
# Note: This requires a valid Stripe webhook signature
curl -X POST http://localhost:3000/api/stripe/webhook \
  -H "Content-Type: application/json" \
  -H "stripe-signature: t=1234567890,v1=signature_here" \
  -d '{
    "id": "evt_test_webhook",
    "object": "event",
    "type": "payment_intent.succeeded",
    "data": {
      "object": {
        "id": "pi_test_payment_intent",
        "amount": 2000,
        "currency": "usd"
      }
    }
  }'
```

## 8. Test Weekly Cron Job

```bash
# Note: This requires the CRON_SECRET_TOKEN environment variable
curl -X POST http://localhost:3000/api/cron/weekly \
  -H "Authorization: Bearer YOUR_CRON_SECRET_TOKEN"
```

## 9. Delete a Site

```bash
curl -X DELETE http://localhost:3000/api/sites/SITE_ID
```

## Expected Responses

### Successful Site Creation
```json
{
  "id": "clx1234567890",
  "url": "https://example.com",
  "name": "Example Site",
  "description": "A sample website for testing",
  "status": "PENDING",
  "verifiedAt": null,
  "createdAt": "2024-01-01T00:00:00.000Z",
  "updatedAt": "2024-01-01T00:00:00.000Z"
}
```

### Successful Verification
```json
{
  "id": "clx1234567891",
  "siteId": "clx1234567890",
  "status": "SUCCESS",
  "result": {
    "verified": true,
    "timestamp": "2024-01-01T00:00:00.000Z",
    "details": {
      "ssl": true,
      "accessibility": true,
      "performance": "good"
    }
  },
  "error": null,
  "createdAt": "2024-01-01T00:00:00.000Z"
}
```

### Successful Agent Run
```json
{
  "id": "clx1234567892",
  "siteId": "clx1234567890",
  "status": "SUCCESS",
  "result": {
    "runId": "clx1234567892",
    "timestamp": "2024-01-01T00:00:00.000Z",
    "siteUrl": "https://example.com",
    "analysis": {
      "contentAnalysis": {
        "pagesAnalyzed": 5,
        "issuesFound": 2,
        "recommendations": ["Improve meta descriptions", "Add alt text to images"]
      },
      "technicalAnalysis": {
        "loadTime": "2.3s",
        "mobileFriendly": true,
        "seoScore": 85
      },
      "securityAnalysis": {
        "vulnerabilities": 0,
        "sslGrade": "A",
        "recommendations": ["Update dependencies"]
      }
    }
  },
  "error": null,
  "createdAt": "2024-01-01T00:00:00.000Z"
}
```

## Error Responses

### Validation Error
```json
{
  "error": "Invalid input data",
  "details": "Invalid URL format"
}
```

### Not Found Error
```json
{
  "error": "Site not found"
}
```

### Internal Server Error
```json
{
  "error": "Internal server error"
}
```

## Testing Tips

1. **Start with creating a site** - Most other endpoints require an existing site ID
2. **Verify the site first** - Agent runs require the site to be in VERIFIED status
3. **Check the database** - Use `npm run db:studio` to inspect the database directly
4. **Monitor logs** - Check the console output for detailed error messages
5. **Use valid URLs** - Make sure to use properly formatted URLs in your requests
