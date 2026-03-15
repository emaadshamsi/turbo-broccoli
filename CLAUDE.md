# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Repository Overview

This is a new, empty repository named **turbo-broccoli**. No source code, dependencies, or configuration have been added yet. This CLAUDE.md establishes conventions for when development begins.

## Development Branch

- Primary working branch: `claude/add-claude-documentation-IhOfg`
- Remote: `http://local_proxy@127.0.0.1:37031/git/emaadshamsi/turbo-broccoli`
- Always develop on the designated feature branch; never push directly to `main` or `master` without explicit approval.

## Git Workflow

1. **Branch naming**: Feature branches should use descriptive names, e.g. `feature/short-description` or `fix/bug-description`.
2. **Commits**: Write clear, present-tense commit messages (e.g. `Add user authentication module`, not `Added` or `Adding`).
3. **Push**: Always use `git push -u origin <branch-name>`.
4. **No force-push**: Never use `--force` or `--force-with-lease` on shared branches without explicit user approval.
5. **No skip hooks**: Never use `--no-verify` unless explicitly asked.

## Code Conventions (to be updated once a stack is chosen)

When a technology stack is established, update this section with:
- Language version and style guide (e.g. ESLint/Prettier for JS/TS, Black/Ruff for Python)
- Naming conventions (files, variables, functions, classes)
- Import ordering rules
- Test file co-location or dedicated test directories

## File and Directory Structure (placeholder)

Once source code is added, document the layout here, for example:
```
src/          # Application source code
tests/        # Test files
docs/         # Documentation
scripts/      # Build and utility scripts
```

## Testing

- Run the full test suite before committing.
- Do not mark tasks complete if tests are failing.
- Update this section with the specific test command once a framework is selected (e.g. `npm test`, `pytest`, `cargo test`).

## Dependencies

- Do not add dependencies without a clear need.
- Prefer well-maintained, minimal packages.
- Update lock files when adding or upgrading dependencies.

## Security

- Never commit secrets, API keys, tokens, or credentials.
- Validate all user input at system boundaries.
- Avoid introducing OWASP Top 10 vulnerabilities (XSS, SQL injection, command injection, etc.).

## AI Assistant Guidelines

- Read files before modifying them.
- Prefer editing existing files over creating new ones.
- Keep changes minimal and focused on the stated task.
- Do not refactor, add comments, or improve code beyond what was explicitly requested.
- Confirm with the user before destructive or irreversible actions (deleting files, force-pushing, dropping data).
- Update this CLAUDE.md whenever significant architectural decisions or conventions are established.
