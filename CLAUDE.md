# Project Conventions

This file contains core conventions and standards for this project. Claude Code automatically reads this file and applies these conventions to all work.

## Code Style & Standards

### General Principles
- Write clear, self-documenting code with intention-revealing names
- Prefer simplicity over cleverness
- Don't add functionality until it's needed (YAGNI)
- Make the code work first, then make it clean, then make it fast
- Delete unused code completely (no commented-out code, no unused variables)

### Naming Conventions
- Use descriptive names that reveal intent (e.g., `getUserById` not `getUser`)
- Functions/methods: verb phrases (`calculateTotal`, `fetchUserData`)
- Variables: noun phrases (`userList`, `totalPrice`)
- Booleans: predicates (`isActive`, `hasPermission`, `canEdit`)
- Constants: UPPER_SNAKE_CASE
- Files: kebab-case for most files, PascalCase for components/classes

### Code Organization
- Keep functions small and focused (one responsibility)
- Maximum function length: ~50 lines (guideline, not hard rule)
- Group related code together
- Put most important/public code at the top
- Dependencies at the top of files

## Comments & Documentation

### When to Comment
- **DO** explain WHY, not WHAT (the code shows what)
- **DO** document complex algorithms or business logic
- **DO** add JSDoc/docstrings for public APIs
- **DON'T** state the obvious
- **DON'T** comment instead of writing clear code

### Documentation Standards
- Update documentation when code changes (keep in sync)
- Include code examples in documentation
- Write for someone unfamiliar with the codebase
- README.md should have: purpose, quick start, common workflows

## Testing

### Test Coverage
- Minimum 80% coverage for business logic
- 100% coverage for critical paths (authentication, payments, security)
- Integration tests for key workflows
- E2E tests for critical user journeys

### Test Structure
- Use AAA pattern: Arrange, Act, Assert
- One assertion concept per test (test one thing)
- Test names should describe the behavior being tested
- Use descriptive test data (not foo/bar/baz)

### What to Test
- Happy paths and edge cases
- Error conditions and boundary values
- Security constraints
- Performance requirements (when critical)

## Security

### Always Validate
- Validate ALL user input at system boundaries
- Sanitize data before display (prevent XSS)
- Use parameterized queries (prevent SQL injection)
- Validate file uploads (type, size, content)

### Authentication & Authorization
- Never trust client-side validation alone
- Check permissions on every protected operation
- Use secure session management
- Implement proper CSRF protection

### Sensitive Data
- Never commit secrets, API keys, or credentials
- Use environment variables for configuration
- Hash passwords with bcrypt or argon2
- Use HTTPS for all data transmission

## Git & Version Control

### Commits
- Write clear, descriptive commit messages
- Use imperative mood ("Add feature" not "Added feature")
- Keep commits focused (one logical change per commit)
- Commit working code (tests should pass)

### Commit Message Format
```
Brief summary (50 chars or less)

More detailed explanation if needed. Wrap at 72 characters.
Explain WHY the change was made, not just WHAT changed.

- Bullet points are fine
- Reference issues: Fixes #123
```

### Branches
- Main branch is always deployable
- Create feature branches for new work
- Delete branches after merging
- Keep branches short-lived (< 1 week)

### Pull Requests
- PRs should be reviewable in < 30 minutes
- Include description of changes and why
- Self-review before requesting review
- Respond to all review comments

## Error Handling

### Principles
- Fail fast and loudly in development
- Graceful degradation in production
- Log errors with context (what happened, when, why)
- Never swallow exceptions silently

### Error Messages
- User-facing: friendly, actionable, no technical jargon
- Developer-facing: detailed, with stack traces and context
- Include correlation IDs for debugging
- Don't expose sensitive information

## Performance

### General Guidelines
- Profile before optimizing (measure, don't guess)
- Optimize the bottleneck, not everything
- Consider readability vs. performance trade-offs
- Document performance-critical code

### Common Issues to Avoid
- N+1 queries in database operations
- Unnecessary re-renders in UI frameworks
- Loading large datasets without pagination
- Synchronous operations blocking main thread

## Dependencies

### Adding Dependencies
- Evaluate necessity (could we write it ourselves simply?)
- Check maintenance status and security
- Consider bundle size impact
- Document why the dependency was added

### Updating Dependencies
- Keep dependencies reasonably up-to-date
- Test thoroughly after updates
- Review changelogs for breaking changes
- Update lockfiles consistently

## Common Mistakes to Avoid

### Code Quality
- Don't repeat yourself (DRY) - extract common logic
- Don't create premature abstractions (wait for 3 uses)
- Don't over-engineer simple solutions
- Don't mix concerns (separation of concerns)

### Testing
- Don't test implementation details
- Don't write brittle tests that break with refactoring
- Don't skip edge cases and error conditions
- Don't use production data in tests

### Git
- Don't commit directly to main
- Don't commit broken code
- Don't rewrite published history
- Don't force push to shared branches

### Security
- Don't trust user input
- Don't roll your own crypto
- Don't log sensitive information
- Don't expose detailed error messages to users

## Code Review Standards

### Before Requesting Review
- Code works and tests pass
- Self-reviewed for obvious issues
- Added/updated tests as needed
- Updated documentation if needed
- No debug code or console.logs left behind

### As a Reviewer
- Be kind and constructive
- Ask questions to understand intent
- Suggest improvements, don't demand perfection
- Approve if it's better than before (progress over perfection)
- Block only for critical issues (security, data loss, major bugs)

## Specific Project Notes

### Project-Specific Patterns
- [Add your project-specific conventions here]
- [Framework-specific patterns]
- [Architecture decisions]
- [Team agreements]

### Known Issues & Workarounds
- [Document any known quirks]
- [Temporary solutions that need fixing]
- [Platform-specific considerations]

---

**Note**: This file should be updated when patterns emerge or when Claude makes repeated mistakes. Keep it current and concise.
