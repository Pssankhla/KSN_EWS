# Testing Guide

## Test Structure

Tests are organized in the `server/tests/` directory.

## Running Tests

```bash
# Run all tests
cd server
npm test

# Run with coverage
npm test -- --coverage

# Run in watch mode
npm run test:watch
```

## Test Files

### crilcEvaluator.test.js
Tests for CRILC evaluation logic:
- Date normalization
- Days in default calculation
- Alert generation
- Threshold validation

### financialEvaluator.test.js
Tests for financial evaluation:
- Ratio calculations
- Balance sheet reconciliation
- Alert generation for low ratios

## Writing Tests

### Example Test Structure

```javascript
import { describe, it, expect, beforeAll, afterAll } from '@jest/globals';
import { YourService } from '../services/yourService.js';

describe('YourService', () => {
  beforeAll(async () => {
    // Setup test data
  });

  afterAll(async () => {
    // Cleanup
  });

  it('should do something', async () => {
    const result = await YourService.doSomething();
    expect(result).toBeDefined();
  });
});
```

## Test Coverage Goals

- Core services: > 80%
- Routes: > 70%
- Utilities: > 90%
- Overall: > 75%

## Integration Tests

Integration tests verify end-to-end workflows:
1. File upload → parsing → mapping
2. Evaluation → alerts → results
3. Export → file generation

## Mocking

Use Jest mocks for:
- External API calls
- File system operations
- Database operations (optional)

## Continuous Integration

Tests should run automatically on:
- Pull requests
- Commits to main branch
- Before deployment

