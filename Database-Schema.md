# Database Schema Documentation

## Overview

The survey platform uses a dual-database architecture with Cloudflare D1 (SQLite).
All submissions are stored in a staging database, then sanitized and moved to a production database.

## Database Architecture

- **Staging Database (DB_STAGING):** Receives all raw submissions with rate limiting
- **Production Database (DB_PROD):** Contains sanitized, validated data used by dashboard
- **Sanitization:** Automated process filters malicious content, validates data, and syncs to production

## Schema Files

- [Migration files (migrations/)](https://github.com/TLC-Community-Survey/Survey/tree/main/migrations) - Shows the complete schema evolution
- [Initial schema (0001_init.sql)](https://github.com/TLC-Community-Survey/Survey/blob/main/migrations/0001_init.sql) - Base table structure

## Main Table: survey_responses

The primary table stores all survey responses with the following key fields:

- `response_id` - Unique identifier
- `submitted_at` - Timestamp of submission
- `surveyType` - Type of survey (hardware, performance, bug, quest, story, personal, full)
- `sanitization_status` - Status: pending, approved, rejected
- `sanitized_at` - Timestamp of sanitization
- `rejected_reason` - Reason if rejected
- Various survey-specific fields based on survey type

## Data Flow

```
User submits form
  ↓
Cloudflare Pages Function (/api/submit)
  ↓
Rate limiting check (KV store)
  ↓
Stores in D1 staging database (raw submissions)
  ↓
Immediate sanitization (runs on each submit)
  ↓
Stores in D1 production database (sanitized data)
  ↓
Dashboard reads from production database
```

