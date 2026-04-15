# Conventional Commits Quick Reference

This is a quick reference guide for using Conventional Commits in MineColonies Addons.

## Basic Format

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

---

## Commit Types

### Primary Types

| Type | Purpose | Semver Impact | Example |
|------|---------|---------------|---------|
| `feat` | New feature | Minor | `feat(builder-helper): add delivery mode configuration` |
| `fix` | Bug fix | Patch | `fix(npc): resolve pathfinding crash` |
| `docs` | Documentation | None | `docs: update README with installation steps` |
| `style` | Code style/formatting | None | `style: format code according to style guide` |
| `refactor` | Code refactoring | None | `refactor(ai): simplify decision tree logic` |
| `perf` | Performance improvement | Patch | `perf(inventory): optimize item counting algorithm` |
| `test` | Tests | None | `test: add builder helper integration tests` |
| `build` | Build system | None | `build: upgrade gradle to 8.5` |
| `ci` | CI/CD | None | `ci: add automated testing workflow` |
| `chore` | Maintenance | None | `chore: update dependencies` |
| `revert` | Revert commit | Special | `revert: revert "feat: add feature X"` |

---

## Scopes

Common scopes used in this project:

- `builder-helper` - Builder Helper profession
- `npc` - NPC AI and behavior
- `gui` - User interfaces
- `blocks` - Custom blocks
- `items` - Custom items
- `research` - Research/University
- `config` - Configuration
- `api` - Public API
- `compat` - Mod compatibility
- `lang` - Localization

---

## Examples

### Simple Feature

```bash
git commit -m "feat(builder-helper): add delivery mode"
```

### Bug Fix with Details

```bash
git commit -m "fix(npc): prevent inventory overflow crash

When Builder Helper's inventory was full and received more items,
the game would crash. Added inventory space check before accepting items.

Fixes #42"
```

### Breaking Change

```bash
git commit -m "feat(api)!: change builder request API

BREAKING CHANGE: BuilderRequestEvent now requires BuilderId parameter.
Migration: Update all BuilderRequestEvent calls to include builder.getId()

Before:
  new BuilderRequestEvent(items)

After:
  new BuilderRequestEvent(builder.getId(), items)"
```

### Multiple Related Changes

```bash
git commit -m "feat(gui): implement builder hut configuration screen

- Add configuration GUI for builder helper modes
- Implement mode switching (Delivery/Hybrid/Secondary)
- Add visual indicators for current mode
- Include tooltips for each mode explaining behavior
- Save configuration to NBT data

Closes #15"
```

### Performance Improvement

```bash
git commit -m "perf(pathfinding): cache frequently accessed paths

Reduced pathfinding calculations by 40% by caching common routes
between Builder's Hut and construction sites.

Benchmark results:
- Before: ~12ms per pathfinding request
- After: ~7ms per pathfinding request"
```

### Documentation

```bash
git commit -m "docs(builder-helper): add usage guide

Added comprehensive guide covering:
- How to unlock Builder Helper
- Configuration options explained
- Best practices for each mode
- Troubleshooting common issues"
```

### Refactoring

```bash
git commit -m "refactor(builder-helper): extract delivery logic to service

Moved item delivery logic from BuilderHelperEntity to
BuilderHelperDeliveryService for better separation of concerns
and easier testing.

No functional changes."
```

### Revert

```bash
git commit -m 'revert: revert "feat(builder-helper): add auto-crafting"

This reverts commit abc123def456.

Reason: Auto-crafting caused duplication bugs with certain items.
Will be re-implemented with proper checks in next version.'
```

---

## Body Guidelines

### When to Use a Body

Use a body when you need to:
- Explain **why** the change was made
- Provide context or background
- List multiple related changes
- Include benchmark/performance data
- Explain migration steps for breaking changes

### Body Format

- Separate from subject with a blank line
- Wrap at 72 characters
- Use bullet points for lists
- Be descriptive but concise

---

## Footer Guidelines

### Common Footers

```bash
# Link to issue
Fixes #123
Closes #456
Resolves #789

# Reference related issues
Related to #100
See also #200

# Breaking changes
BREAKING CHANGE: describe the breaking change and migration path

# Reviewed by
Reviewed-by: Name <email@example.com>

# Co-authors
Co-authored-by: Name <name@example.com>
```

### Multiple Footers

```bash
git commit -m "feat(api): add new builder helper API

Provides public API for other mods to interact with Builder Helper.

Fixes #50
Related to #45
Co-authored-by: John Doe <john@example.com>
BREAKING CHANGE: Old BuilderHelperAPI class removed, use new API package"
```

---

## Branch Naming

While not part of Conventional Commits, use consistent branch names:

```bash
feat/builder-helper-delivery-mode
fix/inventory-duplication-bug
docs/update-installation-guide
refactor/simplify-ai-logic
perf/optimize-pathfinding
test/add-integration-tests
```

---

## Pull Request Titles

PR titles **must** follow the same format:

✅ **Good:**
```
feat(builder-helper): implement hybrid delivery + builder mode
fix(gui): resolve configuration not saving
docs: add contribution guidelines
```

❌ **Bad:**
```
Add new feature
Fix bug
Update docs
```

---

## Commit Message Validation

We recommend using commit message validation tools:

### Git Hooks (Commitlint)

```bash
# Install commitlint
npm install --save-dev @commitlint/cli @commitlint/config-conventional

# Install husky for git hooks
npm install --save-dev husky
npx husky install
npx husky add .husky/commit-msg 'npx --no -- commitlint --edit "$1"'
```

### Manual Validation

Before committing, ask yourself:

1. ✅ Does it follow the format `type(scope): description`?
2. ✅ Is the type correct (feat, fix, docs, etc.)?
3. ✅ Is the scope relevant and lowercase?
4. ✅ Is the description in imperative mood and lowercase?
5. ✅ Is it under 72 characters for the subject?
6. ✅ Does it clearly describe what changed?
7. ✅ If breaking change, is there a `BREAKING CHANGE:` footer?

---

## Tips

### DO ✅

- Keep subject line under 72 characters
- Use imperative mood ("add" not "added" or "adds")
- Start description with lowercase
- Don't end description with a period
- Be specific and descriptive
- Reference issues where applicable
- Make atomic commits (one logical change)

### DON'T ❌

- Mix multiple unrelated changes
- Use vague descriptions ("fix bug", "update code")
- Commit commented-out code
- Include unstaged changes by accident
- Forget to run tests before committing
- Use past tense or present continuous tense

---

## Tools

### Commitizen (Interactive CLI)

```bash
npm install -g commitizen
commitizen init cz-conventional-changelog --save-dev --save-exact

# Use it
git cz
```

### VS Code Extensions

- **Conventional Commits** by vivaxy
- **Git Commit Plugin** by redjue

---

## Resources

- [Conventional Commits Specification](https://www.conventionalcommits.org/)
- [Semantic Versioning](https://semver.org/)
- [Keep a Changelog](https://keepachangelog.com/)
- [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)

---

**Need help?** Check the [CONTRIBUTING.md](.github/CONTRIBUTING.md) or ask in Discussions!
