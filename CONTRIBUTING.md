# Contributing to Development Knowledge Base

Thank you for your interest in contributing to this knowledge base! 🎉

## 📋 Table of Contents
- [How to Contribute](#how-to-contribute)
- [Adding New Documentation](#adding-new-documentation)
- [Updating Existing Documentation](#updating-existing-documentation)
- [Documentation Standards](#documentation-standards)
- [File Structure](#file-structure)
- [Commit Message Guidelines](#commit-message-guidelines)
- [Suggesting Topics](#suggesting-topics)

---

## How to Contribute

### For External Contributors

1. **Fork the repository**
   ```bash
   # Click "Fork" button on GitHub
   ```

2. **Clone your fork**
   ```bash
   git clone https://github.com/YOUR_USERNAME/dev-knowledge-base.git
   cd dev-knowledge-base
   ```

3. **Create a new branch**
   ```bash
   git checkout -b add-new-topic
   ```

4. **Make your changes**
   - Add or update documentation
   - Follow the [Documentation Standards](#documentation-standards)

5. **Commit your changes**
   ```bash
   git add .
   git commit -m "docs: Add guide for Docker networking"
   ```

6. **Push to your fork**
   ```bash
   git push origin add-new-topic
   ```

7. **Create a Pull Request**
   - Go to the original repository
   - Click "New Pull Request"
   - Select your branch
   - Describe your changes

### For Repository Owner (You!)

1. **Create a new branch** (optional for small changes)
   ```bash
   git checkout -b add-git-guide
   ```

2. **Make changes**

3. **Commit and push**
   ```bash
   git add .
   git commit -m "docs: Add Git basics guide"
   git push origin main
   # or
   git push origin add-git-guide
   ```

---

## Adding New Documentation

### 1. Choose the Right Location

Place your documentation in the appropriate category:

```
docs/
├── android/           # Android development
├── frontend/          # Frontend technologies
│   ├── react/
│   ├── react-native/
│   ├── javascript/
│   ├── css/
│   └── html/
├── backend/           # Backend technologies
│   ├── nodejs/
│   ├── python/
│   └── databases/
├── devops/            # DevOps and infrastructure
│   ├── docker/
│   ├── git/
│   └── ci-cd/
├── tools/             # Development tools
│   ├── vscode/
│   ├── terminal/
│   └── debugging/
└── troubleshooting/   # Problem-solving guides
```

### 2. Create Your Documentation File

**File naming convention:**
- Use lowercase
- Use hyphens for spaces
- Be descriptive but concise
- Examples:
  - ✅ `docker-compose-basics.md`
  - ✅ `javascript-async-await.md`
  - ❌ `doc1.md`
  - ❌ `MyGuide.md`

### 3. Use the Documentation Template

```markdown
# [Topic Name]

> **Quick Summary:** Brief one-line description of what this covers

## Table of Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Main Content Sections](#main-content-sections)
- [Examples](#examples)
- [Troubleshooting](#troubleshooting)
- [Additional Resources](#additional-resources)

---

## Overview

Brief introduction to the topic and why it's useful.

---

## Prerequisites

What the reader should know or have installed before following this guide:
- Prerequisite 1
- Prerequisite 2

---

## [Your Main Sections]

### Step 1: [Action]

Explanation...

```bash
# Code example
command here
```

### Step 2: [Next Action]

Explanation...

---

## Examples

Practical examples showing real-world usage.

---

## Troubleshooting

Common issues and their solutions:

### Issue 1: [Problem Description]

**Solution:**
```bash
# How to fix
```

---

## Additional Resources

- [Official Documentation](link)
- [Related Guides](../category/guide.md)

---

**Last Updated:** [Month Year]
```

### 4. Update README.md

Add your new guide to the README.md Table of Contents:

```markdown
### [Category]
- [Your New Guide](docs/category/your-guide.md) - Brief description
```

### 5. Commit Your Changes

```bash
git add docs/category/your-guide.md README.md
git commit -m "docs: Add guide for [topic]"
git push
```

---

## Updating Existing Documentation

### When to Update

- Found an error or typo
- Information is outdated
- New methods or best practices emerged
- Adding missing information
- Improving clarity

### How to Update

1. **Make your changes** to the documentation file

2. **Update the "Last Updated" date**
   ```markdown
   **Last Updated:** March 2026  ← Update this
   ```

3. **Add to Changelog** (if the doc has one)
   ```markdown
   ## Changelog
   
   ### Version 1.1 (March 2026)
   - Updated Docker commands for version 24
   - Added troubleshooting section for M1 Macs
   ```

4. **Commit with descriptive message**
   ```bash
   git commit -m "docs: Update Docker guide for version 24"
   ```

---

## Documentation Standards

### Writing Style

- ✅ **Clear and concise** - Get to the point
- ✅ **Use examples** - Show, don't just tell
- ✅ **Step-by-step** - Number steps when order matters
- ✅ **Code blocks** - Always use syntax highlighting
- ✅ **Screenshots** - Add when helpful (save in `docs/assets/images/`)
- ❌ **Avoid jargon** - Explain technical terms
- ❌ **Don't assume knowledge** - State prerequisites clearly

### Formatting Guidelines

#### Code Blocks

Always specify the language:

```markdown
```bash
npm install
```
```

Not:
```markdown
```
npm install
```
```

#### Headings

Use proper heading hierarchy:

```markdown
# Main Title (only one per document)

## Major Section

### Subsection

#### Minor Subsection
```

#### Links

Use descriptive link text:

```markdown
✅ See the [ADB Wireless Connection Guide](../android/adb-wireless.md)
❌ See [this guide](../android/adb-wireless.md)
❌ Click [here](../android/adb-wireless.md)
```

#### Lists

Use `-` for unordered lists, numbers for ordered:

```markdown
Unordered:
- Item one
- Item two

Ordered:
1. First step
2. Second step
```

#### Emphasis

```markdown
**Bold** - for important terms, first mentions
*Italic* - for emphasis
`code` - for inline code, commands, file names
```

### Technical Accuracy

- ✅ Test all commands before documenting
- ✅ Verify links work
- ✅ Include version numbers when relevant
- ✅ Note platform differences (Windows/Mac/Linux)
- ✅ Provide expected outputs

### Code Examples

- ✅ Keep examples simple and focused
- ✅ Include comments explaining what code does
- ✅ Show expected output
- ✅ Provide complete, runnable examples

**Example:**

```bash
# Install dependencies
npm install

# Expected output:
# added 234 packages in 12s
```

---

## File Structure

### Documentation Files

```
docs/
├── category/
│   ├── topic-guide.md
│   ├── another-topic.md
│   └── README.md (optional category overview)
```

### Assets

```
docs/
├── assets/
│   ├── images/
│   │   ├── category-name/
│   │   │   ├── screenshot1.png
│   │   │   └── diagram.svg
│   └── files/
│       └── sample-config.json
```

### Code Snippets

```
snippets/
├── javascript/
│   ├── async-patterns.js
│   └── array-methods.js
├── python/
│   ├── decorators.py
│   └── list-comprehensions.py
└── bash/
    ├── common-commands.sh
    └── git-aliases.sh
```

---

## Commit Message Guidelines

Use conventional commit format:

### Format

```
<type>: <description>

[optional body]
```

### Types

- `docs:` - Documentation changes
- `feat:` - New feature or guide
- `fix:` - Bug fix or correction
- `chore:` - Maintenance (updating dependencies, etc.)
- `refactor:` - Restructuring without changing content
- `style:` - Formatting changes

### Examples

```bash
# Good commit messages
git commit -m "docs: Add Docker Compose networking guide"
git commit -m "docs: Update React Native setup for Android 14"
git commit -m "fix: Correct ADB connection command in troubleshooting"
git commit -m "docs: Add troubleshooting section to Git guide"

# Bad commit messages
git commit -m "update"
git commit -m "fixed stuff"
git commit -m "added new file"
```

### Detailed Commits

For significant changes:

```bash
git commit -m "docs: Add comprehensive Python virtual environments guide

- Covers venv, virtualenv, and conda
- Includes Windows/Mac/Linux instructions
- Added troubleshooting for common PATH issues
- Updated README with new guide link"
```

---

## Suggesting Topics

### How to Suggest New Topics

**Option 1: Create an Issue**

1. Go to [Issues](../../issues)
2. Click "New Issue"
3. Use this template:

```markdown
### Topic Suggestion

**Category:** (e.g., DevOps, Frontend, Tools)

**Topic:** (e.g., Kubernetes Basics, CSS Grid)

**Why this would be useful:**
Brief explanation of why this topic should be added

**What should be covered:**
- Main point 1
- Main point 2
- Main point 3

**Additional context:**
Any other relevant information
```

**Option 2: Start a Discussion**

1. Go to [Discussions](../../discussions)
2. Start a new discussion
3. Describe the topic you'd like to see

---

## Quality Checklist

Before submitting, ensure:

- [ ] Documentation is in the correct category
- [ ] File name follows naming convention (lowercase, hyphens)
- [ ] Table of Contents is included (for guides > 3 sections)
- [ ] Code blocks have language specified
- [ ] All commands have been tested
- [ ] Examples are clear and complete
- [ ] Links are working
- [ ] "Last Updated" date is current
- [ ] README.md is updated with new guide link
- [ ] Commit message follows guidelines
- [ ] No spelling/grammar errors

---

## Questions?

If you have questions about contributing:

1. Check existing documentation
2. Search [closed issues](../../issues?q=is%3Aissue+is%3Aclosed)
3. Ask in [Discussions](../../discussions)
4. Open a new issue

---

## Code of Conduct

### Be Respectful

- Be kind and courteous
- Respect different viewpoints
- Accept constructive criticism
- Focus on what's best for the community

### Be Collaborative

- Share knowledge freely
- Help others learn
- Acknowledge contributions
- Give credit where due

---

## Thank You! 

Every contribution, no matter how small, helps make this knowledge base better for everyone!

---

**Last Updated:** February 2026