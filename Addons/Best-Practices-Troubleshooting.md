# Additional documentation

## Reusable templates

### `addon.properties` template

```properties
id=your_addon
version=1.0.0
main=com.yourorg.youraddon.YourAddon
api=1
depends=another_addon
```

### Addon template (skeleton)

```java
import com.darkbladedev.engine.api.addon.AddonContext;
import com.darkbladedev.engine.api.addon.AddonException;
import com.darkbladedev.engine.api.addon.MultiblockAddon;

public final class YourAddon implements MultiblockAddon {
  private AddonContext ctx;

  @Override public String getId() { return "your_addon"; }
  @Override public String getVersion() { return "1.0.0"; }

  @Override
  public void onLoad(AddonContext ctx) throws AddonException {
    this.ctx = ctx;
    // Registrations (actions/conditions/matchers)
  }

  @Override
  public void onEnable() throws AddonException {
    // Code-defined multiblocks / listeners
  }

  @Override
  public void onDisable() {
    // Cleanup
  }
}
```

## Best practices

- Register as much as possible in `onLoad` to fail early.
- Use `AddonException` for fatal failures with clear context.
- Keep domain logic out of the core: everything stays inside your addon.
- Avoid uncontrolled async tasks; use `ctx.runTaskAsync` and cancel what applies.
- Do not assume load order unless you declare `depends`.

## Common troubleshooting

### The addon does not load

- Check that `addon.properties` exists inside the jar.
- Ensure `id`, `version`, `main`, and `api`.
- Verify that `main` implements `MultiblockAddon`.

### "Incompatible API version"

- Set `api` in `addon.properties` to `MultiBlockEngine.getApiVersion()`.

### Namespacing errors

- Actions/Conditions must start with `addonId:`.
- Matchers: the prefix must be exactly `addonId`.
- Code-defined multiblocks: `createMultiblock("name")` is recommended.

### The addon fails when an instance is created (capabilities)

- The capability factory returned null or threw an exception.
- Avoid duplicating capabilities by class.
- Design capabilities so they can initialize during restoration (persistence).
