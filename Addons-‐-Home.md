# Addon Development (MultiBlockEngine)

MultiBlockEngine (MBE) follows an **API-First** and **Contract-Based** model. The core provides the infrastructure, service discovery, and lifecycle management, while addons implement the specific domain logic (energy, wiring, crafting, etc.).

## 🏗️ Architectural Philosophy

Addons should never depend on the `core` module. Instead, they interact with the engine purely through the `api` layer. This ensures:
- **Reflection Safety**: Your addon works across multiple Minecraft versions (1.19.4 - 1.21.1+).
- **Loose Coupling**: You can swap implementations without breaking the engine.
- **Service-Oriented**: Use the `@InjectService` pattern to access engine features.

## 📚 Navigation

1. [**Prerequisites**](Prerequisites) - Build environment and dependencies.
2. [**Project Structure**](Project-Structure) - Recommended module layout.
3. [**Implementation Guide**](Implementation-Guide) - Creating your first `MultiblockAddon`.
4. [**Key Features**](Key-Features) - Capabilities available to addons.
5. [**Testing & Debugging**](Testing-Debugging) - Unit testing and in-game diagnostics.

## 🔗 Core Contracts (API)

- **Main Interface**: [MultiblockAddon.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/api/src/main/java/dev/darkblade/mbe/api/addon/MultiblockAddon.java)
- **Lifecycle Context**: [AddonContext.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/api/src/main/java/dev/darkblade/mbe/api/addon/AddonContext.java)
- **Error Handling**: [AddonException.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/api/src/main/java/dev/darkblade/mbe/api/addon/AddonException.java)
- **Service Access**: [AddonAPI.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/api/src/main/java/dev/darkblade/mbe/api/addon/AddonAPI.java)

## 💉 Service Injection

MBE uses a custom dependency injection system. To use a service in your addon:

```java
public class MyService {
    @InjectService
    private EnergyService energyService;
    
    // ...
}
```

Refer to the [**Service Registry**](Service-Registry) for a list of available services.
