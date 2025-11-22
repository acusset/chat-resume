---
applyTo: "**"
---

# GitHub Copilot Instructions for Commit Messages

## Commit Message Format

Follow the Conventional Commits specification with this structure:

```
<type>(<scope>): <subject>

<body>

<footer>
```

## Commit Types

Use these standardized types:

- **feat**: New feature for the user
- **fix**: Bug fix for the user
- **docs**: Documentation changes
- **style**: Formatting, missing semicolons, etc. (no code change)
- **refactor**: Code restructuring without changing behavior
- **perf**: Performance improvements
- **test**: Adding or updating tests
- **build**: Changes to build system or dependencies
- **ci**: Changes to CI configuration files and scripts
- **chore**: Maintenance tasks, no production code change
- **revert**: Reverting a previous commit

## Rules for Writing Commit Messages

### Subject Line (First Line)

- Keep under 50 characters
- Use imperative mood ("add" not "added" or "adds")
- Don't capitalize the first letter after the colon
- No period at the end
- Be specific and descriptive
- Include scope in parentheses when applicable (e.g., component, file, module)

### Body (Optional but Recommended)

- Separate from subject with a blank line
- Wrap at 72 characters
- Explain WHAT and WHY, not HOW
- Use bullet points for multiple changes
- Reference issue numbers when applicable

### Footer (Optional)

- Reference breaking changes: `BREAKING CHANGE: description`
- Reference issues: `Closes #123`, `Fixes #456`, `Relates to #789`

## Examples

### Good Commit Messages

```
feat(auth): add OAuth2 authentication flow

Implement OAuth2 authentication to support third-party login.
This allows users to sign in with Google and GitHub accounts.

- Add OAuth2 provider configuration
- Create callback handler for auth responses
- Update user model to store provider tokens

Closes #234
```

```
fix(cart): prevent duplicate items from being added

Users were able to add the same item multiple times by rapid clicking.
Added debounce logic to the add-to-cart button handler.

Fixes #567
```

```
docs(readme): update installation instructions

- Add prerequisites section
- Include troubleshooting steps for common errors
- Update Node.js version requirement to 18+
```

### Bad Commit Messages (Avoid These)

```
✗ updated stuff
✗ fix bug
✗ WIP
✗ Fixed the thing that was broken yesterday
✗ feat: Added new feature for users to be able to do something
```

## Breaking Changes

When introducing breaking changes:

```
feat(api)!: change response format for user endpoints

BREAKING CHANGE: User API now returns ISO 8601 dates instead of Unix timestamps.
Clients must update their date parsing logic.

Migration guide available at docs/migrations/v2.md
```

## Multi-File Commits

When committing changes across multiple files:

- Choose the most significant change as the primary type
- Use a broader scope or omit scope
- List changes in the body

```
refactor(components): restructure form components

- Extract validation logic into separate hooks
- Move form field components to dedicated folder
- Update imports across affected files
- Consolidate shared prop types
```

## Scope Guidelines

Use consistent scopes that match your project structure:

- Feature names: `auth`, `checkout`, `dashboard`
- Component names: `button`, `modal`, `navbar`
- Service names: `api`, `database`, `cache`
- File/folder names: `config`, `utils`, `types`

## Additional Tips

1. **Atomic commits**: Each commit should represent one logical change
2. **Present tense**: Use imperative mood as if giving commands
3. **Be specific**: "fix login button alignment" over "fix button"
4. **Test before committing**: Ensure code works and tests pass
5. **Review the diff**: Make sure the commit contains only intended changes

## Quick Reference

| Type     | When to Use                               |
| -------- | ----------------------------------------- |
| feat     | Adding new functionality                  |
| fix      | Fixing a bug                              |
| docs     | README, comments, documentation           |
| style    | Formatting, whitespace, linting           |
| refactor | Code improvements without behavior change |
| perf     | Performance optimization                  |
| test     | Adding or updating tests                  |
| build    | Dependencies, build config                |
| ci       | GitHub Actions, CI/CD                     |
| chore    | Routine tasks, maintenance                |

---

**Remember**: Good commit messages help your team understand the project history and make debugging and code review much easier.
