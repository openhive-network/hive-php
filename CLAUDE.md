# CLAUDE.md - hive-php

## Project Overview

PHP library for interacting with the Hive blockchain network. Enables PHP developers to:
- Connect to Hive blockchain nodes via JSON-RPC
- Create, sign, and broadcast transactions
- Manage cryptographic keys (private/public)
- Query blockchain data (accounts, balances, etc.)
- Handle Hive operations (votes, transfers, comments, etc.)

**Package:** `mahdiyari/hive-php`
**License:** MIT
**Author:** Mahdi Yari (@mahdiyari on Hive)

## Tech Stack

- **Language:** PHP (no strict version requirement)
- **Dependencies:**
  - `stephenhill/base58` (^1.1) - Base58 encoding for keys
  - `simplito/elliptic-php` (^1.0) - secp256k1 elliptic curve cryptography
- **Autoloading:** PSR-4 (`Hive\` → `lib/`)

## Directory Structure

```
hive-php/
├── lib/                     # Main library code
│   ├── Hive.php            # Main entry point - transaction creation, signing, broadcasting
│   └── Helpers/
│       ├── Asset.php       # Crypto assets (HIVE, HBD, VESTS) with precision handling
│       ├── Network.php     # JSON-RPC client with automatic node failover
│       ├── PrivateKey.php  # Private key management, signing, canonical signatures
│       ├── PublicKey.php   # Public key management, verification
│       ├── Serializer.php  # Binary serialization for all operation types
│       └── Transaction.php # Transaction data structure
├── composer.json           # Dependency management
├── LICENSE                 # MIT License
└── README.md               # Usage documentation
```

## Development Commands

```bash
# Install as dependency
composer require mahdiyari/hive-php

# Install for development
composer install
```

No test suite, linting, or build commands are configured in this repository.

## Key Files

| File | Purpose |
|------|---------|
| `lib/Hive.php` | Main facade class - public API for all blockchain operations |
| `lib/Helpers/PrivateKey.php` | Key encoding/decoding, transaction signing |
| `lib/Helpers/Network.php` | RPC communication with failover (7s timeout) |
| `lib/Helpers/Serializer.php` | Binary encoding for 50+ operation types |
| `lib/Helpers/Asset.php` | Asset parsing with legacy ticker conversion (STEEM→HIVE) |
| `composer.json` | PSR-4 autoloading and dependencies |

## Coding Conventions

- **Namespace:** All code under `Hive\` with helpers in `Hive\Helpers\`
- **Architecture:** Clean layered design - API → Crypto → Network → Serialization
- **Pattern:** Create transaction → sign with private key → broadcast
- **Static factories:** `Asset::fromString()` for parsing
- **Private properties:** Use getter/setter methods
- **Error handling:** Exceptions for error management

## CI/CD Notes

No CI/CD pipeline is configured. No `.gitlab-ci.yml` or GitHub Actions workflows exist.

If adding CI, consider:
- PHPUnit for unit tests
- PHP-CS-Fixer or PHPCS for code style
- PHPStan or Psalm for static analysis
