# Contributing to MineColonies Addons

Thank you for your interest in contributing to MineColonies Addons! This document provides guidelines and instructions for contributing to this project.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Commit Guidelines](#commit-guidelines)
- [Pull Request Process](#pull-request-process)
- [Coding Standards](#coding-standards)
- [Project Structure](#project-structure)

---

## Code of Conduct

This project is dedicated to providing a welcoming and inclusive experience for everyone. Be respectful, constructive, and professional in all interactions.

### Our Standards

- ✅ Use welcoming and inclusive language
- ✅ Be respectful of differing viewpoints and experiences
- ✅ Gracefully accept constructive criticism
- ✅ Focus on what is best for the community
- ✅ Show empathy towards other community members

---

## How Can I Contribute?

### 🐛 Reporting Bugs

1. **Search existing issues** to avoid duplicates
2. Use the **Bug Report** template when creating an issue
3. Provide detailed information:
   - Steps to reproduce
   - Expected vs actual behavior
   - Minecraft/NeoForge/Mod versions
   - Relevant logs or crash reports

### ✨ Suggesting Features

1. **Search existing issues and discussions** to avoid duplicates
2. Use the **Feature Request** template
3. Clearly describe:
   - The problem you're trying to solve
   - Your proposed solution
   - Benefits to the MineColonies experience
   - Implementation ideas (if you have any)

### 🔧 Contributing Code

1. Fork the repository
2. Create a feature branch (`git checkout -b feat/amazing-feature`)
3. Make your changes following our guidelines
4. Write tests for your changes
5. Ensure all tests pass
6. Commit using Conventional Commits format
7. Push to your fork
8. Open a Pull Request

---

## Development Setup

### Prerequisites

- **Java Development Kit (JDK)** 21 or higher
- **IntelliJ IDEA** or **Eclipse** (recommended)
- **Git** for version control
- **Gradle** (included via wrapper)

### Initial Setup

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/MineColonies_Addons.git
cd MineColonies_Addons

# Switch to development branch
git checkout 1.21.1

# Setup the development environment
./gradlew setupDecompWorkspace

# Build the project
./gradlew build

# Run the game (client)
./gradlew runClient

# Run the game (server)
./gradlew runServer
```

### IDE Setup

#### IntelliJ IDEA
1. Import the project as a Gradle project
2. Wait for Gradle to finish importing
3. Use the Gradle tasks to run the game

#### Eclipse
1. Run `./gradlew eclipse`
2. Import the project into Eclipse
3. Use the run configurations to start the game

---

## Commit Guidelines

We follow **[Conventional Commits](https://www.conventionalcommits.org/)** specification for all commit messages.

### Commit Message Format

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### Types

| Type | Description | Example |
|------|-------------|---------|
| `feat` | New feature | `feat(builder-helper): add delivery mode` |
| `fix` | Bug fix | `fix(builder-helper): resolve item duplication bug` |
| `docs` | Documentation changes | `docs: update installation guide` |
| `style` | Code style/formatting | `style: format code with prettier` |
| `refactor` | Code refactoring | `refactor(npc): simplify pathfinding logic` |
| `perf` | Performance improvements | `perf: optimize inventory scanning` |
| `test` | Add/update tests | `test: add builder helper integration tests` |
| `build` | Build system changes | `build: update gradle to 8.5` |
| `ci` | CI/CD changes | `ci: add github actions workflow` |
| `chore` | Other maintenance | `chore: update dependencies` |
| `revert` | Revert previous commit | `revert: revert "feat: add feature X"` |

### Scope (Optional)

Scopes help identify which part of the codebase is affected:

- `builder-helper` - Builder Helper profession features
- `npc` - NPC/AI logic
- `gui` - User interface
- `blocks` - Custom blocks
- `items` - Custom items
- `research` - Research/University integration
- `config` - Configuration system
- `compat` - Mod compatibility
- `lang` - Localization/translations

### Examples

```bash
# Feature addition
git commit -m "feat(builder-helper): add terrain clearing priority logic"

# Bug fix
git commit -m "fix(gui): resolve builder hut configuration not saving"

# Documentation
git commit -m "docs: add builder helper usage guide to README"

# Breaking change
git commit -m "feat(api)!: change builder helper request API

BREAKING CHANGE: BuilderHelperRequestEvent now requires EstablishmentId parameter"

# Multiple changes (use body)
git commit -m "feat(builder-helper): implement delivery block system

- Add custom delivery block with chest-like storage
- Implement access control for builders only
- Add GUI for viewing open requests
- Integrate with construction completion logic"
```

### Commit Best Practices

✅ **DO:**
- Write clear, concise commit messages
- Make atomic commits (one logical change per commit)
- Use present tense ("add feature" not "added feature")
- Use imperative mood ("move cursor to..." not "moves cursor to...")
- Reference issues and PRs where relevant

❌ **DON'T:**
- Commit unrelated changes together
- Use vague messages like "fix bug" or "update code"
- Commit commented-out code or debug statements
- Mix formatting changes with functional changes

---

## Pull Request Process

### Before Submitting

1. **Update your branch** with the latest changes from `main`/`1.21.1`:
   ```bash
   git fetch upstream
   git rebase upstream/1.21.1
   ```

2. **Test thoroughly**:
   - Run all tests: `./gradlew test`
   - Test in-game with minimal mods
   - Test in-game with full dependencies
   - Check for console errors/warnings

3. **Update documentation**:
   - Update README.md if needed
   - Add/update code comments
   - Update CHANGELOG.md

4. **Format your code**:
   - Follow project code style
   - Remove unused imports
   - Clean up console logs

### PR Title Format

Pull Request titles **must** follow Conventional Commits format:

✅ Good:
- `feat(builder-helper): add delivery + builder hybrid mode`
- `fix(npc): resolve pathfinding issues in large colonies`
- `docs: add contribution guidelines and templates`

❌ Bad:
- `Add new feature`
- `Fixed bug`
- `Update`

### PR Description

Use the provided template and fill out all relevant sections:

- **Description**: What does this PR do?
- **Type of Change**: Bug fix, feature, etc.
- **Related Issues**: Link to issues
- **Changes Made**: Detailed list of changes
- **Testing**: How you tested the changes
- **Screenshots/Videos**: Visual demonstration (if applicable)
- **Checklist**: Complete all applicable items

### Review Process

1. **Automated Checks**: CI must pass (builds, tests, linting)
2. **Code Review**: At least one maintainer approval required
3. **Testing**: Changes verified to work as described
4. **Documentation**: All updates reviewed
5. **Merge**: Squash and merge with conventional commit message

### After Merging

- Delete your feature branch
- Update your local repository
- Close related issues if they're fully resolved

---

## Coding Standards

### Java Code Style

- **Indentation**: 4 spaces (no tabs)
- **Line Length**: Maximum 120 characters
- **Naming Conventions**:
  - Classes: `PascalCase`
  - Methods/Variables: `camelCase`
  - Constants: `UPPER_SNAKE_CASE`
  - Packages: `lowercase`

### Code Organization

```java
// 1. Package declaration
package com.minecolonies.addons.builderhelper;

// 2. Imports (organized)
import net.minecraft.world.entity.Entity;
import com.minecolonies.api.colony.IColony;

// 3. Class documentation
/**
 * Handles Builder Helper NPC logic and behavior.
 * 
 * @author YourName
 * @version 1.0
 * @since 0.1.0
 */
public class BuilderHelperEntity extends AbstractNPCEntity {
    
    // 4. Constants
    private static final int INVENTORY_THRESHOLD = 40;
    
    // 5. Fields
    private final IColony colony;
    private BuilderHelperMode mode;
    
    // 6. Constructors
    public BuilderHelperEntity(EntityType<?> type, Level level) {
        super(type, level);
    }
    
    // 7. Public methods
    public void deliverItems(ItemStack items) {
        // Implementation
    }
    
    // 8. Private methods
    private boolean hasEnoughItems() {
        // Implementation
    }
}
```

### Documentation

- Add JavaDoc for all public classes, methods, and fields
- Use inline comments for complex logic
- Keep comments up-to-date with code changes
- Explain **why**, not just **what**

### Error Handling

```java
// ✅ Good
try {
    deliverItems(items);
} catch (InventoryFullException e) {
    LOGGER.warn("Failed to deliver items to builder: {}", e.getMessage());
    notifyBuilderNoSpace();
}

// ❌ Bad
try {
    deliverItems(items);
} catch (Exception e) {
    // Silent failure
}
```

### Performance

- Avoid unnecessary object creation in tight loops
- Use lazy initialization for expensive operations
- Cache frequently accessed values
- Profile before optimizing

---

## Project Structure

```
MineColonies_Addons/
├── .github/                  # GitHub templates and workflows
│   ├── ISSUE_TEMPLATE/      # Issue templates
│   ├── workflows/           # CI/CD workflows
│   ├── CONTRIBUTING.md      # This file
│   └── PULL_REQUEST_TEMPLATE.md
├── src/
│   ├── main/
│   │   ├── java/           # Java source code
│   │   │   └── com/minecolonies/addons/
│   │   └── resources/      # Resources (assets, data)
│   │       ├── assets/     # Client-side resources
│   │       └── data/       # Server-side resources
│   └── test/               # Test code
├── gradle/                 # Gradle wrapper
├── .gitignore
├── .gitattributes
├── build.gradle            # Build configuration
├── gradle.properties       # Gradle properties
├── settings.gradle         # Gradle settings
├── LICENSE
└── README.md
```

---

## Testing

### Writing Tests

```java
@Test
public void testBuilderHelperDelivery() {
    // Arrange
    BuilderHelperEntity helper = createTestHelper();
    BuilderEntity builder = createTestBuilder();
    ItemStack items = new ItemStack(Items.STONE, 64);
    
    // Act
    helper.deliverItems(builder, items);
    
    // Assert
    assertEquals(64, builder.getInventory().countItem(Items.STONE));
}
```

### Running Tests

```bash
# Run all tests
./gradlew test

# Run specific test class
./gradlew test --tests BuilderHelperTest

# Run with coverage
./gradlew test jacocoTestReport
```

---

## Getting Help

- 💬 **Discussions**: For questions and ideas
- 📖 **Documentation**: Check the Wiki and specification docs
- 🐛 **Issues**: Report bugs or request features
- 📧 **Contact**: Reach out to maintainers

---

## Recognition

Contributors will be recognized in:
- CONTRIBUTORS.md file
- Release notes
- Special thanks in documentation

---

## License

By contributing to MineColonies Addons, you agree that your contributions will be licensed under the same license as the project (see LICENSE file).

---

**Thank you for contributing to MineColonies Addons! 🎉**

Your contributions help make MineColonies better for everyone!
