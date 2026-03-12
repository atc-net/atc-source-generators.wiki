# 🔍 Diagnostics Reference

This page is a comprehensive reference for all diagnostic rules emitted by the **Atc.SourceGenerators** package. Each diagnostic helps you catch configuration errors, misuse, or potential issues **at compile time** rather than at runtime. 🎯

---

## 📊 Quick-Reference Table

| ID | Severity | Category | Title |
|---|---|---|---|
| 💉 **ATCDIR001** | 🔴 Error | DependencyInjection | Service 'As' type must be an interface or abstract class |
| 💉 **ATCDIR002** | 🔴 Error | DependencyInjection | Class does not implement specified interface |
| 💉 **ATCDIR003** | 🟡 Warning | DependencyInjection | Duplicate registration with different lifetimes |
| 💉 **ATCDIR004** | 🔴 Error | DependencyInjection | Hosted services must use Singleton lifetime |
| 💉 **ATCDIR005** | 🔴 Error | DependencyInjection | Factory method not found |
| 💉 **ATCDIR006** | 🔴 Error | DependencyInjection | Factory method has invalid signature |
| 💉 **ATCDIR007** | 🔴 Error | DependencyInjection | Instance member not found |
| 💉 **ATCDIR008** | 🔴 Error | DependencyInjection | Instance member must be static |
| 💉 **ATCDIR009** | 🔴 Error | DependencyInjection | Instance and Factory are mutually exclusive |
| 💉 **ATCDIR010** | 🔴 Error | DependencyInjection | Instance registration requires Singleton lifetime |
| ⚙️ **ATCOPT001** | 🔴 Error | OptionsBinding | Options class must be partial |
| ⚙️ **ATCOPT002** | 🔴 Error | OptionsBinding | Section name cannot be null or empty |
| ⚙️ **ATCOPT003** | 🔴 Error | OptionsBinding | Const section name cannot be null or empty |
| ⚙️ **ATCOPT004** | 🔴 Error | OptionsBinding | OnChange requires Monitor lifetime |
| ⚙️ **ATCOPT005** | 🔴 Error | OptionsBinding | OnChange not supported with named options |
| ⚙️ **ATCOPT006** | 🔴 Error | OptionsBinding | OnChange callback method not found |
| ⚙️ **ATCOPT007** | 🔴 Error | OptionsBinding | OnChange callback has invalid signature |
| ⚙️ **ATCOPT008** | 🔴 Error | OptionsBinding | PostConfigure not supported with named options |
| ⚙️ **ATCOPT009** | 🔴 Error | OptionsBinding | PostConfigure callback method not found |
| ⚙️ **ATCOPT010** | 🔴 Error | OptionsBinding | PostConfigure callback has invalid signature |
| ⚙️ **ATCOPT011** | 🔴 Error | OptionsBinding | ConfigureAll requires multiple named options |
| ⚙️ **ATCOPT012** | 🔴 Error | OptionsBinding | ConfigureAll callback method not found |
| ⚙️ **ATCOPT013** | 🔴 Error | OptionsBinding | ConfigureAll callback has invalid signature |
| ⚙️ **ATCOPT014** | 🔴 Error | OptionsBinding | ChildSections cannot be used with Name |
| ⚙️ **ATCOPT015** | 🔴 Error | OptionsBinding | ChildSections requires at least 2 items |
| ⚙️ **ATCOPT016** | 🔴 Error | OptionsBinding | ChildSections items cannot be null or empty |
| ⚙️ **ATCOPT017** | 🔴 Error | OptionsBinding | Early access not supported with named options |
| ⚙️ **ATCOPT018** | ℹ️ Info | OptionsBinding | Early access uses Singleton lifetime |
| 🗺️ **ATCMAP001** | 🔴 Error | ObjectMapping | Mapping class must be partial |
| 🗺️ **ATCMAP002** | 🔴 Error | ObjectMapping | Target type must be a class or struct |
| 🗺️ **ATCMAP003** | 🔴 Error | ObjectMapping | MapProperty target property not found |
| 🗺️ **ATCMAP004** | 🟡 Warning | ObjectMapping | Required property on target has no mapping |
| 🗺️ **ATCMAP005** | 🟡 Warning | ObjectMapping | Duplicate attribute and configuration mapping |
| 🗺️ **ATCMAP006** | 🟡 Warning | ObjectMapping | Duplicate configuration mapping |
| 🗺️ **ATCMAP007** | 🔴 Error | ObjectMapping | Config source type not found |
| 🗺️ **ATCMAP008** | 🔴 Error | ObjectMapping | Config target type not found |
| 🗺️ **ATCMAP009** | 🔴 Error | ObjectMapping | No accessible constructor on target |
| 🗺️ **ATCMAP010** | 🔴 Error | ObjectMapping | Config target type must be a class or struct |
| 🔄 **ATCENUM001** | 🔴 Error | EnumMapping | Target type must be an enum |
| 🔄 **ATCENUM002** | 🟡 Warning | EnumMapping | Unmapped enum value |
| 🔄 **ATCENUM003** | 🟡 Warning | EnumMapping | Attribute overrides auto-detected enum mapping |
| 🔄 **ATCENUM004** | 🟡 Warning | EnumMapping | Auto-detected enum partial match |
| 🔄 **ATCENUM005** | 🟡 Warning | EnumMapping | Auto-detected enum no match (cast fallback) |
| 🔧 **ATCMCF001** | 🔴 Error | MappingConfiguration | Configuration class must be static |
| 🔧 **ATCMCF002** | 🔴 Error | MappingConfiguration | Configuration class must be partial |
| 🔧 **ATCMCF003** | 🔴 Error | MappingConfiguration | Method must be partial |
| 🔧 **ATCMCF004** | 🔴 Error | MappingConfiguration | Method must be an extension method |
| 🔧 **ATCMCF005** | 🟡 Warning | MappingConfiguration | Ignored property not found on source |
| 🔧 **ATCMCF006** | 🔴 Error | MappingConfiguration | Renamed source property not found |
| 🔧 **ATCMCF007** | 🔴 Error | MappingConfiguration | Renamed target property not found |
| 🔧 **ATCMCF008** | ℹ️ Info | MappingConfiguration | Empty configuration class |
| 🔧 **ATCMCF009** | 🔴 Error | MappingConfiguration | Method has too many parameters |
| 🔧 **ATCMCF010** | 🔴 Error | MappingConfiguration | Method return type invalid |
| 🔧 **ATCMCF011** | 🔴 Error | MappingConfiguration | Map() requires type arguments |
| 🔧 **ATCMCF012** | 🔴 Error | MappingConfiguration | Map() argument must be typeof() |
| 🔧 **ATCMCF013** | 🔴 Error | MappingConfiguration | AddMappings() requires a lambda |
| 🔧 **ATCMCF014** | 🟡 Warning | MappingConfiguration | Type not resolved (sibling generator) |

---

## 💉 Dependency Injection Diagnostics (`ATCDIR`)

These diagnostics are emitted by the **DependencyRegistrationGenerator** when processing `[Registration]` attributes.

---

### 🔴 ATCDIR001 — Service 'As' type must be an interface or abstract class

**Severity:** Error
**Message:** `The type '{0}' specified in As parameter must be an interface or abstract class, but is a {1}`

**Description:**
The `As` parameter on `[Registration]` must reference an interface or abstract class. Concrete class types are not allowed. 🚫

**❌ Incorrect:**
```csharp
[Registration(As = typeof(UserService))] // 💥 UserService is a concrete class!
public class UserService { }
```

**✅ Fix:**
```csharp
[Registration(As = typeof(IUserService))] // ✅ Interface
public class UserService : IUserService { }

// OR use an abstract base class:
[Registration(As = typeof(AuthenticationStateProvider))] // ✅ Abstract class
public class ServerAuthStateProvider : AuthenticationStateProvider { }
```

---

### 🔴 ATCDIR002 — Class does not implement specified interface

**Severity:** Error
**Message:** `Class '{0}' does not implement interface or inherit from abstract class '{1}' specified in As parameter`

**Description:**
The class with `[Registration(As = typeof(IFoo))]` does not actually implement `IFoo` or inherit from it. The type system must be consistent! 🔗

**❌ Incorrect:**
```csharp
[Registration(As = typeof(IOrderService))]
public class UserService : IUserService { } // 💥 Does not implement IOrderService!
```

**✅ Fix:**
```csharp
[Registration(As = typeof(IOrderService))]
public class OrderService : IOrderService { } // ✅ Implements the interface
```

---

### 🟡 ATCDIR003 — Duplicate registration with different lifetimes

**Severity:** Warning
**Message:** `Service '{0}' is registered multiple times with different lifetimes ({1} and {2})`

**Description:**
The same service type is registered more than once with conflicting lifetimes. This can lead to unexpected behavior at runtime. ⚠️

**❌ Problematic:**
```csharp
[Registration(Lifetime.Singleton)]
public class CacheService : ICacheService { }

[Registration(Lifetime.Scoped)] // 🟡 Same interface, different lifetime!
public class AlternativeCacheService : ICacheService { }
```

**✅ Fix:**
Use keyed services or ensure consistent lifetimes:
```csharp
[Registration(Lifetime.Singleton, As = typeof(ICacheService), Key = "memory")]
public class MemoryCacheService : ICacheService { }

[Registration(Lifetime.Singleton, As = typeof(ICacheService), Key = "redis")]
public class RedisCacheService : ICacheService { }
```

---

### 🔴 ATCDIR004 — Hosted services must use Singleton lifetime

**Severity:** Error
**Message:** `Hosted service '{0}' must use Singleton lifetime (or default [Registration]), but is registered with {1} lifetime`

**Description:**
Classes inheriting from `BackgroundService` or implementing `IHostedService` are registered via `AddHostedService<T>()`, which requires Singleton lifetime. 🏃

**❌ Incorrect:**
```csharp
[Registration(Lifetime.Scoped)] // 💥 Hosted services can't be scoped!
public class CleanupService : BackgroundService { }
```

**✅ Fix:**
```csharp
[Registration] // ✅ Default is Singleton
public class CleanupService : BackgroundService { }

// OR explicitly:
[Registration(Lifetime.Singleton)]
public class CleanupService : BackgroundService { }
```

---

### 🔴 ATCDIR005 — Factory method not found

**Severity:** Error
**Message:** `Factory method '{0}' not found in class '{1}'. Factory method must be static and return the service type.`

**Description:**
The `Factory` parameter references a method name that doesn't exist in the class. 🔎

**❌ Incorrect:**
```csharp
[Registration(Factory = nameof(CreateService))] // 💥 Method doesn't exist!
public class EmailService : IEmailService { }
```

**✅ Fix:**
```csharp
[Registration(Factory = nameof(Create))]
public class EmailService : IEmailService
{
    public static IEmailService Create(IServiceProvider sp) // ✅ Method exists
        => new EmailService(sp.GetRequiredService<ILogger<EmailService>>());
}
```

---

### 🔴 ATCDIR006 — Factory method has invalid signature

**Severity:** Error
**Message:** `Factory method '{0}' must be static, accept IServiceProvider as parameter, and return '{1}'`

**Description:**
The factory method was found but has the wrong signature. It must be `static`, accept `IServiceProvider`, and return the service type. 📝

**❌ Incorrect:**
```csharp
[Registration(Factory = nameof(Create))]
public class EmailService : IEmailService
{
    public IEmailService Create() => new EmailService(); // 💥 Not static, no IServiceProvider!
}
```

**✅ Fix:**
```csharp
[Registration(Factory = nameof(Create))]
public class EmailService : IEmailService
{
    public static IEmailService Create(IServiceProvider sp) // ✅ Correct signature
        => new EmailService(sp.GetRequiredService<SmtpConfig>());
}
```

---

### 🔴 ATCDIR007 — Instance member not found

**Severity:** Error
**Message:** `Instance member '{0}' not found in class '{1}'. The member must be a static field, property, or parameterless method.`

**Description:**
The `Instance` parameter references a member that doesn't exist. 🔍

**✅ Fix:** Ensure the referenced member exists as a static field, property, or parameterless method:
```csharp
[Registration(As = typeof(IAppConfig), Instance = nameof(Default))]
public class AppConfig : IAppConfig
{
    public static readonly AppConfig Default = new(); // ✅ Static field
}
```

---

### 🔴 ATCDIR008 — Instance member must be static

**Severity:** Error
**Message:** `Instance member '{0}' must be static`

**Description:**
The instance member exists but is not `static`. Instance members for DI registration must be static so they're available without an object instance. 📌

**❌ Incorrect:**
```csharp
[Registration(Instance = nameof(Default))]
public class AppConfig
{
    public readonly AppConfig Default = new(); // 💥 Not static!
}
```

**✅ Fix:**
```csharp
[Registration(Instance = nameof(Default))]
public class AppConfig
{
    public static readonly AppConfig Default = new(); // ✅ Static
}
```

---

### 🔴 ATCDIR009 — Instance and Factory are mutually exclusive

**Severity:** Error
**Message:** `Cannot use both Instance and Factory parameters on the same service. Use either Instance for pre-created instances or Factory for custom creation logic.`

**Description:**
You cannot specify both `Instance` and `Factory` on the same `[Registration]`. Pick one! 🤔

**❌ Incorrect:**
```csharp
[Registration(Instance = nameof(Default), Factory = nameof(Create))] // 💥 Both!
public class AppConfig { }
```

**✅ Fix:** Choose either `Instance` (pre-created) or `Factory` (custom creation):
```csharp
// Option A: Instance
[Registration(Instance = nameof(Default))]
public class AppConfig
{
    public static readonly AppConfig Default = new();
}

// Option B: Factory
[Registration(Factory = nameof(Create))]
public class AppConfig
{
    public static AppConfig Create(IServiceProvider sp) => new();
}
```

---

### 🔴 ATCDIR010 — Instance registration requires Singleton lifetime

**Severity:** Error
**Message:** `Instance registration can only be used with Singleton lifetime. Current lifetime is '{0}'.`

**Description:**
Instance registrations always add a single pre-created object, which is inherently Singleton. You can't register the same instance as Scoped or Transient. 🔒

**❌ Incorrect:**
```csharp
[Registration(Lifetime.Transient, Instance = nameof(Default))] // 💥 Must be Singleton!
public class AppConfig
{
    public static readonly AppConfig Default = new();
}
```

**✅ Fix:**
```csharp
[Registration(Lifetime.Singleton, Instance = nameof(Default))] // ✅
public class AppConfig
{
    public static readonly AppConfig Default = new();
}
```

---

## ⚙️ Options Binding Diagnostics (`ATCOPT`)

These diagnostics are emitted by the **OptionsBindingGenerator** when processing `[OptionsBinding]` attributes.

---

### 🔴 ATCOPT001 — Options class must be partial

**Severity:** Error
**Message:** `Options class '{0}' must be declared as partial to enable source generation`

**Description:**
The generator needs to augment your class with generated code, so it must be declared `partial`. ✂️

**❌ Incorrect:**
```csharp
[OptionsBinding("Database")]
public class DatabaseOptions { } // 💥 Missing 'partial'!
```

**✅ Fix:**
```csharp
[OptionsBinding("Database")]
public partial class DatabaseOptions { } // ✅
```

---

### 🔴 ATCOPT002 — Section name cannot be null or empty

**Severity:** Error
**Message:** `Section name for options class '{0}' cannot be null or empty`

**Description:**
The configuration section name passed to `[OptionsBinding]` must have a value. The generator uses it to bind `configuration.GetSection("...")`. 📋

**❌ Incorrect:**
```csharp
[OptionsBinding("")] // 💥 Empty section name!
public partial class DatabaseOptions { }
```

**✅ Fix:**
```csharp
[OptionsBinding("Database")] // ✅
public partial class DatabaseOptions { }
```

---

### 🔴 ATCOPT003 — Const section name cannot be null or empty

**Severity:** Error
**Message:** `Options class '{0}' has const field '{1}' but its value is null or empty`

**Description:**
When using auto-inferred section names via `public const string SectionName`, the value must not be empty. 📛

**❌ Incorrect:**
```csharp
[OptionsBinding]
public partial class DatabaseOptions
{
    public const string SectionName = ""; // 💥 Empty!
}
```

**✅ Fix:**
```csharp
[OptionsBinding]
public partial class DatabaseOptions
{
    public const string SectionName = "Database"; // ✅
}
```

---

### 🔴 ATCOPT004 — OnChange requires Monitor lifetime

**Severity:** Error
**Message:** `OnChange callback '{0}' can only be used when Lifetime = OptionsLifetime.Monitor`

**Description:**
The `OnChange` callback relies on `IOptionsMonitor<T>` to detect configuration changes at runtime. You must set `Lifetime = OptionsLifetime.Monitor`. 📡

**❌ Incorrect:**
```csharp
[OptionsBinding("Features", OnChange = nameof(OnChanged))] // 💥 Default is Singleton!
public partial class FeaturesOptions { }
```

**✅ Fix:**
```csharp
[OptionsBinding("Features", Lifetime = OptionsLifetime.Monitor, OnChange = nameof(OnChanged))] // ✅
public partial class FeaturesOptions
{
    internal static void OnChanged(FeaturesOptions options, string? name) { }
}
```

---

### 🔴 ATCOPT005 — OnChange not supported with named options

**Severity:** Error
**Message:** `OnChange callback '{0}' cannot be used with named options (Name = '{1}')`

**Description:**
OnChange callbacks are not compatible with named options (`Name` parameter). Use separate monitoring for named instances. 🏷️

**✅ Fix:** Remove either `OnChange` or `Name`.

---

### 🔴 ATCOPT006 — OnChange callback method not found

**Severity:** Error
**Message:** `OnChange callback method '{0}' not found in class '{1}'`

**Description:**
The method name specified in `OnChange` does not exist in the options class. 🔎

**✅ Fix:** Add the callback method to your class:
```csharp
[OptionsBinding("Features", Lifetime = OptionsLifetime.Monitor, OnChange = nameof(OnChanged))]
public partial class FeaturesOptions
{
    internal static void OnChanged(FeaturesOptions options, string? name) // ✅ Method exists
    {
        Console.WriteLine($"Features changed: {options.EnableNewUI}");
    }
}
```

---

### 🔴 ATCOPT007 — OnChange callback has invalid signature

**Severity:** Error
**Message:** `OnChange callback method '{0}' must have signature: static void {0}({1} options, string? name)`

**Description:**
The OnChange callback must be a static method with two parameters: the options type and a nullable string (the options name). ✍️

**❌ Incorrect:**
```csharp
internal void OnChanged(FeaturesOptions options) { } // 💥 Not static, missing string? param
```

**✅ Fix:**
```csharp
internal static void OnChanged(FeaturesOptions options, string? name) { } // ✅
```

---

### 🔴 ATCOPT008 — PostConfigure not supported with named options

**Severity:** Error
**Message:** `PostConfigure callback '{0}' cannot be used with named options (Name = '{1}')`

**Description:**
`PostConfigure` callbacks run after binding and are not compatible with named options. 🏷️

**✅ Fix:** Remove either `PostConfigure` or `Name`.

---

### 🔴 ATCOPT009 — PostConfigure callback method not found

**Severity:** Error
**Message:** `PostConfigure callback method '{0}' not found in class '{1}'`

**Description:**
The method referenced by `PostConfigure` doesn't exist. 🔎

**✅ Fix:** Add the static callback method:
```csharp
[OptionsBinding("Storage", PostConfigure = nameof(NormalizePaths))]
public partial class StorageOptions
{
    public string BasePath { get; set; } = string.Empty;

    private static void NormalizePaths(StorageOptions options) // ✅
    {
        if (!options.BasePath.EndsWith('/'))
            options.BasePath += '/';
    }
}
```

---

### 🔴 ATCOPT010 — PostConfigure callback has invalid signature

**Severity:** Error
**Message:** `PostConfigure callback method '{0}' must have signature: static void {0}({1} options)`

**Description:**
The PostConfigure callback must be a static method accepting a single parameter of the options type. ✍️

**❌ Incorrect:**
```csharp
internal void NormalizePaths(StorageOptions options, string extra) { } // 💥 Not static, extra param
```

**✅ Fix:**
```csharp
private static void NormalizePaths(StorageOptions options) { } // ✅
```

---

### 🔴 ATCOPT011 — ConfigureAll requires multiple named options

**Severity:** Error
**Message:** `ConfigureAll callback '{0}' can only be used when the class has multiple named instances (Name property specified)`

**Description:**
`ConfigureAll` sets default values for **all** named instances of an options type. It only makes sense when you have multiple named options. 📦

**❌ Incorrect:**
```csharp
[OptionsBinding("Email", ConfigureAll = nameof(SetDefaults))] // 💥 No Name = no named instances!
public partial class EmailOptions { }
```

**✅ Fix:**
```csharp
[OptionsBinding("Email", ChildSections = new[] { "Primary", "Secondary" }, ConfigureAll = nameof(SetDefaults))] // ✅
public partial class EmailOptions
{
    internal static void SetDefaults(EmailOptions options) { }
}
```

---

### 🔴 ATCOPT012 — ConfigureAll callback method not found

**Severity:** Error
**Message:** `ConfigureAll callback method '{0}' not found in class '{1}'`

**Description:**
The method name specified in `ConfigureAll` does not exist in the class. 🔎

**✅ Fix:** Add the static callback method to the options class.

---

### 🔴 ATCOPT013 — ConfigureAll callback has invalid signature

**Severity:** Error
**Message:** `ConfigureAll callback method '{0}' must have signature: static void {0}({1} options)`

**Description:**
The ConfigureAll callback must be a static method accepting a single parameter of the options type. ✍️

**✅ Fix:**
```csharp
internal static void SetDefaults(EmailOptions options) // ✅
{
    options.MaxRetries = 3;
    options.TimeoutSeconds = 30;
}
```

---

### 🔴 ATCOPT014 — ChildSections cannot be used with Name

**Severity:** Error
**Message:** `ChildSections cannot be used with Name property. Use either ChildSections or Name, not both.`

**Description:**
`ChildSections` is a shorthand that auto-generates named instances. You can't combine it with explicit `Name` on the same attribute. 🚫

**❌ Incorrect:**
```csharp
[OptionsBinding("Email", Name = "Primary", ChildSections = new[] { "Primary", "Secondary" })] // 💥
public partial class EmailOptions { }
```

**✅ Fix — Use ChildSections alone:**
```csharp
[OptionsBinding("Email", ChildSections = new[] { "Primary", "Secondary" })] // ✅
public partial class EmailOptions { }
```

**✅ Fix — Or use multiple attributes with Name:**
```csharp
[OptionsBinding("Email:Primary", Name = "Primary")]
[OptionsBinding("Email:Secondary", Name = "Secondary")]
public partial class EmailOptions { }
```

---

### 🔴 ATCOPT015 — ChildSections requires at least 2 items

**Severity:** Error
**Message:** `ChildSections requires at least 2 items. Found {0} item(s).`

**Description:**
`ChildSections` generates multiple named option instances from subsections. It requires at least 2 items to be useful. 📏

**❌ Incorrect:**
```csharp
[OptionsBinding("Email", ChildSections = new[] { "Primary" })] // 💥 Only 1 item!
```

**✅ Fix:**
```csharp
[OptionsBinding("Email", ChildSections = new[] { "Primary", "Secondary" })] // ✅ 2+ items
```

---

### 🔴 ATCOPT016 — ChildSections items cannot be null or empty

**Severity:** Error
**Message:** `ChildSections array contains null or empty value at index {0}`

**Description:**
All items in the `ChildSections` array must be non-null, non-empty strings. 📛

**❌ Incorrect:**
```csharp
[OptionsBinding("Email", ChildSections = new[] { "Primary", "" })] // 💥 Empty string!
```

**✅ Fix:**
```csharp
[OptionsBinding("Email", ChildSections = new[] { "Primary", "Secondary" })] // ✅
```

---

### 🔴 ATCOPT017 — Early access not supported with named options

**Severity:** Error
**Message:** Early access (`Get`/`GetOrAdd` methods) is not supported for options classes that use named instances.

**Description:**
The early access pattern (`GetOrAddXxxOptions`) cannot be used with named options because it binds a single section. Named options have multiple sections. 🏷️

**✅ Fix:** Use standard `IOptionsSnapshot<T>.Get(name)` for named options access.

---

### ℹ️ ATCOPT018 — Early access uses Singleton lifetime

**Severity:** Info
**Message:** Informational diagnostic indicating that early access methods (`Get`/`GetOrAdd`) always produce Singleton-scoped instances.

**Description:**
This is informational only. When using `GetOrAdd` during service registration, the returned options instance is always a Singleton regardless of the configured lifetime. This is expected because options are read at startup. 💡

---

## 🗺️ Object Mapping Diagnostics (`ATCMAP`)

These diagnostics are emitted by the **ObjectMappingGenerator** and **MappingConfigurationGenerator** when processing `[MapTo]` and configuration-based mappings.

---

### 🔴 ATCMAP001 — Mapping class must be partial

**Severity:** Error
**Message:** `Class '{0}' must be declared as partial to enable mapping generation`

**Description:**
Classes with `[MapTo]` must be `partial` so the generator can add extension methods. ✂️

**❌ Incorrect:**
```csharp
[MapTo(typeof(UserDto))]
public class User { } // 💥 Not partial!
```

**✅ Fix:**
```csharp
[MapTo(typeof(UserDto))]
public partial class User { } // ✅
```

---

### 🔴 ATCMAP002 — Target type must be a class or struct

**Severity:** Error
**Message:** `Target type '{0}' must be a class or struct, but is a {1}`

**Description:**
The `[MapTo]` target type must be a class, struct, or record. You can't map to interfaces, enums (use enum mapping for enums), or delegates. 🎯

**❌ Incorrect:**
```csharp
[MapTo(typeof(IUserDto))] // 💥 Interface!
public partial class User { }
```

**✅ Fix:**
```csharp
[MapTo(typeof(UserDto))] // ✅ Concrete class
public partial class User { }
```

---

### 🔴 ATCMAP003 — MapProperty target property not found

**Severity:** Error
**Message:** `Property '{0}' with [MapProperty("{1}")] specifies target property '{1}' which does not exist on target type '{2}'`

**Description:**
The `[MapProperty("TargetName")]` attribute references a property that doesn't exist on the target type. Check for typos! 🔤

**❌ Incorrect:**
```csharp
[MapTo(typeof(UserDto))]
public partial class User
{
    [MapProperty("FullName")] // 💥 UserDto doesn't have 'FullName'!
    public string Name { get; set; }
}
```

**✅ Fix:** Ensure the target property name matches exactly:
```csharp
[MapTo(typeof(UserDto))]
public partial class User
{
    [MapProperty("DisplayName")] // ✅ UserDto has 'DisplayName'
    public string Name { get; set; }
}
```

---

### 🟡 ATCMAP004 — Required property on target has no mapping

**Severity:** Warning
**Message:** `Required property '{0}' on target type '{1}' has no mapping from source type '{2}'`

**Description:**
A `required` property on the target type has no corresponding property on the source. The generated code may fail at runtime. ⚠️

**✅ Fix:** Add the missing property to the source, use `[MapProperty]` to map from a different-named property, or make the target property optional.

---

### 🟡 ATCMAP005 — Duplicate attribute and configuration mapping

**Severity:** Warning
**Message:** `Type '{0}' has both [MapTo(typeof({1}))] attribute and configuration-based mapping. Attribute takes precedence.`

**Description:**
The same type pair has both an attribute-based `[MapTo]` mapping and a configuration-based mapping (via `[MappingConfiguration]`). The attribute-based mapping wins. 🏆

**✅ Fix:** Remove either the `[MapTo]` attribute or the configuration-based mapping to eliminate the ambiguity.

---

### 🟡 ATCMAP006 — Duplicate configuration mapping

**Severity:** Warning
**Message:** `Type pair '{0}' -> '{1}' is configured multiple times. First configuration is used.`

**Description:**
The same source-to-target type pair appears in multiple configuration mapping methods. Only the first one is used. 🔁

**✅ Fix:** Remove the duplicate mapping.

---

### 🔴 ATCMAP007 — Config source type not found

**Severity:** Error
**Message:** Configuration references a source type that cannot be resolved in the compilation.

**✅ Fix:** Ensure the source type is accessible and the correct assembly reference is added.

---

### 🔴 ATCMAP008 — Config target type not found

**Severity:** Error
**Message:** Configuration references a target type that cannot be resolved in the compilation.

**✅ Fix:** Ensure the target type is accessible and the correct assembly reference is added.

---

### 🔴 ATCMAP009 — No accessible constructor on target

**Severity:** Error
**Message:** The target type has no accessible constructor suitable for mapping.

**✅ Fix:** Add a public parameterless constructor or a constructor whose parameters match the source properties.

---

### 🔴 ATCMAP010 — Config target type must be a class or struct

**Severity:** Error
**Message:** `Configuration target type '{0}' must be a class or struct`

**Description:**
Assembly-level `[MapTypes]` target type must be a class, record, or struct. 🎯

**✅ Fix:** Use a concrete type as the target.

---

## 🔄 Enum Mapping Diagnostics (`ATCENUM`)

These diagnostics are emitted by the **EnumMappingGenerator** and the auto-detection logic in **MappingConfigurationGenerator**.

---

### 🔴 ATCENUM001 — Target type must be an enum

**Severity:** Error
**Message:** `Target type '{0}' must be an enum type for enum mapping`

**Description:**
The `[MapTo]` target on an enum must itself be an enum. You can't map an enum to a class. 🔢

**❌ Incorrect:**
```csharp
[MapTo(typeof(StatusDto))] // 💥 StatusDto is a class, not an enum!
public enum Status { Active, Inactive }
```

**✅ Fix:**
```csharp
[MapTo(typeof(StatusDto))] // ✅ StatusDto is an enum
public enum Status { Active, Inactive }

public enum StatusDto { Active, Inactive }
```

---

### 🟡 ATCENUM002 — Unmapped enum value

**Severity:** Warning
**Message:** `Enum value '{0}.{1}' has no matching value in target enum '{2}'`

**Description:**
A source enum value has no corresponding value in the target enum (by name or special case mapping). At runtime, this will throw `ArgumentOutOfRangeException`. ⚠️

**✅ Fix:** Add the missing value to the target enum, or handle it as a special case:
```csharp
// Special case mappings are auto-detected:
// None <-> Unknown, Default, NotSet
// Active <-> Enabled, On, Running
// Inactive <-> Disabled, Off, Stopped
// Deleted <-> Removed, Archived
// Pending <-> InProgress, Processing
// Completed <-> Done, Finished
```

---

### 🟡 ATCENUM003 — Attribute overrides auto-detected enum mapping

**Severity:** Warning
**Message:** An enum has an explicit `[MapTo]` attribute which overrides an auto-detected mapping from the configuration-based generator.

**Description:**
When both attribute-based and auto-detected enum mappings exist for the same pair, the attribute-based `[MapTo]` takes precedence. This is informational. 🏆

**✅ Fix:** If intentional, this warning can be safely ignored. Otherwise, remove the `[MapTo]` from the enum to let auto-detection handle it.

---

### 🟡 ATCENUM004 — Auto-detected enum partial match

**Severity:** Warning
**Message:** `Auto-detected enum mapping '{0}' -> '{1}': {2} of {3} values unmatched: {4}`

**Description:**
During configuration-based mapping, the generator auto-detected that two properties have different enum types and attempted to generate a switch expression. Some values could not be matched. ⚠️

**✅ Fix:** Add missing values to the target enum, or use explicit `[MapTo]` on the enum for full control:
```csharp
[MapTo(typeof(TargetPriority), Bidirectional = true)]
public enum SourcePriority { Low, Medium, High, Critical }
```

---

### 🟡 ATCENUM005 — Auto-detected enum no match (cast fallback)

**Severity:** Warning
**Message:** `Enum types '{0}' and '{1}' have no matching values; falling back to cast`

**Description:**
The generator found properties with different enum types but zero values could be matched by name or special case. It falls back to a simple `(TargetEnum)source.Value` cast. ⚠️

**✅ Fix:** Either rename enum values to match, or add explicit `[MapTo]` attributes for controlled mapping.

---

## 🔧 Mapping Configuration Diagnostics (`ATCMCF`)

These diagnostics are emitted by the **MappingConfigurationGenerator** when processing `[MappingConfiguration]` classes and `[MapTypes]` assembly attributes.

---

### 🔴 ATCMCF001 — Configuration class must be static

**Severity:** Error
**Message:** `Mapping configuration class '{0}' must be declared as static`

**Description:**
Classes decorated with `[MappingConfiguration]` must be `static` since they only contain extension methods. 📐

**❌ Incorrect:**
```csharp
[MappingConfiguration]
public partial class ExternalMappings { } // 💥 Not static!
```

**✅ Fix:**
```csharp
[MappingConfiguration]
public static partial class ExternalMappings { } // ✅
```

---

### 🔴 ATCMCF002 — Configuration class must be partial

**Severity:** Error
**Message:** `Mapping configuration class '{0}' must be declared as partial`

**Description:**
The generator needs to implement the partial methods, so the class must be `partial`. ✂️

**❌ Incorrect:**
```csharp
[MappingConfiguration]
public static class ExternalMappings { } // 💥 Not partial!
```

**✅ Fix:**
```csharp
[MappingConfiguration]
public static partial class ExternalMappings { } // ✅
```

---

### 🔴 ATCMCF003 — Method must be partial

**Severity:** Error
**Message:** Mapping methods inside a `[MappingConfiguration]` class must be declared as `partial`.

**Description:**
The generator implements the method body, so it must be a `partial` method declaration. 📝

**❌ Incorrect:**
```csharp
[MappingConfiguration]
public static partial class Mappings
{
    public static CustomerDto MapToDto(this Contact source) => throw new(); // 💥 Not partial!
}
```

**✅ Fix:**
```csharp
[MappingConfiguration]
public static partial class Mappings
{
    public static partial CustomerDto MapToDto(this Contact source); // ✅
}
```

---

### 🔴 ATCMCF004 — Method must be an extension method

**Severity:** Error
**Message:** `Mapping method '{0}' must be an extension method (first parameter must use 'this')`

**Description:**
Mapping methods must use the `this` keyword on the first parameter to be extension methods. This enables the fluent `source.MapToXxx()` syntax. 🔗

**❌ Incorrect:**
```csharp
public static partial CustomerDto MapToDto(Contact source); // 💥 Missing 'this'!
```

**✅ Fix:**
```csharp
public static partial CustomerDto MapToDto(this Contact source); // ✅
```

---

### 🟡 ATCMCF005 — Ignored property not found on source

**Severity:** Warning
**Message:** `Ignored property '{0}' not found on source type '{1}'`

**Description:**
A `[MapConfigIgnore("PropertyName")]` references a property that doesn't exist on the source type. Likely a typo! 🔤

**✅ Fix:** Check the property name spelling and ensure it exists on the source type.

---

### 🔴 ATCMCF006 — Renamed source property not found

**Severity:** Error
**Message:** `Source property '{0}' specified in MapConfigProperty not found on type '{1}'`

**Description:**
A `[MapConfigProperty("SourceProp", "TargetProp")]` references a source property that doesn't exist. 🔎

**✅ Fix:**
```csharp
[MapConfigProperty("FullName", "DisplayName")] // ✅ Ensure 'FullName' exists on source type
public static partial CustomerDto MapToDto(this Contact source);
```

---

### 🔴 ATCMCF007 — Renamed target property not found

**Severity:** Error
**Message:** `Target property '{0}' specified in MapConfigProperty not found on type '{1}'`

**Description:**
A `[MapConfigProperty("SourceProp", "TargetProp")]` references a target property that doesn't exist. 🔎

**✅ Fix:** Ensure the target property name matches a property on the return type.

---

### ℹ️ ATCMCF008 — Empty configuration class

**Severity:** Info
**Message:** `Mapping configuration class '{0}' has no partial extension methods`

**Description:**
A class with `[MappingConfiguration]` has no partial extension methods to generate. It's effectively a no-op. 💤

**✅ Fix:** Add partial extension methods or remove the attribute:
```csharp
[MappingConfiguration]
public static partial class ExternalMappings
{
    public static partial CustomerDto MapToDto(this Contact source); // ✅ Add methods!
}
```

---

### 🔴 ATCMCF009 — Method has too many parameters

**Severity:** Error
**Message:** Mapping methods must have exactly one parameter (the source type, using `this`).

**Description:**
Configuration-based mapping methods can only have a single extension parameter. Additional parameters are not supported. 📏

**❌ Incorrect:**
```csharp
public static partial CustomerDto MapToDto(this Contact source, bool includeAddress); // 💥
```

**✅ Fix:**
```csharp
public static partial CustomerDto MapToDto(this Contact source); // ✅
```

---

### 🔴 ATCMCF010 — Method return type invalid

**Severity:** Error
**Message:** `Mapping method '{0}' return type must be a class, record, or struct`

**Description:**
The mapping method must return a concrete type (class, record, or struct). It cannot return `void`, an interface, or a primitive. 🎯

**❌ Incorrect:**
```csharp
public static partial void MapToDto(this Contact source); // 💥 void return!
```

**✅ Fix:**
```csharp
public static partial CustomerDto MapToDto(this Contact source); // ✅
```

---

### 🔴 ATCMCF011 — Map() requires type arguments

**Severity:** Error
**Message:** `Map() requires exactly two type arguments (source and target type)`

**Description:**
When using the fluent `Map<TSource, TTarget>()` API in `AddMappings`, you must provide exactly two type arguments. 📐

**✅ Fix:**
```csharp
cfg.Map<Contact, CustomerDto>(); // ✅ Two type arguments
```

---

### 🔴 ATCMCF012 — Map() argument must be typeof()

**Severity:** Error
**Message:** `Map() argument must be a typeof() expression or compile-time constant`

**Description:**
Arguments to `Map()` calls must be compile-time constants or `typeof()` expressions so the generator can resolve them at build time. 🔧

---

### 🔴 ATCMCF013 — AddMappings() requires a lambda

**Severity:** Error
**Message:** `AddMappings() requires a lambda expression argument`

**Description:**
The `AddMappings()` method requires a lambda expression to configure mappings. Other expression types are not supported. 🔧

**✅ Fix:**
```csharp
[MappingConfiguration]
public static partial class Mappings
{
    static void Configure() => MappingConfig.AddMappings(cfg => // ✅ Lambda
    {
        cfg.Map<Contact, CustomerDto>();
    });
}
```

---

### 🟡 ATCMCF014 — Type not resolved (sibling generator)

**Severity:** Warning
**Message:** `Type '{0}' could not be resolved in method '{1}'. If this type is produced by another source generator, note that source generators cannot reference types from sibling generators in the same compilation. Consider moving the type to a referenced project or pre-compiling the other generator's output.`

**Description:**
The mapping method references a type that Roslyn cannot resolve. This typically occurs when the type is produced by another source generator (e.g., `Atc.Rest.Api.SourceGenerator`) running in the same compilation. Roslyn source generators cannot see each other's output.

This can also appear when a type name is misspelled, since both scenarios result in `TypeKind.Error`.

**✅ Fix:**
Move the other generator's output to a **separate Contracts assembly** so the types are available as compiled references. See the [[Troubleshooting]] page section "Using with Atc.Rest.Api.SourceGenerator" for detailed migration steps, or see [[Integration with Atc.Rest.Api.SourceGenerator]] for a complete setup guide.

---

## 🛠️ Suppressing Diagnostics

If you need to suppress a specific diagnostic, you can use standard C# pragma directives or `.editorconfig`:

**Inline suppression:**
```csharp
#pragma warning disable ATCMAP004 // Required property not mapped
[MapTo(typeof(UserDto))]
public partial class User { }
#pragma warning restore ATCMAP004
```

**Via .editorconfig:**
```ini
[*.cs]
dotnet_diagnostic.ATCMAP004.severity = none
```

**Via project file (NoWarn):**
```xml
<PropertyGroup>
  <NoWarn>$(NoWarn);ATCMAP004</NoWarn>
</PropertyGroup>
```

---

## 📚 Related Pages

- 💉 [[Working with Dependency Registration]]
- ⚙️ [[Working with Options Binding]]
- 🗺️ [[Working with Object Mapping]]
- 🔧 [[Configuration-Based Mapping]]
- 🔄 [[Working with Enum Mapping]]
