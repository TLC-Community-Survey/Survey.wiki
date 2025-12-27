# Testing Guide

This guide explains how to run and write tests for the TLC Survey platform.

## Running Tests

### All Tests
```bash
npm test
```

### Tests with UI
```bash
npm run test:ui
```

### Function Tests Only
```bash
npm run test:functions
```

### With Coverage
```bash
npm run test:coverage
```

## Test Structure

### Unit Tests
- **`functions/utils/__tests__/sanitization.test.js`** - Sanitization utilities
  - Rate limiting
  - Content filtering
  - Data validation
  - Text sanitization

### Integration Tests
- **`functions/api/__tests__/submit.test.js`** - Submission endpoint
  - All survey types (hardware, personal, performance, bug, quest, story, full)
  - Rate limiting
  - Error handling
  - Sanitization triggers

- **`functions/api/__tests__/sanitize.test.js`** - Sanitization endpoint
  - Manual triggers
  - Cron triggers
  - Approval/rejection logic
  - Retry logic

- **`functions/api/__tests__/dashboard.test.js`** - Dashboard endpoint
  - Overall statistics
  - User data
  - Report generation
  - Error handling

## Test Utilities

The `functions/__tests__/test-utils.js` file provides:

- **`createMockEnv()`** - Creates mock Cloudflare environment
- **`createMockD1()`** - Creates mock D1 database
- **`createMockKV()`** - Creates mock KV namespace
- **`createMockRequest()`** - Creates mock HTTP request
- **`createMockContext()`** - Creates mock Pages Function context

## Writing New Tests

### Example: Testing a New Survey Type

```javascript
import { describe, it, expect, beforeEach } from 'vitest'
import { onRequestPost } from '../submit.js'
import { createMockEnv, createMockRequest, createMockContext } from '../../__tests__/test-utils.js'

describe('New Survey Type', () => {
  let env, context

  beforeEach(() => {
    env = createMockEnv()
  })

  it('submits successfully', async () => {
    const request = createMockRequest({
      surveyType: 'new-type',
      field1: 'value1'
    })
    context = createMockContext(env, request)

    const response = await onRequestPost(context)
    const data = await response.json()

    expect(response.status).toBe(200)
    expect(data.success).toBe(true)
  })
})
```

## Test Coverage

Current test coverage includes:

- ✅ All survey types
- ✅ Rate limiting
- ✅ Content filtering (XSS, SQL injection, profanity)
- ✅ Data validation
- ✅ Error handling
- ✅ Sanitization flow
- ✅ Dashboard queries

## Edge Cases Tested

- Invalid age values
- Missing required fields
- Malicious content (XSS, SQL injection)
- Rate limit exceeded
- Database errors
- Invalid JSON
- Missing authentication
- Invalid field combinations

## Mock Data

Tests use mock implementations of:
- D1 databases (in-memory storage)
- KV namespaces (Map-based storage)
- HTTP requests
- Cloudflare environment

This allows tests to run without requiring:
- Cloudflare account
- Actual databases
- Network access

## Continuous Integration

Tests should be run:
- Before committing code
- In CI/CD pipeline
- Before deploying to production

## Debugging Tests

### Run Single Test File
```bash
npm test functions/api/__tests__/submit.test.js
```

### Run Single Test
```bash
npm test -t "submits hardware survey successfully"
```

### Watch Mode
```bash
npm test -- --watch
```

## Best Practices

1. **Isolate Tests**: Each test should be independent
2. **Clean State**: Use `beforeEach` to reset mocks
3. **Test Edge Cases**: Include boundary conditions
4. **Test Errors**: Verify error handling works
5. **Descriptive Names**: Test names should describe what they test
6. **Arrange-Act-Assert**: Structure tests clearly

## Common Issues

### Tests Timing Out
- Increase `testTimeout` in `vitest.config.js`
- Check for async operations not being awaited

### Mock Not Working
- Ensure mocks are cleared in `beforeEach`
- Check mock implementation matches actual API

### Environment Variables
- Use `createMockEnv()` to set up test environment
- Override specific values as needed

