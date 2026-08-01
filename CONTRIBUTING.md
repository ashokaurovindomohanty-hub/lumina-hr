# Contributing to Lumina HR

We welcome bug reports, feature requests, and pull requests!

## Code of Conduct

Be respectful and inclusive. We don't tolerate harassment.

## Getting Started

1. Fork the repository
2. Clone locally: `git clone https://github.com/YOUR_USERNAME/lumina-hr.git`
3. Create a feature branch: `git checkout -b feature/my-feature`
4. Make changes and commit with clear messages
5. Push to your fork and open a PR

## Development Setup

```bash
pnpm install
cd src/frontend && pnpm dev  # Frontend
cd src/backend && mops build  # Backend
```

## Commit Messages

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

**Example:**
```
feat(ai): add streaming response support

Implement server-sent events for real-time AI responses.
Reduces perceived latency by 40%.

Closes #123
```

## PR Checklist

- [ ] Tests pass (`pnpm test`)
- [ ] Code is linted (`pnpm check`)
- [ ] Types are correct (`pnpm typecheck`)
- [ ] Documentation is updated
- [ ] No breaking changes

---

**Questions?** Open an [issue](https://github.com/ashokaurovindomohanty-hub/lumina-hr/issues) or [discussion](https://github.com/ashokaurovindomohanty-hub/lumina-hr/discussions).