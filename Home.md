# ⚙️ MultiBlockEngine Wiki

Welcome to the official documentation for **MultiBlockEngine (MBE)**, a high-performance, modular, and service-oriented ecosystem for multi-block structures in Minecraft.

MBE is more than just a structure detector; it's a comprehensive platform where multi-blocks are living entities with state management, custom behaviors, and deep integrations with energy networks, UI systems, and complex wiring topologies.

---

## 🚀 Key Features

*   **Platform-Agnostic API**: Extremely modular architecture with zero direct Bukkit/Spigot dependencies in the API layer, ensuring long-term reflection safety and stability.
*   **Service-Oriented Architecture (SOA)**: Everything from persistence to wiring is an injectable service, built around a robust Dependency Injection (`@InjectService`) system.
*   **Event-Driven Logic**: Powerful ECA (Event-Condition-Action) system defined entirely via declarative YAML configuration.
*   **First-Class Addon Ecosystem**: Built-in support for addons to expose their own services, extend functionality, and communicate with each other without touching the engine's core.
*   **Modern Visual Debugging**: Integrated `PacketEvents` rendering system for cross-version `BlockDisplay` previews and holographic diagnostics.
*   **Reliable Persistence**: Robust state recovery across restarts using SQLite or MySQL.

---

## 📚 Documentation

### 🏁 Introduction
*   [**Getting Started**](Getting-Started) - Installation and your first multiblock.
*   [**Core Concepts**](Core-Concepts) - Understanding Controllers, Patterns, Instances, and Services.
*   [**FAQ & Troubleshooting**](FAQ) - Common questions and mistakes.

### 📝 YAML Configuration (ECA System)
*   [**Anatomy of a Multiblock**](Anatomy) - The basic structure of the YAML file.
*   [**Pattern & Matchers**](Pattern-&-Matchers) - Defining shapes and block rules.
*   [**Actions & Events**](Actions) - Making your structures interactive.

### 🔌 Official Addons
*   [**Wiring & Topology**](Wiring-System) - Multi-topological generic graphs for connecting systems.
*   [**Energy Framework**](Energy-System) - Power your machines with producers, consumers, and storage.
*   [**UI & Panels**](UI-System) - Lightweight, declarative interfaces.
*   [**Blueprints & Visuals**](Blueprints-&-Tooling) - Guided construction and interactive previews via PacketEvents.

### 🛠️ Developer Guide (Java API)
*   [**Architecture Overview**](Architecture-Overview) - The philosophy behind the engine and the Bukkit Purge.
*   [**Addon Lifecycle & Discovery**](Addons-Home) - Build and register your own modules for MBE.
*   [**Service Registry**](Service-Registry) - Documenting available services and SOA usage.
*   [**Platform Bridges**](Platform-Bridges) - How to safely interact with Items and the world using abstract layers.

---

## 💡 Quick Links
*   [**Examples Collection**](Examples) - Copy-paste ready YAML templates and Java snippets.
*   [**Interactive Debugging**](Debugging) - Tools and commands to fix your configurations.

---
*Developed with ❤️ by DarkBladeDev*