# Addon Development (MultiBlockEngine)

This section documents how to build addons for **MultiBlockEngine** following a contract-based model: the core exposes interfaces and extension points; the addon implements domain logic (energy, machines, networks, automation, etc.) without modifying the engine.

## Navigation

1. [Prerequisites](Prerequisites.md)
2. [Project structure](Project-Structure.md)
3. [Step-by-step implementation guide](Implementation-Guide.md)
4. [Key features](Key-Features.md)
5. [Testing and debugging](Testing-Debugging.md)
6. [Packaging and distribution](Packaging-Distribution.md)
7. [Templates, examples, and troubleshooting](Best-Practices-Troubleshooting.md)

## Engine contracts

- Addon interface: [MultiblockAddon.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/src/main/java/com/darkbladedev/engine/api/addon/MultiblockAddon.java)
- Controlled context: [AddonContext.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/src/main/java/com/darkbladedev/engine/api/addon/AddonContext.java)
- Errors: [AddonException.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/src/main/java/com/darkbladedev/engine/api/addon/AddonException.java)
- Loader/lifecycle: [AddonManager.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/src/main/java/com/darkbladedev/engine/addon/AddonManager.java)
