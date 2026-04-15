# MineColonies Addons

![Minecraft 1.21.1](https://img.shields.io/badge/Minecraft-1.21.1-brightgreen.svg)
![Minecraft 1.20.1](https://img.shields.io/badge/Minecraft-1.20.1-red.svg)
![Minecraft 1.19.2](https://img.shields.io/badge/Minecraft-1.19.2-red.svg)

![NeoForge](https://img.shields.io/badge/NeoForge-21.1.224+-blue.svg)
![MineColonies](https://img.shields.io/badge/MineColonies-1.1.1289+-orange.svg)

**An ever-growing collection of enhancements, new features, professions, mechanics, and quality-of-life improvements for MineColonies!**

This addon serves as a comprehensive expansion hub for MineColonies, continuously adding new content to enhance your colony experience. From new worker types and automation systems to building mechanics and colony management tools - this mod brings everything you wish MineColonies had!

---

## 🎁 Current Features

### **Builder Helper** (New Profession)

Tired of watching your Builder constantly running back and forth to the Builder's Hut for materials? This addon introduces a new worker called **Builder Helper** that solves this problem!

---

## ✨ Feature Spotlight: Builder Helper

### 🔨 **Intelligent Construction Assistant**

The Builder Helper works alongside your main Builder, allowing them to focus purely on construction without wasting time fetching materials.

**What the Builder Helper does:**

- **Material Delivery**: Brings necessary materials directly to the Builder at the construction site
- **Automatic Requesting**: Requests needed items from the Warehouse or Courier
- **Smart Communication**: Notifies the Builder when the colony lacks required materials
- **Construction Assistance** _(Level 5+)_: Can actively help with building when configured

### 🎓 **How to Unlock**

1. **Build Builder's Hut level 3** - the helper can only be hired from this level
2. **Research at University level 3** - in the "Technology" tab, complete the "Builder Helper" research
   - You will need:
     - 1x Gold Assistant Hammer
     - 1x Iron Assistant Hammer
     - 1x Diamond Assistant Hammer
     - 1x Resource Scroll
3. **Hire your Helper** - after research, you can hire a helper at the Builder's Hut

### ⚙️ **Operation Modes (Level 5+)**

When your Builder's Hut reaches **level 5**, you can configure how the Helper works:

#### 🚚 **Delivery Mode** _(Default)_

- Focuses only on fetching and delivering materials
- Maximum logistics efficiency
- Builder never needs to stop working

#### 🚚🔨 **Delivery + Builder Mode**

- Delivers materials (priority)
- Helps build when materials are already delivered
- Splits inventory: 60% for Builder's materials, 40% for building
- Greatly accelerates construction!

#### 🔨🔨 **Secondary Builder Mode**

- Functions as an independent second Builder
- Builds in parallel with the main Builder
- Doubles construction speed!

---

## 🎯 Benefits

✅ **Faster Construction** - Builder doesn't waste time fetching materials  
✅ **Less Micromanagement** - Automatic item request system  
✅ **Flexibility** - Configure the helper the way that works best for you  
✅ **Natural Progression** - Unlocks as your colony grows  
✅ **Parallel Construction** - At level 5, can have two builders working together

---

## 🚀 Planned Features

This mod is continuously evolving! Here's what's coming:

- 🔧 **Additional Helper Professions** - Helpers for other worker types
- 📦 **Advanced Logistics** - Enhanced warehouse and courier systems
- 🏗️ **Construction Enhancements** - New building mechanics and tools
- ⚡ **Automation Systems** - Smart automation for colony tasks
- 🎨 **Customization Options** - More control over your colony's appearance
- 📊 **Colony Analytics** - Better insights into your colony's performance
- 🛡️ **Defense Upgrades** - Enhanced guard and defense systems

_And much more! Have suggestions? Open an issue!_

---

## 📋 Requirements

### Required Dependencies

| Mod              | Minimum Version |
| ---------------- | --------------- |
| Minecraft        | 1.21.1          |
| NeoForge         | 21.1.224+       |
| MineColonies     | 1.1.1289+       |
| Structurize      | 1.0.810+        |
| MultiPiston      | 1.2.51+         |
| BlockUI          | 1.0.199+        |
| Domum Ornamentum | 1.0.223+        |

### Recommended Mods (Optional)

- **JEI** (19.19.6.235+) - Recipe viewing
- **JourneyMap** (6.0.0-beta.29+) - Colony mapping
- **Dynamic Trees** (1.5.0-BETA07+) - Dynamic trees

---

## 🚀 Getting Started

### Installation

1. **Install the mod** along with MineColonies and its dependencies
2. **Develop your colony** until you have:
   - Builder's Hut level 3+
   - University level 3+
3. **Research "Builder Helper"** at the University (Technology tab)
4. **Hire the Helper** in the Builder's Hut interface
5. **Configure work mode** (level 5+) according to your preference

**Tip:** Start with Delivery Mode to feel the difference in construction speed, then try other modes when you reach level 5!

---

## 🤝 How It Works

### During Construction

1. The **Builder** starts working on a new construction
2. When they have **less than 40% of required materials**:
   - They ask the **Helper** to fetch more materials
   - The **Helper** requests items from the Warehouse/Courier
   - When receiving at least **30% of the items**, the Helper takes them to the Builder
3. The **Builder** continues working **without leaving the site**!
4. The process repeats until construction is complete

### Smart System

- If the colony doesn't have the materials, the Helper notifies the Builder
- The Builder returns to normal behavior (goes to Builder's Hut to wait)
- When there's **terrain removal** work, the Builder prioritizes it immediately
- Everything works automatically - you just need to ensure the Warehouse has materials!

---

## 🛠️ Development & Contributing

This is an open-source project and contributions are welcome!

**📖 Before contributing, please read our [Contributing Guidelines](.github/CONTRIBUTING.md)**

### For Players

- 🐛 **Report bugs** in the [Issues](../../issues) tab using our bug report template
- 💡 **Suggest features** - what would you like to see in MineColonies?
- ⭐ **Star the repository** if you enjoy the mod!

### For Developers

- 🤝 **Contribute code** - check open issues or propose new features
- 🧪 **Test features** - help ensure quality and compatibility
- 📝 **Follow Conventional Commits** - see our [Conventional Commits Guide](.github/CONVENTIONAL_COMMITS.md)

### Contribution Requirements

All contributions must follow:

- ✅ **[Conventional Commits](https://www.conventionalcommits.org/)** for commit messages
- ✅ Code style guidelines (see [CONTRIBUTING.md](.github/CONTRIBUTING.md))
- ✅ Testing requirements
- ✅ Documentation updates

**Quick Start:**

```bash
# Clone and setup
git clone https://github.com/luan122/MineColonies_Addons.git
cd MineColonies_Addons
git checkout 1.21.1

# Build and test
./gradlew build
./gradlew test
```

---

## 📝 License

This project is licensed under the terms specified in the LICENSE file.

---

## 📞 Support & Community

- **Issues**: Use the [Issues](../../issues) tab to report bugs or suggest features
- **Discussions**: Use the [Discussions](../../discussions) tab for questions and general discussions
- **Contributing**: Read [CONTRIBUTING.md](.github/CONTRIBUTING.md) for guidelines
- **Changelog**: See [CHANGELOG.md](CHANGELOG.md) for version history
- **Wiki**: Check out the wiki for guides and detailed documentation (coming soon!)

---

## 🗺️ Roadmap

### Current Version: v0.1.0 (In Development)

- ✅ Builder Helper profession specification
- 🚧 Core NPC logic implementation
- 🚧 Builder integration
- 📋 Delivery block system
- 📋 Configuration GUI
- 📋 University research integration

<!--
### Future Versions
- **v0.2.0** - Additional helper professions
- **v0.3.0** - Advanced logistics enhancements
- **v0.4.0** - Construction automation features
- **v1.0.0** - Full stable release
-->

---

**Status**: 🚧 In Active Development  
**Minecraft Version**: 1.21.1  
**Modloader**: NeoForge  
**Current Focus**: Builder Helper implementation

---

_This addon is continuously evolving to bring you the best MineColonies experience possible. Stay tuned for more features!_
