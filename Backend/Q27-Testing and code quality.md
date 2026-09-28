# Testing and Code Quality

## 1. What is Testing?

Testing is the process of **checking whether software behaves as expected**.

The goal is to find bugs before users find them.

Example:

    Requirement:
    User should not be able to withdraw more money than their balance.

    Test:
    Balance = ₹1000
    Withdrawal = ₹1500

    Expected:
    Transaction should fail.

    Actual:
    Transaction succeeds.

    Result:
    ❌ Bug found

---

# 2. Why Do We Need Testing?

Without testing:

    Developer writes code
          ↓
    Code deployed
          ↓
    User finds bug
          ↓
    Production issue
          ↓
    Emergency fix

With testing:

    Developer writes code
          ↓
    Automated tests
          ↓
    Bugs discovered early
          ↓
    Fix
          ↓
    Deploy

Testing helps with:

- Finding bugs
- Preventing regressions
- Refactoring safely
- Improving reliability
- Verifying requirements
- Increasing confidence
- Protecting critical business logic

---

# 3. What is Code Quality?

Code quality means how well the code satisfies characteristics such as:

- Correctness
- Readability
- Maintainability
- Testability
- Reliability
- Security
- Performance
- Consistency
- Simplicity

Good code is not just code that works.

Good code should also be:

    Easy to understand
    Easy to test
    Easy to modify
    Difficult to misuse
    Consistent with the project

---

# 4. Testing vs Code Quality

Testing answers:

    "Does the software behave correctly?"

Code quality answers:

    "Is the code well-designed, maintainable, readable, and reliable?"

They complement each other.

Example:

    Code works correctly
          +
    Poor structure
          +
    Difficult to maintain
          ↓
    Low code quality

---

# 5. Testing Pyramid

A common testing strategy is:

                    E2E
                   /   \
              Integration
                 /     \
              Unit Tests

The idea is to have:

- Many fast unit tests
- A reasonable number of integration tests
- Fewer expensive end-to-end tests

---

# 6. Unit Testing

Unit testing tests a small isolated piece of code.

Examples:

- Function
- Utility
- Service method
- Business rule

Example:

    calculateDiscount(1000, 10)

Expected:

    900

The test focuses on the function rather than the entire application.

---

# 7. Unit Test Example

Suppose we have:

    function add(a, b) {
        return a + b;
    }

Tests:

    add(2, 3) → 5
    add(0, 5) → 5
    add(-2, 2) → 0

The function is tested independently.

---

# 8. What Makes a Good Unit Test?

A good unit test should generally be:

- Small
- Fast
- Deterministic
- Independent
- Easy to understand
- Focused on one behavior

A common mental model:

    Arrange
       ↓
    Act
       ↓
    Assert

---

# 9. Arrange → Act → Assert

### Arrange

Prepare test data.

    balance = 1000
    withdrawal = 500

### Act

Execute the functionality.

    result = withdraw(balance, withdrawal)

### Assert

Check the result.

    expect(result).toBe(500)

This pattern makes tests easier to read.

---

# 10. Integration Testing

Integration testing checks whether multiple components work correctly together.

Example:

    API
      ↓
    Service
      ↓
    Database

An integration test can verify the complete interaction.

Example:

    POST /users

Expected:

    API receives request
       ↓
    Validation
       ↓
    Service
       ↓
    Database
       ↓
    User created
       ↓
    HTTP 201

---

# 11. Unit vs Integration Testing

| Unit Test | Integration Test |
|---|---|
| Tests small isolated unit | Tests multiple components |
| Very fast | Usually slower |
| Dependencies often mocked | Real dependencies may be used |
| Easy to debug | More realistic |
| Large number recommended | Fewer than unit tests |

---

# 12. End-to-End Testing

End-to-end testing verifies the complete user flow.

Example:

    User opens website
         ↓
    Login
         ↓
    Search product
         ↓
    Add to cart
         ↓
    Checkout
         ↓
    Payment
         ↓
    Order created

The test verifies the system from the user's perspective.

---

# 13. Unit vs Integration vs E2E

### Unit

    Function

### Integration

    API + Service + Database

### E2E

    User → Frontend → Backend → Database → External services

---

# 14. Functional Testing

Functional testing verifies whether a feature behaves according to its requirements.

Example:

Requirement:

    User can reset password using email.

Test:

    Enter registered email
       ↓
    Receive reset email
       ↓
    Open link
       ↓
    Set new password
       ↓
    Login using new password

---

# 15. Non-Functional Testing

Non-functional testing checks characteristics other than basic functionality.

Examples:

- Performance
- Scalability
- Security
- Reliability
- Availability
- Usability

Example:

    Requirement:
    API should support 1,000 requests/sec.

Load testing can verify this requirement.

---

# 16. Regression Testing

Regression testing verifies that new changes did not break existing functionality.

Example:

Before change:

    Login works
    Signup works
    Orders work

Developer changes authentication.

After change:

    Login works
    Signup works
    Orders ❌

The authentication change caused a regression.

Automated regression tests can detect this.

---

# 17. Smoke Testing

Smoke testing is a quick check to determine whether the main application functionality works.

Example:

After deployment:

    Application starts?
    Login works?
    Main API works?
    Database connection works?
    Critical page loads?

If basic functionality fails, deeper testing may not be useful yet.

---

# 18. Sanity Testing

Sanity testing is a focused check after a specific change or fix.

Example:

Bug:

    Coupon calculation is incorrect.

Developer fixes it.

Sanity tests focus on:

    Coupon application
    Discount calculation
    Final price

Instead of testing the entire application immediately.

---

# 19. Test Cases

A test case describes:

- What to test
- Input
- Expected result
- Actual result
- Pass/fail status

Example:

    Test Case:
    Login with valid credentials

    Input:
    Email = user@example.com
    Password = correct password

    Expected:
    User successfully logs in

    Result:
    PASS

---

# 20. Positive Testing

Positive testing checks valid inputs.

Example:

    Valid email
    Valid password

Expected:

    Login succeeds.

---

# 21. Negative Testing

Negative testing checks invalid or unexpected inputs.

Examples:

    Invalid email
    Wrong password
    Empty password
    Missing required field
    Invalid ID
    Malformed JSON

Expected:

    Proper validation/error response.

---

# 22. Boundary Testing

Boundary testing checks values around limits.

Suppose:

    Minimum age = 18
    Maximum age = 60

Test:

    17 → Reject
    18 → Accept
    19 → Accept
    59 → Accept
    60 → Accept
    61 → Reject

Boundary values often reveal bugs.

---

# 23. Mocking

Mocking means replacing a real dependency with a controlled fake implementation.

Example:

Your service calls:

    Payment Gateway

During unit testing, you don't want to make a real payment.

Instead:

    Payment Service
          ↓
       Mock
          ↓
    Fake response

Example:

    paymentGateway.charge()
          ↓
    Mock returns:
    { success: true }

This allows the business logic to be tested independently.

---

# 24. Stubbing

A stub provides predetermined responses.

Example:

    getUser()
       ↓
    Stub
       ↓
    { id: 1, name: "Lokendra" }

The test controls what the dependency returns.

---

# 25. Mock vs Stub

Simple distinction:

    Stub
    → Provides controlled data/response.

    Mock
    → Can also verify whether an interaction happened as expected.

Example:

    Stub:
    getUser() returns user

    Mock:
    verify sendEmail() was called once

The exact terminology can vary between testing frameworks.

---

# 26. Test Doubles

Test doubles are substitutes for real dependencies.

Common types:

- Dummy
- Stub
- Mock
- Fake
- Spy

### Dummy

Passed around but not actually used.

### Stub

Returns predefined data.

### Mock

Verifies expected interactions.

### Fake

Working but simplified implementation.

Example:

    In-memory database

### Spy

Records how a function was called.

---

# 27. Code Coverage

Code coverage measures how much of the code is executed by tests.

Common metrics:

- Statement coverage
- Branch coverage
- Function coverage
- Line coverage

Example:

    100 lines of code
    80 lines executed by tests

Approximate statement coverage:

    80%

But high coverage does NOT automatically mean high-quality testing.

---

# 28. Why 100% Coverage Doesn't Guarantee No Bugs

Suppose:

    function divide(a, b) {
        return a / b;
    }

A test may execute the function:

    divide(10, 2) → 5

Coverage is high.

But we didn't test:

    divide(10, 0)

The code executed, but important behavior wasn't verified.

Therefore:

    Coverage ≠ Correctness

Good tests should verify meaningful behavior.

---

# 29. Test Isolation

Tests should ideally not depend on each other's execution order.

Bad:

    Test A creates user
       ↓
    Test B expects user to exist

If Test A fails, Test B also fails.

Better:

    Test B creates its own required user

Each test should have controlled setup and cleanup.

---

# 30. Deterministic Tests

A deterministic test produces the same result under the same conditions.

Bad test:

    Sometimes passes
    Sometimes fails

This is called a **flaky test**.

Common causes:

- Timing issues
- Random data
- Race conditions
- Shared state
- External services
- Time-dependent logic
- Network dependency

---

# 31. Flaky Tests

A flaky test may:

    Run 1 → PASS
    Run 2 → FAIL
    Run 3 → PASS

This is dangerous because developers stop trusting the test suite.

Solutions:

- Remove timing assumptions
- Control test data
- Mock unstable dependencies
- Avoid shared state
- Wait for real conditions instead of arbitrary sleep
- Investigate concurrency issues

---

# 32. Testing Asynchronous Code

Backend applications frequently use:

- Promises
- async/await
- Queues
- Events
- Database operations

Tests must properly wait for asynchronous operations.

Conceptually:

    Start async operation
         ↓
    await result
         ↓
    Assert result

Don't assert before the asynchronous operation has completed.

---

# 33. Testing Error Handling

Don't only test successful cases.

Example:

    getUser(123)

Test:

    User exists → Success

Also test:

    User doesn't exist → 404

    Invalid ID → 400

    Database failure → 500

    Unauthorized → 401

    Forbidden → 403

---

# 34. Testing Authentication

Important authentication test cases:

### Valid credentials

    → Login successful

### Wrong password

    → Login rejected

### Unknown user

    → Login rejected

### Missing token

    → 401

### Expired token

    → 401

### Invalid token

    → 401

---

# 35. Testing Authorization

Authentication:

    "Who are you?"

Authorization:

    "Are you allowed to do this?"

Example:

    User A owns Order 101.

Test:

    User A → GET /orders/101
    → Allowed

    User B → GET /orders/101
    → Forbidden / Not found according to system design

This is especially important for preventing IDOR/BOLA vulnerabilities.

---

# 36. Testing APIs

For an API, test:

### Request

- Method
- URL
- Headers
- Query parameters
- Path parameters
- Body

### Response

- Status code
- Response body
- Headers
- Error format

### Behavior

- Authentication
- Authorization
- Validation
- Business rules
- Database changes

---

# 37. Example API Test

Endpoint:

    POST /orders

Request:

    {
      productId: "123",
      quantity: 2
    }

Test:

    Valid product
    Valid quantity
    Authenticated user

Expected:

    HTTP 201
    Order created

Negative tests:

    quantity = 0
    → 400

    product doesn't exist
    → 404

    no authentication
    → 401

    insufficient stock
    → Business error

---

# 38. Testing Database Logic

Suppose:

    createOrder()

does:

    Create order
    Reduce stock
    Create payment record

Test:

    All operations succeed
        ↓
    Transaction commits

Also test:

    Stock update fails
        ↓
    Transaction rolls back

This verifies transactional behavior.

---

# 39. Testing External APIs

Suppose your backend calls:

    Stripe
    Google Maps
    SendGrid
    AWS
    Another internal service

Don't make real external requests in every unit test.

Instead:

    Backend
       ↓
    Mock external API
       ↓
    Controlled response

Test scenarios such as:

    Success
    Timeout
    400 response
    500 response
    Rate limit
    Network failure

---

# 40. Contract Testing

Contract testing verifies that two services agree on an API contract.

Example:

    Service A
       ↓
    GET /users/123
       ↓
    Service B

Expected response:

    {
      id,
      name,
      email
    }

If Service B changes:

    email → emailAddress

Service A may break.

Contract tests can detect this compatibility problem.

---

# 41. Load Testing

Load testing checks how the system behaves under expected traffic.

Example:

    1,000 users
    5,000 requests/minute

Measure:

- Response time
- Throughput
- Error rate
- CPU
- Memory
- Database load

---

# 42. Stress Testing

Stress testing pushes the system beyond normal expected limits.

Example:

Normal:

    1,000 requests/sec

Stress:

    10,000 requests/sec

Goal:

Understand:

- Where the system breaks
- How it degrades
- Whether it recovers properly

---

# 43. Performance Testing

Performance testing evaluates:

- Latency
- Throughput
- Resource usage
- Response time
- Database performance

Important metrics:

    p50
    p95
    p99

Example:

    p95 latency = 200ms

Means approximately 95% of measured requests completed within 200ms, depending on the measurement methodology.

---

# 44. Security Testing

Security testing can check:

- Authentication
- Authorization
- Input validation
- SQL injection
- NoSQL injection
- XSS
- CSRF
- Rate limiting
- File upload security
- Secrets exposure
- Access control

Example:

    GET /users/123

Test whether User A can access User B's private data.

---

# 45. Static Code Analysis

Static analysis examines code without executing it.

Tools can detect:

- Potential bugs
- Unused variables
- Complexity
- Bad patterns
- Security issues
- Style problems

Common JavaScript/TypeScript tools include:

- ESLint
- TypeScript compiler
- SonarQube
- Prettier

---

# 46. Linting

Linting checks code against defined rules.

Example:

    const user = "Lokendra"

If a variable is never used, ESLint may report it.

Linting helps maintain consistency and catch common mistakes.

---

# 47. Formatting

Code formatting automatically enforces a consistent style.

Example:

    const user={name:"Lokendra",age:23};

Formatter:

    const user = {
      name: "Lokendra",
      age: 23,
    };

Tools such as Prettier help teams maintain consistent formatting.

---

# 48. Type Checking

TypeScript can detect many problems before runtime.

Example:

    const age: number = "25";

TypeScript reports a type error.

This can prevent certain classes of bugs before deployment.

---

# 49. Code Review

Code review means another developer examines the change before it is merged.

Review areas:

- Correctness
- Design
- Security
- Performance
- Readability
- Tests
- Error handling
- Edge cases

A good review asks:

    "Does this work?"

and also:

    "Will this remain maintainable?"

---

# 50. Good Code Review Principles

Review the code, not the person.

Focus on:

- Requirements
- Correctness
- Simplicity
- Maintainability
- Security
- Performance
- Testing

Avoid unnecessary style debates when automated tools can handle them.

---

# 51. SOLID and Code Quality

SOLID principles can improve maintainability.

### S — Single Responsibility Principle

A class/module should have a focused responsibility.

### O — Open/Closed Principle

Software should generally be open for extension and closed for unnecessary modification.

### L — Liskov Substitution Principle

Subtypes should be usable where their base type is expected.

### I — Interface Segregation Principle

Prefer focused interfaces over unnecessarily large interfaces.

### D — Dependency Inversion Principle

High-level logic should depend on abstractions rather than concrete implementations where appropriate.

Don't apply SOLID mechanically.

Use it to solve real design problems.

---

# 52. DRY

DRY:

    Don't Repeat Yourself

If the same business logic is duplicated:

    Controller A → duplicate logic
    Controller B → duplicate logic
    Service C   → duplicate logic

A change may need to be made in multiple places.

Extract reusable logic where appropriate.

But don't create abstractions just to eliminate every repeated line.

---

# 53. KISS

KISS:

    Keep It Simple

Prefer the simplest design that correctly solves the problem.

Bad:

    10 layers
    15 abstractions
    Complex inheritance

when the requirement is simply:

    Validate → Process → Save

Simple code is often easier to test and maintain.

---

# 54. YAGNI

YAGNI:

    You Aren't Gonna Need It

Don't build complicated functionality just because it might be needed someday.

Example:

Don't create a distributed event architecture for:

    A small CRUD application

unless the requirements justify it.

---

# 55. Separation of Concerns

Different responsibilities should be separated.

Example:

    Controller
       ↓
    Service
       ↓
    Repository
       ↓
    Database

Controller:

    Handles HTTP concerns

Service:

    Handles business logic

Repository:

    Handles data access

This makes each layer easier to test.

---

# 56. Dependency Injection

Dependency injection makes dependencies replaceable.

Example:

    OrderService
         ↓
    PaymentService

Instead of hardcoding the payment implementation, inject it.

Production:

    OrderService → RealPaymentService

Testing:

    OrderService → FakePaymentService

This improves testability.

---

# 57. Error Handling and Code Quality

Good backend code should handle failures intentionally.

Bad:

    try {
      ...
    } catch (error) {
    }

The error disappears.

Better:

    Log useful context
    Return appropriate error
    Preserve original error information
    Avoid exposing sensitive details

---

# 58. Logging in Tests

Avoid relying only on logs to verify behavior.

Bad:

    Test runs
    Developer checks console manually

Better:

    Assert expected behavior

Example:

    expect(response.status).toBe(404)

Logs can help debug failures, but assertions determine whether a test passes.

---

# 59. Test Data Management

Good tests should use controlled data.

Options:

- Fixtures
- Factories
- Seed data
- Test database
- In-memory database
- Transaction rollback

Example:

    createTestUser()
    createTestProduct()
    createTestOrder()

Factories reduce repetitive setup code.

---

# 60. Test Environment

Keep testing environments separate from production.

Example:

    Development
        ↓
    Test
        ↓
    Staging
        ↓
    Production

Never allow automated tests to accidentally modify production data.

---

# 61. CI/CD and Testing

A typical pipeline:

    Developer pushes code
            ↓
        GitHub
            ↓
        CI Pipeline
            ↓
       Install dependencies
            ↓
          Lint
            ↓
       Type checking
            ↓
       Unit tests
            ↓
    Integration tests
            ↓
        Build
            ↓
      Deploy / Review

Automated checks prevent broken code from being merged or deployed.

---

# 62. Test-Driven Development (TDD)

TDD follows:

    Red
     ↓
    Green
     ↓
    Refactor

### Red

Write a test that fails.

### Green

Write the minimum code needed to pass.

### Refactor

Improve the implementation while keeping tests passing.

TDD is a development approach, not a requirement for every project.

---

# 63. Behavior-Driven Development (BDD)

BDD focuses on expected behavior.

Example:

    Given a user has ₹1000
    When the user withdraws ₹500
    Then the remaining balance should be ₹500

This describes behavior in a human-readable way.

---

# 64. Scenario-Based Question 1

### Scenario

You have an e-commerce application.

Two users purchase the last available product at exactly the same time.

How would you test this?

### Answer

I would test concurrent purchase requests.

    Initial stock = 1

    Request A → Buy product
    Request B → Buy product

Expected:

    One order succeeds.
    One order fails due to insufficient stock.

I would also verify:

- Stock never becomes negative
- No duplicate inventory deduction
- Database transaction behavior
- Correct error response
- Order records remain consistent

The test should specifically target the race condition.

---

# 65. Scenario-Based Question 2

### Scenario

Your login API works correctly, but after a recent authentication change, some existing users cannot log in.

What type of testing would help?

### Answer

This is a potential **regression**.

I would:

    Run existing authentication tests
        ↓
    Test valid credentials
        ↓
    Test invalid credentials
        ↓
    Test token generation
        ↓
    Test token validation
        ↓
    Test existing user accounts

The goal is to identify which existing behavior was broken by the new change.

---

# 66. Scenario-Based Question 3

### Scenario

Your API calls a payment provider.

You want to test what happens if the payment provider is down.

How would you test it?

### Answer

I would mock the payment provider and simulate:

    Payment provider → 500

Then verify:

- API returns appropriate response
- Order is not incorrectly marked as paid
- Database remains consistent
- Error is logged
- Retry behavior works if configured
- No duplicate payment occurs

I would also test:

    Timeout
    400 response
    429 response
    Network failure
    Successful payment

---

# 67. Scenario-Based Question 4

### Scenario

A test passes locally but randomly fails in CI.

What would you investigate?

### Answer

I would suspect a flaky test.

I would investigate:

- Timing assumptions
- Shared state
- Test execution order
- Random data
- Time zones
- Environment differences
- Database cleanup
- Network dependencies
- Race conditions
- Async operations not being awaited

I would reproduce the failure and remove the nondeterministic dependency rather than simply rerunning the test until it passes.

---

# 68. Scenario-Based Question 5

### Scenario

Your test suite takes 45 minutes to complete.

Developers start avoiding it.

What would you do?

### Answer

I would analyze the test suite and identify slow tests.

Possible improvements:

- Increase fast unit test coverage
- Reduce unnecessary E2E tests
- Parallelize independent tests
- Mock expensive external services
- Optimize database setup
- Reuse test infrastructure where safe
- Remove duplicate tests
- Run targeted tests during development
- Run the complete suite in CI

Goal:

    Fast developer feedback
        +
    Reliable CI coverage

---

# 69. Scenario-Based Question 6

### Scenario

An API returns HTTP 200 even when the database operation fails.

What would you test?

### Answer

I would test failure propagation.

    Database operation
          ↓
        Failure
          ↓
    Service handles error
          ↓
    Controller returns correct response

Expected:

    Not 200

Instead, the API should return an appropriate error response according to the API contract.

I would also verify:

- Transaction rollback
- Error logging
- No partial data
- Consistent error format

---

# 70. Scenario-Based Question 7

### Scenario

A developer added a new discount feature.

How would you test it?

### Answer

I would test:

### Positive cases

    Valid coupon
    → Discount applied

### Negative cases

    Invalid coupon
    → Rejected

### Boundary cases

    Minimum purchase amount
    Maximum discount
    Expired coupon

### Business rules

    User already used coupon
    Coupon limited to specific products
    Coupon limited to specific users

### Integration

    Final order total
    Payment amount
    Database record

### Regression

    Existing checkout behavior still works

---

# 71. Scenario-Based Question 8

### Scenario

A user submits the same payment request twice because the first request timed out.

How would you test the system?

### Answer

Send two requests with the same idempotency key:

    Request 1 → payment
    Request 2 → same payment key

Expected:

    Only one payment operation is processed.

Verify:

- Only one payment record
- Only one order confirmation
- Same result returned for duplicate request
- No duplicate charge
- Proper database consistency

---

# 72. Scenario-Based Question 9

### Scenario

Your API works with 10 users but becomes extremely slow with 10,000 users.

What testing would you perform?

### Answer

I would perform:

- Load testing
- Stress testing
- Performance testing

Measure:

    p50 latency
    p95 latency
    p99 latency
    Throughput
    Error rate
    CPU
    Memory
    Database load
    Connection pool usage

Then identify the bottleneck.

Possible bottlenecks:

    Database
    CPU
    Memory
    Network
    External API
    Lock contention

---

# 73. Scenario-Based Question 10

### Scenario

You have a function with 95% code coverage, but users are still finding bugs.

What does this tell you?

### Answer

High code coverage does not guarantee good tests.

The tests may execute the code without verifying important behaviors.

I would review:

- Assertions
- Edge cases
- Negative cases
- Boundary conditions
- Business rules
- Error handling
- Integration behavior

The goal is meaningful coverage, not simply a high percentage.

---

# 74. Scenario-Based Question 11

### Scenario

Your service directly calls a real third-party API in every unit test.

Why can this be a problem?

### Answer

It can make tests:

- Slow
- Expensive
- Unreliable
- Dependent on network availability
- Dependent on external API behavior
- Difficult to reproduce

For unit tests, I would mock the external API.

Then separately use integration/contract tests to verify the real integration where appropriate.

---

# 75. Scenario-Based Question 12

### Scenario

A developer says:

    "My code works, so we don't need tests."

How would you respond?

### Answer

Working manually once does not prove that the code will continue working after future changes.

Tests provide:

- Repeatable verification
- Regression protection
- Faster feedback
- Safer refactoring
- Documentation of expected behavior

Testing should focus especially on important business logic and failure scenarios.

---

# 76. Scenario-Based Question 13

### Scenario

A user can access another user's order by changing:

    /orders/123

to:

    /orders/124

What should you test?

### Answer

This is an authorization/object-access-control scenario.

Test:

    User A owns Order 123
    User A → /orders/123
    Expected → Allowed

    User A → /orders/124
    Expected → Access denied or resource not found

Also test:

- Different users
- Admin permissions
- Invalid order IDs
- Missing authentication
- API-level authorization

---

# 77. Scenario-Based Question 14

### Scenario

A test depends on the current date.

Today it passes.

Next month it fails.

What is the problem?

### Answer

The test depends on real system time.

This creates nondeterministic behavior.

Instead:

    Real system time
          ↓
       Inject / mock clock
          ↓
    Controlled test date

Then the test can explicitly verify:

    Date = 2026-09-27

rather than relying on the actual current date.

---

# 78. Scenario-Based Question 15

### Scenario

You are reviewing a pull request with 500 lines of code.

What would you check?

### Answer

I would review:

    Requirements
       ↓
    Correctness
       ↓
    Business logic
       ↓
    Error handling
       ↓
    Security
       ↓
    Performance
       ↓
    Database changes
       ↓
    Tests
       ↓
    Readability
       ↓
    Maintainability

I would also look for:

- Unnecessary complexity
- Duplicated logic
- Missing edge cases
- Missing authorization
- Potential race conditions
- Poor error handling

---

# 79. Scenario-Based Question 16

### Scenario

A developer fixes a production bug.

What should happen next?

### Answer

A good process is:

    Reproduce the bug
          ↓
    Write a regression test
          ↓
    Fix the bug
          ↓
    Run regression test
          ↓
    Run related tests
          ↓
    Run complete test suite
          ↓
    Deploy

The regression test ensures the same bug is less likely to return.

---

# 80. Scenario-Based Question 17

### Scenario

A function has many `if/else` branches.

How would you test it?

### Answer

I would identify each meaningful branch and test:

- Normal path
- Each important condition
- Boundary values
- Invalid input
- Error paths
- Combined conditions

Example:

    if user.isAdmin
        → Test admin

    else if user.isOwner
        → Test owner

    else
        → Test unauthorized user

Branch coverage can help identify untested paths.

---

# 81. Scenario-Based Question 18

### Scenario

Your backend has:

    Controller
       ↓
    Service
       ↓
    Repository
       ↓
    Database

How would you test each layer?

### Answer

Controller:

    Request/response behavior

Service:

    Business rules

Repository:

    Database interaction

Integration:

    Controller + Service + Repository + Test DB

This gives focused unit tests plus realistic integration tests.

---

# 82. Testing Strategy for a Backend Project

A practical strategy:

    Business Logic
        ↓
    Unit Tests

    API + Database
        ↓
    Integration Tests

    Important User Flows
        ↓
    E2E Tests

    Performance Requirements
        ↓
    Load Tests

    Security Requirements
        ↓
    Security Tests

    Every Production Bug
        ↓
    Regression Test

---

# 83. Code Quality Checklist

Before merging code:

    □ Is the code correct?
    □ Is the business logic clear?
    □ Are edge cases handled?
    □ Are errors handled?
    □ Are tests included?
    □ Are existing tests passing?
    □ Is authorization correct?
    □ Are sensitive values protected?
    □ Is the code readable?
    □ Is unnecessary duplication avoided?
    □ Is complexity reasonable?
    □ Are database queries efficient?
    □ Are logs useful?
    □ Is the change backward compatible?
    □ Has the code been reviewed?

---

# 84. Production Quality Mental Model

Think about quality at multiple levels:

    Correctness
        ↓
    Testing
        ↓
    Code Review
        ↓
    Static Analysis
        ↓
    Security
        ↓
    Performance
        ↓
    Observability
        ↓
    CI/CD
        ↓
    Production Monitoring

Quality is a continuous process, not a single testing step.

---

# 85. Common Testing Mistakes

### 1. Testing only happy paths

Also test failures and edge cases.

### 2. Chasing 100% coverage

Coverage is a metric, not the final goal.

### 3. Testing implementation instead of behavior

Tests should generally verify what the system does rather than tightly coupling to internal implementation details.

### 4. Large complicated tests

Prefer focused tests.

### 5. Shared test state

Tests should be isolated.

### 6. Ignoring flaky tests

Flaky tests reduce trust in the test suite.

### 7. Testing only manually

Automate repeatable checks.

### 8. No regression tests

Production bugs should often lead to tests.

### 9. Testing only success cases

Failure behavior matters.

### 10. Making every test an E2E test

E2E tests are valuable but expensive and slower.

---

# 86. Quick Revision

    Testing
    → Verifies software behavior.

    Unit Test
    → Tests a small isolated unit.

    Integration Test
    → Tests interaction between components.

    E2E Test
    → Tests complete user flow.

    Regression Test
    → Ensures old functionality still works.

    Smoke Test
    → Quick check of critical functionality.

    Sanity Test
    → Focused check after a change.

    Positive Test
    → Valid input.

    Negative Test
    → Invalid input.

    Boundary Test
    → Tests values around limits.

    Mock
    → Controlled dependency used to test interactions.

    Stub
    → Provides predetermined responses.

    Code Coverage
    → Measures how much code tests execute.

    Flaky Test
    → Test that inconsistently passes/fails.

    Load Test
    → Tests expected traffic.

    Stress Test
    → Pushes system beyond normal capacity.

    Static Analysis
    → Analyzes code without executing it.

    Linting
    → Finds code-quality issues according to rules.

    Code Review
    → Human review of code changes.

    CI
    → Automatically runs quality checks.

    TDD
    → Red → Green → Refactor.

---

# 87. Most Important Interview Questions

1. What is unit testing?
2. Unit testing vs integration testing?
3. What is end-to-end testing?
4. What is regression testing?
5. What is mocking?
6. Mock vs stub?
7. What is code coverage?
8. Does 100% coverage mean bug-free software?
9. What is a flaky test?
10. How do you test asynchronous code?
11. How do you test external APIs?
12. How do you test database transactions?
13. How do you test authentication?
14. How do you test authorization?
15. How do you test race conditions?
16. What is load testing?
17. Load testing vs stress testing?
18. What is static code analysis?
19. What is the role of ESLint and Prettier?
20. What happens in CI after a developer pushes code?
21. How would you test a payment API?
22. How would you test an e-commerce checkout?
23. How would you test concurrent inventory updates?
24. How would you debug a flaky test?
25. How would you improve a 45-minute test suite?
26. What would you do after fixing a production bug?
27. How do you ensure code quality in a team?
28. How do you test a service that depends on a third-party API?
29. How do you test authorization between two users?
30. What is the difference between testing behavior and implementation?

---

# 88. One-Line Interview Summary

"Testing verifies that software behaves correctly across normal, edge, and failure scenarios, while code quality focuses on making the system readable, maintainable, secure, reliable, and testable; a strong backend usually combines unit, integration, and E2E testing with code review, static analysis, CI/CD, and production monitoring."