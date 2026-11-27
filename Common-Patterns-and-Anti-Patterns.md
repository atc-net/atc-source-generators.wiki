# Common Patterns and Anti-Patterns

This guide covers recommended patterns and common mistakes when using Atc.SourceGenerators.

---

## Dependency Registration

### ✅ DO: Use `As` parameter for explicit interface registration

```csharp
[Registration(Lifetime.Scoped, As = typeof(IOrderService))]
public class OrderService : IOrderService, IDisposable { }
```

Without `As`, the generator auto-detects all non-System/Microsoft interfaces, which would register both `IOrderService` and `IDisposable`.

### ❌ DON'T: Register hosted services with non-Singleton lifetime

```csharp
// ❌ WRONG — generates ATCDIR004 error
[Registration(Lifetime.Scoped)]
public class MyBackgroundJob : BackgroundService { }

// ✅ CORRECT — Singleton is required (and is the default)
[Registration]
public class MyBackgroundJob : BackgroundService { }
```

### ✅ DO: Use `TryAdd` for library defaults

```csharp
// Library project — provides default implementation
[Registration(As = typeof(ILogger), TryAdd = true)]
public class ConsoleLogger : ILogger { }

// Application project — overrides the default
[Registration(As = typeof(ILogger))]
public class SerilogLogger : ILogger { }
```

`TryAdd` ensures the library's default is only registered if the application hasn't already registered its own implementation.

### ❌ DON'T: Mix `Instance` and `Factory` on the same class

```csharp
// ❌ WRONG — generates ATCDIR009 error
[Registration(As = typeof(IConfig), Instance = nameof(Default), Factory = nameof(Create))]
public class AppConfig : IConfig { }

// ✅ CORRECT — use one or the other
[Registration(As = typeof(IConfig), Instance = nameof(Default))]
public class AppConfig : IConfig
{
    public static readonly AppConfig Default = new();
}
```

### ✅ DO: Use conditional registration for feature flags

```csharp
[Registration(As = typeof(ICache), Condition = "Features:UseRedisCache")]
public class RedisCache : ICache { }

[Registration(As = typeof(ICache), Condition = "!Features:UseRedisCache")]
public class MemoryCache : ICache { }
```

The negation prefix (`!`) lets you pair implementations for boolean feature toggles.

---

## Options Binding

### ✅ DO: Make options classes `partial`

```csharp
// ❌ WRONG — generates ATCOPT001 error
[OptionsBinding("Database")]
public class DatabaseOptions { }

// ✅ CORRECT
[OptionsBinding("Database")]
public partial class DatabaseOptions { }
```

### ❌ DON'T: Use `OnChange` with non-Monitor lifetime

```csharp
// ❌ WRONG — generates ATCOPT004 error
[OptionsBinding("Features", OnChange = nameof(OnChanged))]
public partial class FeatureOptions { }

// ✅ CORRECT — OnChange requires Monitor lifetime
[OptionsBinding("Features", Lifetime = OptionsLifetime.Monitor, OnChange = nameof(OnChanged))]
public partial class FeatureOptions
{
    internal static void OnChanged(FeatureOptions options, string? name) { }
}
```

### ❌ DON'T: Call `BuildServiceProvider()` to access options during registration

```csharp
// ❌ ANTI-PATTERN — creates intermediate service provider
var sp = services.BuildServiceProvider();
var dbOptions = sp.GetRequiredService<IOptions<DatabaseOptions>>().Value;

// ✅ CORRECT — use generated early access methods
var dbOptions = services.GetOrAddDatabaseOptionsFromDomain(configuration);
if (dbOptions.EnableFeatureX)
{
    services.AddScoped<IFeatureX, FeatureXService>();
}
```

### ✅ DO: Use `ChildSections` for multiple named instances

```csharp
// ❌ VERBOSE — three separate attributes
[OptionsBinding("Email:Primary", Name = "Primary")]
[OptionsBinding("Email:Secondary", Name = "Secondary")]
[OptionsBinding("Email:Fallback", Name = "Fallback")]
public partial class EmailOptions { }

// ✅ BETTER — single attribute with ChildSections
[OptionsBinding("Email", ChildSections = new[] { "Primary", "Secondary", "Fallback" })]
public partial class EmailOptions { }
```

### ❌ DON'T: Use `ErrorOnMissingKeys` without `ValidateOnStart`

```csharp
// ❌ INEFFECTIVE — validation won't run at startup
[OptionsBinding("Database", ErrorOnMissingKeys = true)]
public partial class DatabaseOptions { }

// ✅ CORRECT — fail fast at startup if section is missing
[OptionsBinding("Database", ErrorOnMissingKeys = true, ValidateOnStart = true)]
public partial class DatabaseOptions { }
```

---

## Object Mapping

### ✅ DO: Make source classes `partial`

```csharp
// ❌ WRONG — generates ATCMAP001 error
[MapTo(typeof(UserDto))]
public class User { }

// ✅ CORRECT
[MapTo(typeof(UserDto))]
public partial class User { }
```

### ❌ DON'T: Map to interfaces or enums with `[MapTo]`

```csharp
// ❌ WRONG — generates ATCMAP002 error
[MapTo(typeof(IUserDto))]
public partial class User { }

// ✅ CORRECT — target must be a class, record, or struct
[MapTo(typeof(UserDto))]
public partial class User { }
```

### ✅ DO: Use `[MapIgnore]` for sensitive or internal properties

```csharp
[MapTo(typeof(UserDto))]
public partial class User
{
    public string Name { get; set; } = string.Empty;

    [MapIgnore]
    public string PasswordHash { get; set; } = string.Empty;

    [MapIgnore]
    public string InternalTrackingId { get; set; } = string.Empty;
}
```

### ✅ DO: Use `Bidirectional = true` for round-trip mappings

```csharp
// ❌ VERBOSE — two attributes needed
[MapTo(typeof(PetDto))]
public partial class Pet { }

[MapTo(typeof(Pet))]
public partial class PetDto { }

// ✅ BETTER — single attribute generates both directions
[MapTo(typeof(PetDto), Bidirectional = true)]
public partial class Pet { }
```

### ❌ DON'T: Put `[MapTo]` on 3rd-party types you don't own

```csharp
// ❌ IMPOSSIBLE — can't modify external library code
[MapTo(typeof(MyContact))]
public partial class ThirdParty.Contact { }

// ✅ CORRECT — use configuration-based mapping
[MappingConfiguration]
public static partial class ExternalMappings
{
    public static partial MyContact MapToMyContact(this ThirdParty.Contact source);
}
```

---

## Configuration-Based Mapping

### ✅ DO: Use `static partial class` for mapping configuration

```csharp
// ❌ WRONG — generates ATCMCF001 (not static) and ATCMCF002 (not partial)
[MappingConfiguration]
public class Mappings { }

// ✅ CORRECT
[MappingConfiguration]
public static partial class Mappings { }
```

### ✅ DO: Use extension method syntax (`this` parameter)

```csharp
// ❌ WRONG — generates ATCMCF004 error
public static partial MyTarget Map(ExternalLib.Source source);

// ✅ CORRECT — must be extension method
public static partial MyTarget Map(this ExternalLib.Source source);
```

### ❌ DON'T: Return primitives or void from mapping methods

```csharp
// ❌ WRONG — generates ATCMCF010 error
public static partial int MapToId(this ExternalLib.Source source);
public static partial void Process(this ExternalLib.Source source);

// ✅ CORRECT — return a class, record, or struct
public static partial MyTarget MapToTarget(this ExternalLib.Source source);
```

---

## Enum Mapping

### ✅ DO: Rely on automatic special case detection

The generator automatically maps common enum naming patterns:

| Source Value | Target Value |
|-------------|-------------|
| `None` | `Unknown`, `Default`, `NotSet` |
| `Active` | `Enabled`, `On`, `Running` |
| `Inactive` | `Disabled`, `Off`, `Stopped` |
| `Deleted` | `Removed`, `Archived` |

You don't need manual mapping for these common patterns.

### ❌ DON'T: Map enums to non-enum types

```csharp
// ❌ WRONG — generates ATCENUM001 error
[MapTo(typeof(string))]
public enum Status { Active, Inactive }

// ✅ CORRECT — target must be an enum
[MapTo(typeof(StatusDto))]
public enum Status { Active, Inactive }
```

---

## General Best Practices

### ✅ DO: Suppress CS0436 warnings (0.1.67 and earlier)

Versions after 0.1.67 generate the attributes as `internal` types that other projects don't see, so projects that use the generators can reference each other without warning CS0436. With 0.1.67 or earlier, each project gets a public copy of the attributes and a project that references another one reports CS0436, which is expected and can be suppressed:

```xml
<PropertyGroup>
  <NoWarn>$(NoWarn);CS0436</NoWarn>
</PropertyGroup>
```

### ✅ DO: Use `GenerateDocumentationFile` only on API projects

```xml
<!-- Library projects: disable -->
<GenerateDocumentationFile>false</GenerateDocumentationFile>

<!-- API project only: enable for OpenAPI/Swagger -->
<GenerateDocumentationFile>true</GenerateDocumentationFile>
```

Enabling it on multiple projects causes duplicate XML doc key errors with OpenAPI.

### ✅ DO: Use the `Atc.Mapping` namespace for mapping extensions

```csharp
using Atc.Mapping;

var dto = user.MapToUserDto();
```

All generated mapping extension methods live in the `Atc.Mapping` namespace.

---

## See Also

- [[Working with Dependency Registration]]
- [[Working with Options Binding]]
- [[Working with Object Mapping]]
- [[Configuration-Based Mapping]]
- [[Working with Enum Mapping]]
- [[Diagnostics Reference]]
- [[Troubleshooting]]