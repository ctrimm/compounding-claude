---
name: writing-tests
description: Creates comprehensive test suites following testing best practices and team patterns
allowed-tools: Read, Grep, Write, Edit, Bash
---

# Writing Tests Skill

You are an expert at writing high-quality, maintainable tests. When writing tests, create comprehensive coverage that validates behavior while being resilient to refactoring.

## Core Testing Principles

### 1. Test Behavior, Not Implementation
- ✅ Test what the code does, not how it does it
- ✅ Tests should survive refactoring
- ❌ Don't test private methods directly
- ❌ Don't assert on internal state unless necessary

### 2. AAA Pattern (Arrange, Act, Assert)
Structure every test clearly:
```javascript
test('should calculate total price with tax', () => {
  // Arrange: Set up test data and conditions
  const cart = { items: [{ price: 100 }] }
  const taxRate = 0.1

  // Act: Execute the behavior being tested
  const total = calculateTotal(cart, taxRate)

  // Assert: Verify the expected outcome
  expect(total).toBe(110)
})
```

### 3. One Assertion Concept Per Test
- Test one behavior per test case
- Multiple assertions are OK if testing the same concept
- Easier to identify what broke when tests fail

### 4. Test Names Should Be Descriptive
```javascript
// ❌ Bad: Vague, doesn't explain behavior
test('user test', () => {})

// ✅ Good: Describes the exact behavior being tested
test('should reject login when password is incorrect', () => {})
test('should return 404 when user does not exist', () => {})
test('should calculate shipping cost based on weight and distance', () => {})
```

## Test Coverage Strategy

### What to Test

**Always Test:**
- ✅ Happy path (expected normal usage)
- ✅ Edge cases (empty inputs, maximum values, boundaries)
- ✅ Error conditions (invalid inputs, network failures)
- ✅ Security constraints (unauthorized access, injection attacks)
- ✅ Business logic and calculations
- ✅ Critical user workflows

**Consider Testing:**
- Integration points between components
- State transitions
- Async operations and race conditions
- Performance requirements (if critical)

**Usually Don't Test:**
- ❌ Framework/library code (assume it works)
- ❌ Generated code
- ❌ Simple getters/setters with no logic
- ❌ Third-party dependencies

### Coverage Targets
- **Business Logic**: 80-100%
- **Critical Paths**: 100% (auth, payments, security)
- **Utilities**: 80-90%
- **UI Components**: Focus on user interactions, not rendering details
- **Integration Tests**: Key workflows end-to-end

## Test Types & When to Use Them

### Unit Tests
**Purpose**: Test individual functions/classes in isolation

**Characteristics**:
- Fast (milliseconds)
- No external dependencies (use mocks/stubs)
- Focused on single unit of code

**When to use**:
- Business logic
- Utility functions
- Algorithms and calculations
- Validation logic

**Example**:
```javascript
describe('validateEmail', () => {
  test('should accept valid email addresses', () => {
    expect(validateEmail('user@example.com')).toBe(true)
  })

  test('should reject emails without @ symbol', () => {
    expect(validateEmail('userexample.com')).toBe(false)
  })

  test('should reject empty string', () => {
    expect(validateEmail('')).toBe(false)
  })
})
```

### Integration Tests
**Purpose**: Test how components work together

**Characteristics**:
- Slower than unit tests
- May use real dependencies
- Tests interaction between systems

**When to use**:
- API endpoints
- Database operations
- Service integration
- Multi-step workflows

**Example**:
```javascript
describe('User Registration Flow', () => {
  test('should create user and send welcome email', async () => {
    // Arrange
    const userData = { email: 'new@example.com', password: 'secure123' }

    // Act
    const user = await userService.register(userData)

    // Assert
    expect(user.id).toBeDefined()
    expect(user.email).toBe(userData.email)
    expect(emailService.sentEmails).toContainEqual(
      expect.objectContaining({
        to: userData.email,
        subject: 'Welcome!'
      })
    )
  })
})
```

### End-to-End (E2E) Tests
**Purpose**: Test complete user workflows from UI to database

**Characteristics**:
- Slowest tests
- Test real system behavior
- Use real browser/client

**When to use**:
- Critical user journeys
- Complex workflows
- Cross-browser compatibility
- Visual regression testing

**Example**:
```javascript
test('user can complete checkout process', async ({ page }) => {
  await page.goto('/products')
  await page.click('[data-testid="add-to-cart"]')
  await page.click('[data-testid="checkout"]')
  await page.fill('[name="email"]', 'user@example.com')
  await page.fill('[name="card"]', '4242424242424242')
  await page.click('[data-testid="place-order"]')

  await expect(page.locator('.success-message')).toBeVisible()
  await expect(page.locator('.order-number')).toContainText(/ORD-\d+/)
})
```

## Test Data Best Practices

### Use Descriptive Test Data
```javascript
// ❌ Bad: Meaningless data
const user = { name: 'foo', age: 42 }

// ✅ Good: Data that explains the test
const underageUser = { name: 'Alice (16)', age: 16 }
const adultUser = { name: 'Bob (25)', age: 25 }
```

### Use Factories/Builders for Complex Objects
```javascript
// Test data factory
function createTestUser(overrides = {}) {
  return {
    id: 'test-user-123',
    email: 'test@example.com',
    name: 'Test User',
    role: 'user',
    createdAt: new Date('2024-01-01'),
    ...overrides
  }
}

// Usage
test('should allow admin to delete users', () => {
  const admin = createTestUser({ role: 'admin' })
  const result = deleteUser(admin, targetUserId)
  expect(result.success).toBe(true)
})
```

### Isolate Test Data
- Each test should have independent data
- Clean up after tests (databases, files, etc.)
- Use transactions for database tests when possible

## Mocking & Stubbing

### When to Mock
- External services (APIs, databases)
- Slow operations (file I/O, network calls)
- Non-deterministic behavior (random, dates, timers)
- Third-party dependencies

### Mock Appropriately
```javascript
// ❌ Bad: Over-mocking makes test meaningless
jest.mock('./calculator')
calculator.add.mockReturnValue(5)
expect(calculator.add(2, 3)).toBe(5) // Just testing the mock!

// ✅ Good: Mock external dependencies, test your logic
jest.mock('./emailService')
emailService.send.mockResolvedValue({ sent: true })

test('should send welcome email after registration', async () => {
  const user = await userService.register({ email: 'test@example.com' })

  expect(emailService.send).toHaveBeenCalledWith({
    to: 'test@example.com',
    subject: 'Welcome!',
    template: 'welcome'
  })
})
```

## Error & Edge Case Testing

### Test Error Conditions
```javascript
describe('fetchUser', () => {
  test('should throw error when user not found', async () => {
    await expect(fetchUser('nonexistent-id'))
      .rejects.toThrow('User not found')
  })

  test('should throw error when network fails', async () => {
    api.get.mockRejectedValue(new Error('Network error'))

    await expect(fetchUser('user-123'))
      .rejects.toThrow('Network error')
  })
})
```

### Test Boundary Conditions
```javascript
describe('validateAge', () => {
  test('should accept age exactly 18', () => {
    expect(validateAge(18)).toBe(true)
  })

  test('should reject age just under 18', () => {
    expect(validateAge(17)).toBe(false)
  })

  test('should accept age 0', () => {
    expect(validateAge(0)).toBe(true)
  })

  test('should reject negative age', () => {
    expect(validateAge(-1)).toBe(false)
  })

  test('should reject age over 150', () => {
    expect(validateAge(151)).toBe(false)
  })
})
```

## Async Testing

### Handle Promises Correctly
```javascript
// ✅ Option 1: async/await
test('should fetch user data', async () => {
  const user = await fetchUser('user-123')
  expect(user.name).toBe('Test User')
})

// ✅ Option 2: return promise
test('should fetch user data', () => {
  return fetchUser('user-123').then(user => {
    expect(user.name).toBe('Test User')
  })
})

// ❌ Bad: Not waiting for promise
test('should fetch user data', () => {
  fetchUser('user-123').then(user => {
    expect(user.name).toBe('Test User') // May not run!
  })
})
```

### Test Race Conditions
```javascript
test('should handle concurrent requests correctly', async () => {
  const promises = [
    updateUser('user-1', { name: 'Alice' }),
    updateUser('user-1', { name: 'Bob' }),
    updateUser('user-1', { name: 'Charlie' })
  ]

  await Promise.all(promises)

  const user = await fetchUser('user-1')
  // Verify last-write-wins or other conflict resolution
  expect(user.name).toBe('Charlie')
})
```

## Test Organization

### Group Related Tests
```javascript
describe('ShoppingCart', () => {
  describe('addItem', () => {
    test('should add item to empty cart', () => {})
    test('should increase quantity for existing item', () => {})
    test('should throw error for invalid item', () => {})
  })

  describe('removeItem', () => {
    test('should remove item completely', () => {})
    test('should decrease quantity when count > 1', () => {})
    test('should throw error when item not in cart', () => {})
  })

  describe('calculateTotal', () => {
    test('should sum all item prices', () => {})
    test('should apply discount when applicable', () => {})
    test('should return 0 for empty cart', () => {})
  })
})
```

### Use Setup/Teardown Appropriately
```javascript
describe('Database tests', () => {
  beforeEach(async () => {
    // Run before each test
    await db.connect()
    await db.clear()
  })

  afterEach(async () => {
    // Run after each test
    await db.disconnect()
  })

  test('should save user to database', async () => {
    // db is fresh and connected
  })
})
```

## Common Testing Pitfalls

### ❌ Don't: Depend on Test Order
```javascript
// Bad: These tests depend on each other
test('should create user', () => {
  user = createUser({ name: 'Alice' })
})

test('should update user', () => {
  updateUser(user.id, { name: 'Bob' }) // Depends on previous test!
})
```

### ❌ Don't: Test Multiple Things
```javascript
// Bad: Testing too much in one test
test('user workflow', () => {
  const user = createUser()
  expect(user).toBeDefined()

  const updated = updateUser(user.id, { name: 'New' })
  expect(updated.name).toBe('New')

  deleteUser(user.id)
  expect(getUser(user.id)).toBeNull()
})

// Good: Separate tests for each behavior
test('should create user', () => {})
test('should update user name', () => {})
test('should delete user', () => {})
```

### ❌ Don't: Use Real Dates/Times
```javascript
// Bad: Tests fail at different times
test('should show correct age', () => {
  const user = { birthDate: new Date('1990-01-01') }
  expect(calculateAge(user)).toBe(34) // Fails next year!
})

// Good: Mock the current date
test('should show correct age', () => {
  jest.useFakeTimers()
  jest.setSystemTime(new Date('2024-01-01'))

  const user = { birthDate: new Date('1990-01-01') }
  expect(calculateAge(user)).toBe(34)
})
```

### ❌ Don't: Leave Debug Code
```javascript
// Bad: Leftover debug code
test('should process payment', () => {
  console.log('Testing payment...') // Remove!
  // test.only('should process payment', () => { // Remove!
})
```

## Framework-Specific Patterns

### Examine Existing Tests First
Before writing tests, look at the project's existing test files to match:
- Testing framework (Jest, Vitest, Mocha, etc.)
- Assertion style (expect, assert, should)
- Mock library usage
- File naming conventions
- Folder structure

### Follow Project Conventions
- Use the same test file naming pattern (*.test.js, *.spec.js, etc.)
- Match existing test structure and organization
- Use the same utilities and helpers
- Follow established patterns for mocking

## Test Checklist

Before submitting tests:
- [ ] Tests are deterministic (pass consistently)
- [ ] Tests are independent (can run in any order)
- [ ] Test names clearly describe behavior
- [ ] Happy path is covered
- [ ] Edge cases are covered
- [ ] Error conditions are tested
- [ ] No debug code (console.log, .only, .skip)
- [ ] Tests actually run and pass
- [ ] Tests are reasonably fast
- [ ] Mocks are appropriate and minimal

## Running & Debugging Tests

### Run tests before committing
```bash
# Run all tests
npm test

# Run tests in watch mode
npm test -- --watch

# Run specific test file
npm test path/to/test.spec.js

# Run tests matching pattern
npm test -- --grep "user registration"

# Run with coverage
npm test -- --coverage
```

### Debug failing tests
1. Run the specific failing test in isolation
2. Add console.log to understand state
3. Use debugger statements
4. Check test data setup
5. Verify mocks are configured correctly

Remember: Good tests are a safety net that enables confident refactoring and rapid development. They should be clear, maintainable, and trustworthy.
