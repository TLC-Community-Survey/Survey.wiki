# Architecture Overview

This document provides a high-level overview of the TLC Survey platform architecture.

## System Architecture

```
┌─────────────┐
│   Browser   │
│  (React)    │
└──────┬──────┘
       │
       │ HTTPS
       ▼
┌─────────────────────────┐
│  Cloudflare Pages       │
│  ┌───────────────────┐  │
│  │  Static Assets    │  │
│  │  (React App)      │  │
│  └───────────────────┘  │
│  ┌───────────────────┐  │
│  │  Pages Functions  │  │
│  │  (API Endpoints)  │  │
│  └─────────┬─────────┘  │
└────────────┼────────────┘
             │
    ┌────────┴────────┐
    │                 │
    ▼                 ▼
┌──────────┐    ┌──────────┐
│   D1     │    │    KV    │
│ Staging  │    │  Rate    │
│          │    │  Limit   │
└────┬─────┘    └──────────┘
     │
     │ Sanitization
     ▼
┌──────────┐
│   D1     │
│  Prod    │
│          │
└──────────┘
```

## Dual Database Architecture

The platform uses a **dual-database architecture** for security and data integrity:

### Staging Database (`DB_STAGING`)
- **Purpose**: Receives all raw form submissions
- **Protection**: Rate limiting via KV store
- **Content**: Unvalidated, potentially unsafe data
- **Access**: Only by sanitization process

### Production Database (`DB_PROD`)
- **Purpose**: Stores sanitized, validated data
- **Protection**: Only contains approved data
- **Content**: Clean, validated survey responses
- **Access**: Dashboard, reports, analytics

### Sanitization Process

1. **Immediate Sanitization**: Runs automatically on each submission
2. **Content Filtering**: Removes malicious content (XSS, SQL injection, profanity)
3. **Data Validation**: Ensures data integrity and format correctness
4. **Approval Workflow**: Records are marked as approved/rejected
5. **Backup Sanitization**: Hourly cron job catches any failed immediate sanitizations

## Data Flow

```
1. User submits survey form
   ↓
2. Frontend validates client-side
   ↓
3. POST to /api/submit
   ↓
4. Rate limiting check (KV store)
   ↓
5. Store in D1 Staging Database
   ↓
6. Immediate sanitization process
   ├─ Content filtering
   ├─ Data validation
   └─ Approval check
   ↓
7. Store in D1 Production Database (if approved)
   ↓
8. Dashboard reads from Production Database
```

## Key Components

### Frontend (React + Vite)
- **Framework**: React with React Router
- **Styling**: Tailwind CSS (Notion-inspired design)
- **Build Tool**: Vite
- **Deployment**: Cloudflare Pages (static hosting)

### Backend (Cloudflare Pages Functions)
- **Runtime**: Cloudflare Workers (V8 isolates)
- **Language**: JavaScript (ES modules)
- **Endpoints**: RESTful API in `/functions/api/`
- **Authentication**: Bearer token (admin endpoints)

### Data Storage
- **Primary**: Cloudflare D1 (SQLite)
- **Rate Limiting**: Cloudflare KV (key-value store)
- **Sessions**: Cloudflare KV (optional, for admin auth)

## Security Features

1. **Rate Limiting**: Prevents spam and abuse
2. **Content Sanitization**: Filters malicious content
3. **Dual Database**: Isolates raw and sanitized data
4. **Authentication**: Protected admin endpoints
5. **HTTPS Only**: All traffic encrypted
6. **Input Validation**: Client and server-side validation

## Environment Detection

The system automatically detects the environment:

1. **Production**: Main domain (e.g., `gamesurvey.cocstlc.org`)
2. **Sandbox**: Dev subdomain (e.g., `dev.gamesurvey.cocstlc.org`)
3. **Preview**: Cloudflare Pages preview deployments
4. **Local**: Development server

Each environment uses separate databases and configurations.

## Scalability

- **Cloudflare Pages**: Global CDN, automatic scaling
- **D1 Database**: Serverless SQLite, scales automatically
- **KV Store**: Distributed key-value store, low latency
- **Workers**: Edge computing, runs close to users

## Cost Efficiency

- **Cloudflare Pages**: Free tier (unlimited requests)
- **D1 Database**: Free tier (5GB storage, 5M reads/day)
- **KV Store**: Free tier (100K reads/day)
- **Workers**: Free tier (100K requests/day)

This architecture is cost-effective for most survey use cases!

## Next Steps

- Read the [Database Schema](./Database-Schema.md) for detailed data structure
- Check out [Local Development Setup](./Local-Development-Setup.md) to get started
- Review the [Testing Guide](./Testing-Guide.md) to understand testing

