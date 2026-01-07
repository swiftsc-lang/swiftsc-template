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
│   └── main_test.stc     # Contract tests
├── .gitignore
├── README.md
└── swiftsc.toml          # Project configuration
```

## Features

- ✅ Example ERC20-style token contract
- ✅ Security best practices (SafeMath, reentrancy protection)
- ✅ Comprehensive test suite
- ✅ Pre-configured build settings
- ✅ GitHub Actions CI/CD ready

## Building

```bash
swiftsc build src/main.stc --output build/contract.wasm
```

## Testing

```bash
swiftsc test
```

## Security Analysis

```bash
swiftsc analyze src/main.stc --verbose
```

## Documentation

- [SwiftSC Language Guide](https://github.com/swiftsc-lang/swiftsc-docs)
- [Standard Library Reference](https://github.com/swiftsc-lang/swiftsc-stdlib)
- [Security Best Practices](https://github.com/swiftsc-lang/swiftsc-docs/blob/main/docs/guides/security_analysis.md)

## License

MIT
