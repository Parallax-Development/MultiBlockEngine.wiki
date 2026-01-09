# Core Services (Registro y Consumo)

Esta página documenta cómo **registrar** y **consumir** servicios del core (y servicios públicos) desde addons de MultiBlockEngine.

La API de servicios está centrada en el contrato de [AddonContext.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/core-api/src/main/java/com/darkbladedev/engine/api/addon/AddonContext.java) y se apoya en el registro interno de servicios del engine ([AddonServiceRegistry.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/src/main/java/com/darkbladedev/engine/addon/AddonServiceRegistry.java)) y, opcionalmente, en el gestor de servicios de Bukkit para exposición pública ([AddonManager.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/src/main/java/com/darkbladedev/engine/addon/AddonManager.java)).

## Mapa rápido

- **Consumir servicios del core**: `context.getService(Servicio.class)`.
- **Registrar un servicio para que otros addons lo consuman**: `context.registerService(Servicio.class, impl)`.
- **Exponer un servicio como Bukkit Service** (visible fuera del ecosistema MBE): `context.exposeService(Servicio.class, impl, priority)`.
- **Regla clave**: el **tipo del servicio** (la interfaz) debe existir en `core-api` (si no, falla con `IllegalArgumentException`).

```mermaid
flowchart TD
  A[Addon onLoad/onEnable] --> B{context.getService(X)}
  B -->|provider ENABLED| C[X disponible]
  B -->|provider NO ENABLED o no registrado| D[null]
  A --> E{context.registerService(X, impl)}
  E -->|ya registrado por otro addon| F[IllegalStateException]
  A --> G{context.exposeService(X, impl)}
  G -->|exposición ocurre al final de onEnable| H[Bukkit Services]
  G -->|falla| I[Addon falla en ENABLE]
```

---

# 1) Proceso de registro

## 1.1 Requisitos previos y dependencias

### Requisito: el tipo del servicio debe vivir en `core-api`

MultiBlockEngine valida que `serviceType.getClassLoader()` sea el mismo classloader que `core-api`.

- Validación (registro/resolución): [AddonServiceRegistry.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/src/main/java/com/darkbladedev/engine/addon/AddonServiceRegistry.java#L93-L117)
- Contexto: [AddonContext.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/core-api/src/main/java/com/darkbladedev/engine/api/addon/AddonContext.java#L1-L46)

Implicación práctica:

- Puedes registrar/consumir **solo** interfaces que estén en el API del engine.
- Si necesitas un “servicio nuevo” entre addons, esa interfaz debe añadirse al módulo `core-api` y publicarse con el engine.

### Dependencias típicas del addon

- `compileOnly` de Paper/Paperweight (para Bukkit/Paper API).
- `compileOnly` del `core-api.jar` del engine (para `AddonContext`, contratos, y tipos de servicios).

Ejemplo real (del addon MBE-Storage): [addons/MBE-Storage/build.gradle](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/addons/MBE-Storage/build.gradle)

## 1.2 Registrar un nuevo servicio (registro interno del engine)

Uso: cuando quieres que **otros addons** (cargados por MBE) resuelvan tu implementación con `getService`.

API:

- `context.registerService(Class<T> serviceType, T service)`
  - Definición: [AddonContext.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/core-api/src/main/java/com/darkbladedev/engine/api/addon/AddonContext.java#L14-L26)
  - Implementación: [SimpleAddonContext.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/src/main/java/com/darkbladedev/engine/addon/SimpleAddonContext.java#L70-L85)

Reglas:

- Un `serviceType` solo puede tener **un provider**.
- Si otro addon ya registró ese tipo, se lanza `IllegalStateException`.
  - Implementado en: [AddonServiceRegistry.register](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/src/main/java/com/darkbladedev/engine/addon/AddonServiceRegistry.java#L29-L52)

Ejemplo (caso común: registrar un servicio propio ya existente en core-api):

```java
import com.darkbladedev.engine.api.addon.AddonContext;
import com.darkbladedev.engine.api.addon.AddonException;
import com.darkbladedev.engine.api.addon.MultiblockAddon;
import com.darkbladedev.engine.api.storage.StorageRegistry;

public final class MyAddon implements MultiblockAddon {
    @Override
    public void onLoad(AddonContext context) throws AddonException {
        StorageRegistry registry = context.getService(StorageRegistry.class);
        if (registry == null) {
            context.getLogger().warn("StorageRegistry no disponible; omitido");
            return;
        }

        context.registerService(StorageRegistry.class, registry);
    }
}
```

Notas:

- En este ejemplo el registro es redundante (ya existe un `StorageRegistry` del core). Se incluye para ilustrar la API.
- El caso real suele ser registrar un **servicio que el core ya define** pero cuya implementación quieres proveer tú.

## 1.3 Exponer un servicio como “public service” (Bukkit Services)

Uso: cuando quieres que plugins externos (no necesariamente addons) lo consuman vía `Bukkit.getServicesManager()`.

API:

- `context.exposeService(Class<T> api, T implementation, ServicePriority priority)`
  - Definición: [AddonContext.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/core-api/src/main/java/com/darkbladedev/engine/api/addon/AddonContext.java#L22-L31)
  - Encolado: [SimpleAddonContext.exposeService](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/src/main/java/com/darkbladedev/engine/addon/SimpleAddonContext.java#L82-L85)
  - Ejecución real (al final de `onEnable` del addon): [AddonManager.enableAddons](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/src/main/java/com/darkbladedev/engine/addon/AddonManager.java#L954-L1006)

Detalles importantes:

- La exposición ocurre **después** de que tu `onEnable()` termina, durante el proceso de enable del engine.
- Si falla la exposición, el addon se marca como fallido en ENABLE.

Ejemplo:

```java
import com.darkbladedev.engine.api.addon.AddonContext;
import com.darkbladedev.engine.api.addon.AddonException;
import com.darkbladedev.engine.api.addon.MultiblockAddon;
import org.bukkit.plugin.ServicePriority;

public final class MyAddon implements MultiblockAddon {
    @Override
    public void onLoad(AddonContext context) throws AddonException {
        context.exposeService(MyCoreApiService.class, new MyCoreApiServiceImpl(context), ServicePriority.High);
    }
}
```

## 1.4 Configuraciones requeridas y opcionales

Para el sistema de servicios en sí:

- No existe una configuración YAML específica requerida.
- La disponibilidad depende del estado del provider:
  - La resolución bloquea si el addon proveedor no está `ENABLED`.
  - Implementado en: [AddonServiceRegistry.resolveIfEnabled](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/src/main/java/com/darkbladedev/engine/addon/AddonServiceRegistry.java#L54-L91)

---

# 2) Consumo del servicio

## 2.1 Métodos disponibles

### a) Resolver desde el contexto del addon

API:

- `<T> T context.getService(Class<T> serviceType)`
  - Definición: [AddonContext.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/core-api/src/main/java/com/darkbladedev/engine/api/addon/AddonContext.java#L18-L21)
  - Implementación: [SimpleAddonContext.getService](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/src/main/java/com/darkbladedev/engine/addon/SimpleAddonContext.java#L77-L80)

Retorno:

- `T` si existe y el provider está `ENABLED`.
- `null` si no existe o está bloqueado por estado.

### b) Resolver servicios “públicos” desde Bukkit

Si un addon expone un servicio, otro plugin (o addon) puede usar `Bukkit.getServicesManager()` como cualquier servicio Bukkit.

Este flujo se activa mediante [AddonContext.exposeService](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/core-api/src/main/java/com/darkbladedev/engine/api/addon/AddonContext.java#L22-L31) y se implementa en el engine con [BukkitServiceBridge.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/src/main/java/com/darkbladedev/engine/addon/BukkitServiceBridge.java).

## 2.2 Parámetros requeridos y opcionales

### getService

- Requerido: `serviceType`.
- Opcional: ninguno.

### exposeService

- Requerido: `api` (tipo del servicio), `implementation`.
- Opcional: `priority` (por defecto `ServicePriority.Normal`).

## 2.3 Manejo de errores y excepciones

### Errores comunes

- `IllegalArgumentException` al registrar/consultar un tipo de servicio que no pertenece a `core-api`.
  - Mensaje guía: [AddonServiceRegistry.validateCoreApiType](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/src/main/java/com/darkbladedev/engine/addon/AddonServiceRegistry.java#L93-L117)
- `IllegalStateException` al registrar un tipo ya registrado por otro provider.
  - Lógica: [AddonServiceRegistry.register](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/src/main/java/com/darkbladedev/engine/addon/AddonServiceRegistry.java#L29-L52)
- `null` al consumir servicios cuyo provider aún no está `ENABLED`.
  - Lógica: [AddonServiceRegistry.resolveIfEnabled](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/src/main/java/com/darkbladedev/engine/addon/AddonServiceRegistry.java#L54-L91)

### Patrón recomendado de consumo

```java
import com.darkbladedev.engine.api.addon.AddonContext;
import com.darkbladedev.engine.api.addon.AddonException;
import com.darkbladedev.engine.api.addon.MultiblockAddon;
import com.darkbladedev.engine.api.i18n.I18nService;

public final class MyAddon implements MultiblockAddon {
    @Override
    public void onEnable() throws AddonException {
        // si estás dentro de una clase addon, guarda el context en onLoad.
    }

    public void doSomething(AddonContext context) {
        I18nService i18n = context.getService(I18nService.class);
        if (i18n == null) {
            context.getLogger().warn("I18nService no disponible");
            return;
        }

        // usar i18n...
    }
}
```

## 2.4 Buenas prácticas y recomendaciones

- Resuelve servicios en `onEnable()` si dependen de otros addons; `onLoad()` es válido para servicios del core.
- Trata `getService(...)` como “nullable”; evita asumir disponibilidad.
- No registres servicios con tipos fuera de `core-api`.
- Para persistencia: usa `PersistentStorageService` + `persistence.forAddon(context)` y crea dominios/stores por función.
- Evita acoplarte a clases internas del engine (paquete `com.darkbladedev.engine.*` fuera de `core-api`).

---

# 3) Servicios built-in del core

Estos servicios son registrados por el plugin en el arranque (antes de cargar addons) en [MultiBlockEngine.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/src/main/java/com/darkbladedev/engine/MultiBlockEngine.java#L112-L139).

## 3.1 Listado completo

1. `ItemService`
2. `ItemStackBridge`
3. `StorageRegistry`
4. `PersistentStorageService`
5. `LocaleProvider`
6. `I18nService`
7. `WrenchDispatcher`

## 3.2 Detalle por servicio

## ItemService

**Propósito**

- Registro y creación de items del ecosistema MBE (definiciones + datos asociados).

**API**

- Contrato: [ItemService.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/core-api/src/main/java/com/darkbladedev/engine/api/item/ItemService.java)

**Métodos**

- `ItemRegistry registry()`
  - Retorna: registro de definiciones (`ItemDefinition`).
- `ItemFactory factory()`
  - Retorna: factory para crear instancias (`ItemInstance`) a partir de definiciones.

**Ejemplo de uso (registrar un item del addon)**

```java
import com.darkbladedev.engine.api.addon.AddonContext;
import com.darkbladedev.engine.api.item.ItemDefinition;
import com.darkbladedev.engine.api.item.ItemKeys;
import com.darkbladedev.engine.api.item.ItemService;

import java.util.Map;

public final class MyItems {
    public static void register(AddonContext context) {
        ItemService items = context.getService(ItemService.class);
        if (items == null) {
            context.getLogger().warn("ItemService no disponible");
            return;
        }

        ItemDefinition def = new ItemDefinition() {
            private final com.darkbladedev.engine.api.item.ItemKey key = ItemKeys.of("myaddon:my_item", 0);

            @Override
            public com.darkbladedev.engine.api.item.ItemKey key() {
                return key;
            }

            @Override
            public String displayName() {
                return "Mi Item";
            }

            @Override
            public Map<String, Object> properties() {
                return Map.of(
                    "material", "DIAMOND",
                    "unstackable", true
                );
            }
        };

        items.registry().register(def);
    }
}
```

---

## ItemStackBridge

**Propósito**

- Convertir entre `ItemInstance` (modelo MBE) y `ItemStack` (Bukkit) preservando el data model.

**API**

- Contrato: [ItemStackBridge.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/core-api/src/main/java/com/darkbladedev/engine/item/bridge/ItemStackBridge.java)

**Métodos**

- `ItemStack toItemStack(ItemInstance instance)`
  - Entrada: `ItemInstance`.
  - Salida: `ItemStack` con PDC/data aplicado (si corresponde).
- `ItemInstance fromItemStack(ItemStack stack)`
  - Entrada: `ItemStack`.
  - Salida: `ItemInstance` o `null` si no representa un item MBE.

**Ejemplo de uso (leer datos de un item en mano)**

```java
import com.darkbladedev.engine.api.addon.AddonContext;
import com.darkbladedev.engine.api.item.ItemInstance;
import com.darkbladedev.engine.item.bridge.ItemStackBridge;
import org.bukkit.entity.Player;

public final class ItemDebug {
    public static void inspectHand(AddonContext context, Player player) {
        ItemStackBridge bridge = context.getService(ItemStackBridge.class);
        if (bridge == null) return;

        ItemInstance inst = bridge.fromItemStack(player.getInventory().getItemInMainHand());
        if (inst == null) {
            context.getLogger().info("No es un item MBE");
            return;
        }

        context.getLogger().info("Item MBE detectado", com.darkbladedev.engine.api.logging.LogKv.kv("id", inst.definition().key().id().toString()));
    }
}
```

---

## StorageRegistry

**Propósito**

- Registro de factories de `StorageService` por tipo (`"memory"`, etc.) y creación de instancias de storage.

**API**

- Contrato: [StorageRegistry.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/core-api/src/main/java/com/darkbladedev/engine/api/storage/StorageRegistry.java)

**Métodos**

- `void registerFactory(String type, StorageServiceFactory factory)`
  - Entrada: `type` (string), `factory`.
- `StorageService create(String type, StorageDescriptor descriptor)`
  - Entrada: `type`, `descriptor`.
  - Salida: una implementación de `StorageService`.

**Ejemplo (registrar factory de almacenamiento del addon)**

```java
import com.darkbladedev.engine.api.addon.AddonContext;
import com.darkbladedev.engine.api.storage.StorageRegistry;
import com.darkbladedev.engine.api.storage.StorageServiceFactory;

public final class MyStorage {
    public static void register(AddonContext context, StorageServiceFactory factory) {
        StorageRegistry registry = context.getService(StorageRegistry.class);
        if (registry == null) return;

        registry.registerFactory("mytype", factory);
    }
}
```

---

## PersistentStorageService

**Propósito**

- Persistencia duradera (WAL) con namespaces/domains/stores; base para guardar datos de addons y core.

**API**

- Contrato: [PersistentStorageService.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/core-api/src/main/java/com/darkbladedev/engine/api/persistence/PersistentStorageService.java)
- Helper por addon: [AddonStorage.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/core-api/src/main/java/com/darkbladedev/engine/api/persistence/AddonStorage.java)

**Métodos principales**

- `StorageNamespace namespace(String namespace)`
- `StorageMetrics metrics()`
- `StorageRecoveryReport recover()`
- `StorageFlushReport flush()` / `flushAsync()`
- `AddonStorage forAddon(AddonContext context[, Options options])`

**Ejemplo (crear un store namespaced por addon)**

```java
import com.darkbladedev.engine.api.addon.AddonContext;
import com.darkbladedev.engine.api.persistence.AddonStorage;
import com.darkbladedev.engine.api.persistence.PersistentStorageService;
import com.darkbladedev.engine.api.persistence.StorageRecordMeta;
import com.darkbladedev.engine.api.persistence.StorageSchema;
import com.darkbladedev.engine.api.persistence.StorageStore;

import java.nio.charset.StandardCharsets;

public final class MyAddonData {
    public static StorageStore open(AddonContext context) {
        PersistentStorageService persistence = context.getService(PersistentStorageService.class);
        if (persistence == null) return null;

        AddonStorage addonStorage = persistence.forAddon(context);
        StorageSchema schema = new StorageSchema() {
            @Override public int schemaVersion() { return 1; }
            @Override public StorageSchemaMigrator migrator() {
                return (from, to, payload) -> {
                    if (from == to && to == 1) return payload;
                    throw new IllegalStateException("Unsupported migration: " + from + "->" + to);
                };
            }
        };

        return addonStorage.domain("example").store("settings", schema);
    }

    public static void writeHello(AddonContext context) {
        StorageStore store = open(context);
        if (store == null) return;

        store.write(
            "hello",
            "world".getBytes(StandardCharsets.UTF_8),
            StorageRecordMeta.now(context.getAddonId())
        );
    }
}
```

---

## LocaleProvider

**Propósito**

- Resolver `Locale` de un `CommandSender`/jugador para i18n.

**API**

- Contrato: [LocaleProvider.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/core-api/src/main/java/com/darkbladedev/engine/api/i18n/LocaleProvider.java)

**Métodos**

- `Locale localeOf(CommandSender sender)`
- `Locale localeOf(UUID playerId)`
- `Locale fallbackLocale()`

---

## I18nService

**Propósito**

- Resolver mensajes localizados (`MessageKey`) con parámetros.

**API**

- Contrato: [I18nService.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/core-api/src/main/java/com/darkbladedev/engine/api/i18n/I18nService.java)

**Métodos**

- `LocaleProvider localeProvider()`
- `String tr(CommandSender sender, MessageKey key[, params...])`
- `void reload()`

**Ejemplo (mensaje al jugador)**

```java
import com.darkbladedev.engine.api.addon.AddonContext;
import com.darkbladedev.engine.api.i18n.I18nService;
import com.darkbladedev.engine.api.i18n.MessageKey;
import org.bukkit.entity.Player;

public final class Msgs {
    public static void send(AddonContext context, Player player) {
        I18nService i18n = context.getService(I18nService.class);
        if (i18n == null) return;
        player.sendMessage(i18n.tr(player, MessageKey.of("myaddon", "messages.hello")));
    }
}
```

---

## WrenchDispatcher

**Propósito**

- Registrar y ejecutar acciones de “wrench” (interacciones estandarizadas) sobre bloques/entidades que el engine reconoce.

**API**

- Contrato: [WrenchDispatcher.java](https://github.com/DarkBladeDev/MultiBlockEngine/blob/main/core-api/src/main/java/com/darkbladedev/engine/api/wrench/WrenchDispatcher.java)

**Métodos**

- `void registerAction(String key, WrenchInteractable interactable)`
  - Requiere clave namespaced (`<namespace:key>`).
- `WrenchResult dispatch(WrenchContext context)`

**Ejemplo (registrar acción propia de wrench)**

```java
import com.darkbladedev.engine.api.addon.AddonContext;
import com.darkbladedev.engine.api.wrench.WrenchDispatcher;
import com.darkbladedev.engine.api.wrench.WrenchInteractable;

public final class WrenchActions {
    public static void register(AddonContext context) {
        WrenchDispatcher wrench = context.getService(WrenchDispatcher.class);
        if (wrench == null) return;

        wrench.registerAction("myaddon:inspect", (ctx) -> {
            if (ctx.player() != null) {
                ctx.player().sendMessage("inspect!");
            }
            return com.darkbladedev.engine.api.wrench.WrenchResult.SUCCESS;
        });
    }
}
```

