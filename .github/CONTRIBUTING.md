# Contributing to Egypt E-Invoice System

Thank you for your interest in contributing! This guide will help you get started.

## Code of Conduct

By participating in this project, you agree to maintain a respectful and inclusive environment for everyone.

## How to Contribute

### Reporting Bugs

1. Check existing [issues](https://github.com/devMostafaElzoghbey/e-invoice/issues) to avoid duplicates
2. Use the [Bug Report](.github/ISSUE_TEMPLATE/bug_report.md) template
3. Include steps to reproduce, expected vs actual behavior, and environment details

### Suggesting Features

1. Check existing issues and the [Roadmap](../docs/ROADMAP.md)
2. Use the [Feature Request](.github/ISSUE_TEMPLATE/feature_request.md) template
3. Explain the problem and proposed solution

### Submitting Code

1. **Fork** the repository
2. **Create a branch** from `develop`:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Make your changes** following our coding conventions
4. **Write tests** for new functionality
5. **Run the test suite**:
   ```bash
   npm run test
   npm run lint
   npm run format:check
   ```
6. **Commit** using [Conventional Commits](https://www.conventionalcommits.org/):
   ```bash
   git commit -m "feat(module): add new feature"
   ```
7. **Push** and create a Pull Request against `develop`

## Development Setup

See the [Development Guide](../docs/DEVELOPMENT_GUIDE.md) for detailed setup instructions.

## Coding Standards

- **TypeScript** strict mode enabled
- **Prettier** for formatting (auto-format on save)
- **ESLint** for linting
- Follow NestJS conventions for module structure
- Write meaningful commit messages
- Add JSDoc comments for public APIs
- Maintain test coverage above 75%

## Pull Request Guidelines

- Fill out the PR template completely
- Link related issues
- Keep PRs focused and reasonably sized
- Ensure CI passes before requesting review
- Respond to review feedback promptly

## Questions?

Open a [Discussion](https://github.com/devMostafaElzoghbey/e-invoice/discussions) for questions or ideas.
