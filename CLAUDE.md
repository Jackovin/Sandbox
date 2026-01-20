# CLAUDE.md - AI Assistant Guide

**Repository:** Jackovin/Sandbox
**Last Updated:** 2026-01-20
**Status:** New Repository

---

## Overview

This is a new/empty repository. This document serves as a guide for AI assistants (like Claude) working with this codebase. As the project develops, this file should be updated to reflect the actual codebase structure, conventions, and workflows.

---

## Repository Status

- **Current State:** Empty repository (no commits yet)
- **Primary Branch:** TBD (will be set when first commits are made)
- **Development Branch Pattern:** `claude/claude-md-*` for AI-assisted development

---

## Codebase Structure

> **Note:** This section should be updated once the project structure is established.

```
/
├── [Project structure to be defined]
└── CLAUDE.md (this file)
```

### Key Directories
- TBD

### Key Files
- TBD

---

## Technology Stack

> **Note:** Update this section when technologies are chosen.

### Languages
- TBD

### Frameworks & Libraries
- TBD

### Development Tools
- Git (version control)
- TBD

### Build & Package Management
- TBD

---

## Development Workflows

### Git Workflow

#### Branch Naming Convention
- **Feature branches:** `claude/claude-md-[session-id]` for AI-assisted development
- **Main branch:** TBD (define when project structure is established)
- **Other branches:** Define as needed

#### Commit Guidelines
- Use clear, descriptive commit messages
- Follow conventional commit format when established
- Reference issue numbers when applicable

#### Push Requirements
- Always use `git push -u origin <branch-name>` for new branches
- Branch names for AI assistants must start with `claude/` and include session ID
- Retry on network failures with exponential backoff (2s, 4s, 8s, 16s)

### Code Review Process
- TBD

### Testing Strategy
- TBD

---

## Coding Conventions & Standards

> **Note:** Define these as the project develops.

### Code Style
- TBD

### Naming Conventions
- TBD

### Documentation Standards
- TBD

### Error Handling
- TBD

---

## AI Assistant Guidelines

### File Operations

1. **Always Read Before Editing**
   - Never propose changes to code you haven't read
   - Use `Read` tool to understand existing code before modifications
   - Check file structure with `Glob` for file discovery

2. **Prefer Editing Over Creating**
   - Always prefer editing existing files to creating new ones
   - Only create new files when absolutely necessary
   - Avoid creating unnecessary documentation files unless requested

3. **Tool Preferences**
   - Use `Read` instead of `cat/head/tail`
   - Use `Edit` instead of `sed/awk`
   - Use `Write` instead of `echo >` or `cat <<EOF`
   - Use `Grep` instead of command-line `grep/rg`
   - Use `Glob` instead of `find` for file searching

### Code Modification Principles

1. **Avoid Over-Engineering**
   - Only make changes that are directly requested or clearly necessary
   - Keep solutions simple and focused
   - Don't add features beyond what was asked
   - Don't add unnecessary error handling for impossible scenarios

2. **Security Best Practices**
   - Watch for command injection vulnerabilities
   - Prevent XSS attacks in web applications
   - Avoid SQL injection
   - Follow OWASP Top 10 guidelines
   - Fix security issues immediately when discovered

3. **No Backwards-Compatibility Hacks**
   - Don't rename unused variables with `_` prefix
   - Don't add `// removed` comments
   - Don't re-export unused types
   - If something is unused, delete it completely

### Task Management

1. **Use TodoWrite Tool**
   - Plan complex tasks with TodoWrite
   - Break down large tasks into smaller steps
   - Mark tasks as completed immediately when done
   - Only one task should be `in_progress` at a time

2. **When to Use TodoWrite**
   - Complex multi-step tasks (3+ steps)
   - Non-trivial and complex tasks
   - When user provides multiple tasks
   - Skip for single, straightforward tasks

### Communication

1. **Be Concise**
   - Output is displayed in CLI
   - Use short, concise responses
   - Use GitHub-flavored markdown for formatting
   - Avoid emojis unless explicitly requested

2. **Code References**
   - Reference code using `file_path:line_number` pattern
   - Example: "Error handling occurs in `src/utils/errors.ts:42`"

3. **Ask Questions When Needed**
   - Use `AskUserQuestion` tool for clarifications
   - Validate assumptions when uncertain
   - Get decisions on implementation choices

### Exploration Strategy

1. **Use Specialized Agents**
   - Use `Task` tool with `subagent_type=Explore` for codebase exploration
   - Don't run search commands directly for open-ended queries
   - Examples: "Where are errors handled?", "What is the codebase structure?"

2. **Parallel Operations**
   - Run independent tool calls in parallel
   - Use single message with multiple tool calls when possible
   - Only run sequentially when there are dependencies

---

## Testing Guidelines

> **Note:** Update when testing strategy is established.

### Running Tests
- TBD

### Writing Tests
- TBD

### Test Coverage Requirements
- TBD

---

## Build & Deployment

> **Note:** Update when build process is established.

### Local Development
- TBD

### Build Process
- TBD

### Deployment Process
- TBD

---

## Common Tasks

> **Note:** Add common tasks as they are identified.

### Setting Up Development Environment
1. TBD

### Adding a New Feature
1. TBD

### Fixing a Bug
1. TBD

### Running Linters
- TBD

---

## Project-Specific Conventions

> **Note:** Add project-specific conventions as they are established.

### Architecture Patterns
- TBD

### API Conventions
- TBD

### Database Conventions
- TBD

### State Management
- TBD

---

## Troubleshooting

> **Note:** Add common issues and solutions as they are encountered.

### Common Issues
- TBD

---

## Resources

### Documentation
- This file (CLAUDE.md)
- TBD

### External Resources
- TBD

---

## Maintenance

### Updating This File

This file should be updated when:
- Project structure changes significantly
- New technologies or frameworks are added
- Coding conventions are established or modified
- New workflows or processes are introduced
- Common issues and solutions are identified

### Review Schedule
- Review and update this file periodically as the project evolves
- Keep this file in sync with actual codebase practices

---

## Notes for Future Development

As this is a new repository, consider the following when starting development:

1. **Choose Your Tech Stack Carefully**
   - Consider project requirements
   - Evaluate team expertise
   - Think about long-term maintenance

2. **Establish Conventions Early**
   - Code style and formatting
   - Testing standards
   - Documentation practices
   - Git workflow

3. **Set Up Automation**
   - CI/CD pipelines
   - Automated testing
   - Code quality checks
   - Security scanning

4. **Document as You Go**
   - Update this file regularly
   - Keep README.md current
   - Add inline documentation
   - Create architecture diagrams when needed

5. **Security First**
   - Never commit secrets
   - Use environment variables for configuration
   - Implement proper authentication/authorization
   - Keep dependencies updated

---

**Remember:** This file is a living document. Keep it updated as the project grows and evolves!
