# CLAUDE.md - AI Assistant Guide for animated-system

> **Last Updated**: 2025-12-09
> **Repository**: oldestonion-dev/animated-system
> **Purpose**: Comprehensive guide for AI assistants working with this codebase

---

## Table of Contents

- [Repository Overview](#repository-overview)
- [Codebase Structure](#codebase-structure)
- [Development Workflow](#development-workflow)
- [Key Conventions](#key-conventions)
- [Testing Guidelines](#testing-guidelines)
- [Common Tasks](#common-tasks)
- [Important Notes for AI Assistants](#important-notes-for-ai-assistants)

---

## Repository Overview

### Project Status
This is a new repository. The codebase structure and conventions will be documented here as the project grows.

### Tech Stack
_To be documented as dependencies are added_

### Key Dependencies
_To be documented_

### Architecture Overview
_To be documented as the architecture evolves_

---

## Codebase Structure

### Directory Layout

```
animated-system/
├── .git/                 # Git repository metadata
└── CLAUDE.md            # This file - AI assistant guide
```

_Additional directories will be documented as they are created_

### Key Files and Their Purposes

- **CLAUDE.md**: AI assistant guide for understanding and working with this codebase
- _Additional key files to be documented_

### Module Organization
_To be documented as modules are created_

---

## Development Workflow

### Branch Strategy

**Development Branches**:
- All AI assistant work should be done on branches prefixed with `claude/`
- Branch naming convention: `claude/claude-md-<unique-id>-<session-id>`
- Current development branch: `claude/claude-md-miygxijg208vz5pg-01NQGPCsrtZx5FqrvutJUmEy`

**Branch Operations**:
1. Create feature branch from main (or specified base branch)
2. Make changes and commit with descriptive messages
3. Push to the designated branch
4. Create pull request when ready for review

### Git Commit Guidelines

**Commit Message Format**:
```
<type>: <brief description>

<detailed explanation if needed>
```

**Commit Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks
- `style`: Code style changes (formatting, etc.)

**Best Practices**:
- Write clear, concise commit messages
- Focus on the "why" rather than the "what"
- One logical change per commit
- Reference issue numbers when applicable

### Pull Request Process

1. Ensure all tests pass
2. Update documentation if needed
3. Provide clear PR description with:
   - Summary of changes
   - Testing performed
   - Any breaking changes
   - Related issues

---

## Key Conventions

### Code Style

_To be documented based on chosen language and style guide_

**General Principles**:
- Write self-documenting code with clear variable and function names
- Keep functions focused and single-purpose
- Avoid over-engineering - implement what's needed, not what might be needed
- Only add abstractions when there's clear repeated patterns (not after 1-2 uses)

### Naming Conventions

_To be documented based on project language_

### Error Handling

_To be documented_

### Security Considerations

**Always avoid**:
- Command injection vulnerabilities
- SQL injection (use parameterized queries)
- XSS vulnerabilities (sanitize user input)
- Exposing sensitive data in logs or error messages
- Hardcoding credentials or secrets

**Best practices**:
- Validate input at system boundaries
- Use environment variables for sensitive configuration
- Follow principle of least privilege
- Keep dependencies updated

---

## Testing Guidelines

### Test Structure
_To be documented when test framework is chosen_

### Running Tests
_To be documented_

### Test Coverage Requirements
_To be documented_

### Writing Good Tests
- Test behavior, not implementation
- Use descriptive test names
- Keep tests isolated and independent
- Mock external dependencies appropriately

---

## Common Tasks

### Setting Up Development Environment

```bash
# Clone the repository
git clone <repository-url>
cd animated-system

# Checkout development branch
git checkout claude/claude-md-<unique-id>-<session-id>

# Install dependencies (to be documented)
# <command to install dependencies>
```

### Building the Project
_To be documented_

### Running the Application
_To be documented_

### Debugging
_To be documented_

---

## Important Notes for AI Assistants

### Before Making Changes

1. **Always read files before modifying them**
   - Use Read tool to understand existing code
   - Never propose changes to code you haven't seen
   - Understand the context and existing patterns

2. **Plan complex tasks**
   - Use TodoWrite tool for multi-step tasks
   - Break down large features into smaller, manageable pieces
   - Track progress as you work

3. **Search efficiently**
   - Use Task tool with Explore agent for broad codebase exploration
   - Use Grep for specific pattern searches
   - Use Glob for finding files by name patterns

### While Working

1. **Follow existing patterns**
   - Match the coding style of the file you're editing
   - Use the same naming conventions
   - Follow established architectural patterns

2. **Make minimal changes**
   - Only change what's necessary for the task
   - Don't refactor unrelated code
   - Don't add "nice to have" features unless requested
   - Avoid adding comments to code you didn't change

3. **Test your changes**
   - Run existing tests to ensure nothing breaks
   - Add tests for new functionality
   - Verify changes work as expected

4. **Security first**
   - Review code for common vulnerabilities
   - Validate user input
   - Use secure coding practices
   - Never commit secrets or credentials

### After Making Changes

1. **Review your work**
   - Check for unintended changes
   - Ensure all files are properly saved
   - Verify tests pass

2. **Commit clearly**
   - Write descriptive commit messages
   - Follow the commit message format
   - Group related changes together

3. **Push to the correct branch**
   - Always push to `claude/` prefixed branches
   - Use: `git push -u origin <branch-name>`
   - Verify the branch name matches the session ID

### Tool Usage Best Practices

1. **Use specialized tools**
   - Read/Edit/Write for file operations (not bash cat/sed)
   - Task tool for complex multi-step operations
   - Grep for searching code content
   - Glob for finding files by pattern

2. **Run operations in parallel when possible**
   - Make multiple independent tool calls in one message
   - Only run sequentially when there are dependencies

3. **Communicate clearly**
   - Output text directly to users (don't use echo/comments)
   - Be concise and focused
   - Use markdown for formatting

### Common Pitfalls to Avoid

- ❌ Don't create files unnecessarily - prefer editing existing ones
- ❌ Don't use bash for file reading/editing (use dedicated tools)
- ❌ Don't make changes to code you haven't read
- ❌ Don't add features that weren't requested
- ❌ Don't skip error handling at system boundaries
- ❌ Don't commit without testing
- ❌ Don't push to branches without `claude/` prefix
- ❌ Don't use placeholders in tool calls - wait for actual values

### When to Use Task Tool

Use the Task tool with specialized agents:
- **Explore agent**: For understanding codebase structure, finding where functionality lives
- **claude-code-guide agent**: For questions about Claude Code features or SDK
- **General-purpose agent**: For complex multi-step research or searches

---

## Maintenance

### Updating This Document

This document should be updated when:
- New directories or modules are added
- Build or deployment processes change
- New conventions are established
- New tools or dependencies are introduced
- Architectural decisions are made

### Document History

- **2025-12-09**: Initial creation - Repository setup and foundational guide

---

## Additional Resources

### Documentation
_Links to be added as documentation is created_

### External References
_Links to be added_

### Contact
_Contact information to be added_

---

**Note**: This is a living document. As the codebase evolves, update this file to reflect the current state of the project. Future AI assistants will rely on this information to work effectively with the codebase.
