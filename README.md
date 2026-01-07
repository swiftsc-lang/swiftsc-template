# SwiftSC Project Template

Official project template for building smart contracts with SwiftSC-Lang.

## Quick Start

```bash
# Clone this template
git clone https://github.com/swiftsc-lang/swiftsc-template my-contract
cd my-contract

# Build your contract
swiftsc build src/main.stc

# Run tests
swiftsc test

# Analyze for security issues
swiftsc analyze src/main.stc
```

## Project Structure

```
.
├── src/
│   ├── main.stc          # Main contract file
│   └── lib.stc           # Library/helper functions
├── tests/
│   └── main_test.stc     # Comprehensive test suite
├── examples/
│   ├── nft.stc           # NFT contract example
│   ├── vault.stc         # Time-locked vault example
│   └── governance.stc    # Governance/voting example
├── .gitignore
├── README.md
└── swiftsc.toml          # Project configuration
```

## Features

- ✅ Example ERC20-style token contract
- ✅ Security best practices (SafeMath, reentrancy protection)
- ✅ Comprehensive test suite (20+ test cases)
- ✅ Additional examples (NFT, Vault, Governance)
- ✅ Pre-configured build settings
- ✅ GitHub Actions CI/CD ready

## Building

```bash
# Build main contract
swiftsc build src/main.stc --output build/contract.wasm

# Build with optimizations
swiftsc build src/main.stc -o build/optimized.wasm
```

## Testing

The template includes a comprehensive test suite covering:

- Initial state validation
- Transfer operations
- Approval mechanisms
- Edge cases (zero amounts, self-transfers)
- Error conditions (insufficient balance, unauthorized access)

```bash
swiftsc test
```

## Security Analysis

Run the built-in security analyzer before deployment:

```bash
swiftsc analyze src/main.stc --verbose
```

The analyzer checks for:
- Integer overflow/underflow
- Reentrancy vulnerabilities
- Uninitialized variables
- Unchecked arithmetic

## Examples

### NFT Contract (`examples/nft.stc`)

A complete Non-Fungible Token implementation with:
- Minting and burning
- Transfer and approval mechanisms
- Metadata support
- Balance tracking

### Vault Contract (`examples/vault.stc`)

Time-locked vault demonstrating:
- Secure deposits with time locks
- SafeMath for overflow protection
- Emergency withdrawal (admin only)
- Balance and lock time queries

### Governance Contract (`examples/governance.stc`)

Simple governance system with:
- Proposal creation
- Weighted voting
- Execution after voting period
- Vote tracking

## Configuration (`swiftsc.toml`)

```toml
[package]
name = "my-contract"
version = "0.1.0"
authors = ["Your Name <you@example.com>"]

[build]
target = "wasm32-unknown-unknown"
optimize = true

[dependencies]
# Add SwiftSC standard library dependencies here
```

## Best Practices

1. **Use SafeMath**: Always use `std::math` for arithmetic operations
2. **Validate Inputs**: Check all user inputs before processing
3. **Test Thoroughly**: Write tests for all functions and edge cases
4. **Analyze Security**: Run `swiftsc analyze` before deployment
5. **Document Code**: Add comments explaining complex logic

## Deployment

```bash
# Analyze first
swiftsc analyze src/main.stc

# Build optimized
swiftsc build src/main.stc -o build/contract.wasm

# Deploy to local network
swiftsc deploy src/main.stc --network local

# Deploy to testnet
swiftsc deploy src/main.stc --network testnet
```

## Documentation

- [SwiftSC Language Guide](https://github.com/swiftsc-lang/swiftsc-docs)
- [Standard Library Reference](https://github.com/swiftsc-lang/swiftsc-stdlib)
- [Security Best Practices](https://github.com/swiftsc-lang/swiftsc-docs/blob/main/docs/guides/security_analysis.md)
- [CLI Reference](https://github.com/swiftsc-lang/swiftsc-compiler/blob/main/CLI_REFERENCE.md)

## Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Add tests for new functionality
4. Ensure all tests pass
5. Submit a pull request

## License

MIT License - see [LICENSE](LICENSE) for details

## Support

- [Report Issues](https://github.com/swiftsc-lang/swiftsc-template/issues)
- [Discussions](https://github.com/swiftsc-lang/swiftsc-template/discussions)
- Email: swiftsc-lang@proton.me
