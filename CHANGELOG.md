# Changelog

## [v1.0.5] - 2026-12-03

### Changes
- Release v1.0.5
- Automated release from main branch


## [v1.0.4] - 2026-12-03

### Changes
- Release v1.0.4
- Automated release from main branch


## [v1.0.3] - 2025-08-06

### Changes
- Release v1.0.3
- Automated release from main branch


## [v1.0.2] - 2025-07-28

### Changes
- Release v1.0.2
- Automated release from main branch


## [v1.0.1] - 2025-07-28

### Changes
- Release v1.0.1
- Automated release from main branch


All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed
- Configured `VPC_FLOW_LOG_GROUP_NAME` is now actually used for queries (previously overridden by auto-discovery, which also needed extra IAM permissions)
- `--output` is now honored together with `--ip` (previously silently ignored)
- CSV formats 2 and 3 no longer require `--time-in-seconds`, matching the docs
- Detection rate no longer prints `NaN%` when no public IPs were checked
- `--ip` is validated as IPv4; `--time-in-seconds` rejects non-numeric input such as `5abc`
- Warning shown when a query hits the CloudWatch record limit (results may be truncated)
- Config file is written with `0600` permissions; real environment variables now override `~/.ip-query`; quoted values are supported

### Documentation
- Removed references to a non-existent interactive mode and `--file-out`
- Corrected claims about server-side filtering and unlimited results for `--ip` searches
- Clarified configuration, `--output`, `--region` and Node.js 20+ requirement

### Removed
- Stray `test-timestamps.ts` script (imported a non-existent module)

### Added
- Initial release of IP Query Tool
- VPC Flow Log analysis with threat intelligence integration
- Support for AWS Commercial and GovCloud environments
- Multiple timestamp format support (ISO 8601, Unix timestamps, simple date-time)
- CSV and plain text file input formats
- Interactive configuration setup via `--configure` command
- AWS WAF blocklist generation with confidence levels
- Comprehensive command-line interface with help system
- Automatic region detection
- Verbose logging mode
- Multiple threat intelligence sources integration
- Comprehensive unit test suite with security edge case testing
- Linting and code formatting with ESLint and Prettier
- GitHub Actions CI/CD pipeline

### Features
- **Multi-Environment Support**: Works with both AWS Commercial and GovCloud
- **Flexible Input**: Supports multiple timestamp formats and CSV/text files
- **Threat Intelligence**: Integrates with multiple threat intelligence sources
- **Security Focus**: Generates AWS WAF-ready blocklists with confidence ratings
- **User-Friendly**: Interactive configuration and comprehensive help system
- **Developer-Ready**: Full TypeScript support with comprehensive testing

### Security
- Input validation for all timestamp formats
- Protection against date corruption vulnerabilities
- Secure handling of AWS credentials and API keys
- Rate limiting for threat intelligence API calls

### Documentation
- Comprehensive README with usage examples
- Detailed timestamp format documentation
- Configuration guide for both AWS environments
- IAM permissions documentation
- Troubleshooting guide