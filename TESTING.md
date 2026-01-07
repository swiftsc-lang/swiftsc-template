# Test Guide

This guide explains how to write effective tests for SwiftSC contracts.

## Test Structure

SwiftSC tests use the `#[test]` attribute to mark test functions:

```swift
#[test]
fn test_name() {
    // Test code here
    assert_eq!(actual, expected);
}
```

## Assertions

### Basic Assertions

```swift
// Equality
assert_eq!(value, expected);

// Boolean
assert!(condition);

// Result checking
assert!(result.is_ok());
assert!(result.is_err());

// Unwrap and check
assert_eq!(result.unwrap(), expected_value);
assert_eq!(result.unwrap_err(), expected_error);
```

## Test Categories

### 1. State Initialization Tests

Verify contract initializes correctly:

```swift
#[test]
fn test_initial_state() {
    let contract = MyContract::new(params);
    
    assert_eq!(contract.field1, expected1);
    assert_eq!(contract.field2, expected2);
}
```

### 2. Success Path Tests

Test normal operations:

```swift
#[test]
fn test_operation_success() {
    let mut contract = MyContract::new();
    let result = contract.operation(valid_params);
    
    assert!(result.is_ok());
    assert_eq!(contract.state, expected_state);
}
```

### 3. Error Condition Tests

Test error handling:

```swift
#[test]
fn test_operation_fails_when_invalid() {
    let mut contract = MyContract::new();
    let result = contract.operation(invalid_params);
    
    assert!(result.is_err());
    assert_eq!(result.unwrap_err(), "Expected error message");
}
```

### 4. Edge Case Tests

Test boundary conditions:

```swift
#[test]
fn test_zero_amount() {
    // Test with zero
}

#[test]
fn test_maximum_value() {
    // Test with max value
}

#[test]
fn test_empty_input() {
    // Test with empty data
}
```

### 5. State Transition Tests

Test state changes:

```swift
#[test]
fn test_state_transition() {
    let mut contract = MyContract::new();
    
    let before = contract.get_state();
    contract.operation();
    let after = contract.get_state();
    
    assert_ne!(before, after);
}
```

## Best Practices

### 1. Test Naming

Use descriptive names that explain what is being tested:

```swift
// Good
#[test]
fn test_transfer_fails_with_insufficient_balance() { }

// Bad
#[test]
fn test1() { }
```

### 2. One Assertion Per Test

Focus each test on one specific behavior:

```swift
// Good
#[test]
fn test_balance_decreases_after_transfer() {
    let mut token = Token::new(1000);
    token.transfer(100);
    assert_eq!(token.balance(), 900);
}

// Avoid
#[test]
fn test_transfer() {
    // Testing multiple things
    assert_eq!(balance, 900);
    assert_eq!(recipient_balance, 100);
    assert!(event_emitted);
}
```

### 3. Arrange-Act-Assert Pattern

Structure tests clearly:

```swift
#[test]
fn test_example() {
    // Arrange - Set up test data
    let mut contract = MyContract::new();
    let input = 42;
    
    // Act - Perform the operation
    let result = contract.process(input);
    
    // Assert - Verify the outcome
    assert_eq!(result, expected);
}
```

### 4. Test Data Builders

Use helper functions for complex setup:

```swift
fn create_test_token() -> Token {
    Token::new(
        "Test Token".to_string(),
        "TEST".to_string(),
        1000000
    )
}

#[test]
fn test_with_helper() {
    let token = create_test_token();
    // Test code
}
```

## Common Patterns

### Testing Transfers

```swift
#[test]
fn test_transfer_updates_balances() {
    let mut token = Token::new(1000);
    let sender = msg.sender();
    let recipient = "recipient".to_string();
    
    token.transfer(recipient.clone(), 100).unwrap();
    
    assert_eq!(token.balance_of(sender), 900);
    assert_eq!(token.balance_of(recipient), 100);
}
```

### Testing Permissions

```swift
#[test]
fn test_only_owner_can_mint() {
    let mut token = Token::new();
    
    // Non-owner tries to mint
    let result = token.mint(100);
    
    assert!(result.is_err());
    assert_eq!(result.unwrap_err(), "Not authorized");
}
```

### Testing Events

```swift
#[test]
fn test_event_emitted() {
    let mut contract = MyContract::new();
    
    contract.operation();
    
    let events = contract.get_events();
    assert_eq!(events.len(), 1);
    assert_eq!(events[0].event_type, "OperationExecuted");
}
```

## Running Tests

```bash
# Run all tests
swiftsc test

# Run specific test file
swiftsc test tests/token_test.stc

# Verbose output
swiftsc test --verbose
```

## Coverage Goals

Aim for:
- **100%** of public functions tested
- **80%+** code coverage overall
- All error paths tested
- All edge cases covered

## Example: Complete Test Suite

See `tests/main_test.stc` for a comprehensive example covering:
- ✅ 20+ test cases
- ✅ Success and failure paths
- ✅ Edge cases
- ✅ State transitions
- ✅ Authorization checks
