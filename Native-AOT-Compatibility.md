# 🚀 Native AOT Compatibility

The **ObjectMapping, MappingConfiguration, EnumMapping, AnnotationConstants and DependencyRegistration** generators produce plain, statically typed code that works with .NET Native AOT (Ahead-of-Time compilation) and trimming. 🎉

The **OptionsBinding** generator is the exception: its output calls Microsoft's reflection-based configuration binder, and `ValidateDataAnnotations()` when enabled, so AOT and trimming analysis report warnings for it. The Options Binding section below shows the alternatives.

---

## 🌟 Why Native AOT Matters

Native AOT compiles your .NET application directly to native machine code, delivering:

- ⚡ **Instant startup** — no JIT compilation delay
- 📦 **Smaller deployment size** — no runtime or JIT compiler bundled
- 🔒 **Reduced attack surface** — less runtime infrastructure
- 🧊 **Predictable performance** — no JIT pauses or tiered compilation

However, Native AOT **does not support runtime reflection**, which means traditional approaches like assembly scanning, `Activator.CreateInstance`, `Enum.Parse`, and attribute reflection **will fail**. That's where source generators shine! ✨

---

## 🏗️ How Our Generators Stay AOT-Safe

### 🔑 Core Principle: Everything Happens at Compile Time

All Atc Source Generators run **exclusively during compilation** as part of the Roslyn pipeline. They analyze your code, generate C# source files, and then disappear — **zero runtime footprint**. 🪶

```
┌──────────────────────────────────────────────────┐
│              🕐 COMPILE TIME                     │
│                                                  │
│   Your Code ──→ Source Generators ──→ Generated  │
│                  (Roslyn Pipeline)      Code      │
│                                                  │
│   ✅ Reflection on syntax trees                  │
│   ✅ Semantic model analysis                     │
│   ✅ Full type system access                     │
└──────────────────────────────────────────────────┘
                      │
                      ▼
┌──────────────────────────────────────────────────┐
│              ⚡ RUNTIME                           │
│                                                  │
│   Your Code + Generated Code ──→ Native Binary   │
│                                                  │
│   ❌ No reflection                               │
│   ❌ No assembly scanning                        │
│   ❌ No dynamic dispatch                         │
│   ❌ No Enum.Parse / Activator.CreateInstance    │
└──────────────────────────────────────────────────┘
```

---

## 🔍 Generator-by-Generator AOT Breakdown

### 💉 DependencyRegistration Generator — AOT Safe ✅

Traditional DI registration often relies on **runtime assembly scanning** to discover services:

```csharp
// ❌ NOT AOT-safe — uses reflection-based assembly scanning
services.AddServicesFromAssembly(typeof(Program).Assembly);
```

Our generator produces **direct, concrete service registrations** at compile time:

```csharp
// ✅ AOT-safe — generated code, no reflection!
services.AddSingleton<IUserService, UserService>();
services.AddScoped<IOrderService, OrderService>();
services.AddHostedService<MaintenanceService>();
```

🎯 **Key AOT wins:**
- No `Assembly.GetTypes()` or `Type.GetInterfaces()` at runtime
- Keyed services and factory methods use concrete types
- ⚠️ Decorators are created with `ActivatorUtilities.CreateInstance<TDecorator>(provider, inner)`, which resolves the decorator's constructor at runtime; keep decorator types from being trimmed (for example with `[DynamicallyAccessedMembers]` or by referencing their constructor)
- Transitive registration is resolved at compile time, not runtime

---

### 🗺️ Object Mapping Generator — AOT Safe ✅

Unlike AutoMapper or Mapster (which rely heavily on runtime reflection), our mapping generator produces **direct property assignments**:

```csharp
// ✅ AOT-safe — pure property-to-property assignment
public static UserDto MapToUserDto(this User source)
{
    if (source is null)
        return default!;

    return new UserDto
    {
        Id = source.Id,
        Name = source.Name,
        Status = source.Status.MapToUserStatusDto(),
        Address = source.Address?.MapToAddressDto()!
    };
}
```

🎯 **Key AOT wins:**
- No `PropertyInfo.GetValue()` / `PropertyInfo.SetValue()`
- No expression tree compilation
- No `DynamicMethod` or IL emit
- Constructor mapping uses `new T(...)` directly — no `Activator.CreateInstance`
- Collection mapping uses typed LINQ `.Select()` chains

#### 🔓 UnsafeAccessor for Private Members

When using `IncludePrivateMembers`, the generator leverages .NET 8+'s `[UnsafeAccessor]` attribute instead of reflection:

```csharp
// ✅ AOT-safe — UnsafeAccessor bypasses visibility checks without reflection
[UnsafeAccessor(UnsafeAccessorKind.Method, Name = "set_InternalId")]
static extern void SetInternalId(UserDto target, int value);
```

This provides **zero-overhead access** to private members while remaining fully AOT-compatible! 🏎️

---

### 🔄 Enum Mapping Generator — AOT Safe ✅

Enum conversions are notoriously tricky with AOT because traditional approaches use reflection:

```csharp
// ❌ NOT AOT-safe — uses reflection
var result = (TargetEnum)Enum.Parse(typeof(TargetEnum), source.ToString());

// ❌ NOT AOT-safe — uses dynamic conversion
var result = (TargetEnum)Convert.ChangeType(source, typeof(TargetEnum));
```

Our generator produces **pure switch expressions** — the most AOT-friendly pattern possible:

```csharp
// ✅ AOT-safe — compile-time switch expression, zero reflection!
public static PetStatusDto MapToPetStatusDto(this PetStatusEntity source)
{
    return source switch
    {
        PetStatusEntity.None => PetStatusDto.Unknown,       // 🪄 Special case auto-detected!
        PetStatusEntity.Pending => PetStatusDto.Pending,
        PetStatusEntity.Available => PetStatusDto.Available,
        PetStatusEntity.Adopted => PetStatusDto.Adopted,
        _ => throw new ArgumentOutOfRangeException(nameof(source), source, "Unmapped enum value"),
    };
}
```

🎯 **Key AOT wins:**
- No `Enum.Parse()`, `Enum.GetName()`, or `Enum.GetValues()`
- No string-based lookup at runtime
- Special case detection (None↔Unknown, Active↔Enabled) happens at compile time
- Switch expressions compile to efficient jump tables in native code

---

### ⚙️ Options Binding Generator — ⚠️ Uses reflection

The generator produces standard Microsoft.Extensions options registrations:

```csharp
services.AddOptions<DatabaseOptions>()
    .Bind(configuration.GetSection("Database"))   // ⚠️ reflection-based configuration binder
    .ValidateDataAnnotations()                    // ⚠️ reflection-based DataAnnotations validation
    .ValidateOnStart();
```

⚠️ **Why this isn't AOT-safe:**
- `Bind()` is Microsoft's reflection-based configuration binder. The configuration binding source generator (`EnableConfigurationBindingGenerator`) only intercepts `Bind()` calls in **your** source files. Source generators can't see each other's output, so it never intercepts the calls that Atc generates.
- `ValidateDataAnnotations()` validates with reflection.

✅ **Alternatives for AOT:**
- **Validation:** let Microsoft's options validation source generator implement the validator, and register it with `Validator` instead of `ValidateDataAnnotations`:

  ```csharp
  [OptionsValidator]
  public partial class DatabaseOptionsValidator : IValidateOptions<DatabaseOptions>
  {
  }

  [OptionsBinding("Database", Validator = typeof(DatabaseOptionsValidator), ValidateOnStart = true)]
  public partial class DatabaseOptions
  {
      [Required]
      public string ConnectionString { get; set; } = string.Empty;
  }
  ```

- **Binding:** for options that must bind without reflection, write the `services.AddOptions<T>().Bind(section)` call in your own code and enable `EnableConfigurationBindingGenerator`, so Microsoft's generator intercepts it.

---

### 📋 Annotation Constants Generator — AOT Safe ✅

This generator is perhaps the **best example of AOT-friendly design** — it completely eliminates the need to reflect on attributes at runtime:

```csharp
// ❌ Traditional approach — NOT AOT-safe
var displayName = typeof(Product)
    .GetProperty("Name")!
    .GetCustomAttribute<DisplayAttribute>()!
    .Name;

// ✅ Generated approach — AOT-safe, zero reflection! 🎉
string displayName = AnnotationConstants.Product.Name.DisplayName;    // "Product Name"
bool isRequired = AnnotationConstants.Product.Name.IsRequired;        // true
int maxLength = AnnotationConstants.Product.Name.MaximumLength;       // 100
```

🎯 **Key AOT wins:**
- All attribute metadata extracted at **compile time** and emitted as `const` / `static readonly`
- No `GetCustomAttribute<T>()` calls
- No `PropertyInfo` or `MemberInfo` access
- Constants are inlined by the compiler — literally zero overhead 🚀

---

### 🔧 Configuration-Based Mapping Generator — AOT Safe ✅

Even when mapping 3rd-party types you don't control, the generated code stays AOT-safe:

```csharp
// ✅ AOT-safe — direct property assignments, no reflection
public static partial CustomerDto MapToCustomerDto(this ThirdParty.Contact source)
{
    if (source is null)
        return default!;

    return new CustomerDto
    {
        DisplayName = source.FullName,      // 🔄 Renamed via [MapConfigProperty]
        Email = source.EmailAddress,        // 🔄 Renamed via [MapConfigProperty]
        Category = source.Type switch       // 🪄 Auto-detected enum mapping!
        {
            ContactType.Individual => CustomerCategory.Personal,
            ContactType.Business => CustomerCategory.Corporate,
            _ => throw new ArgumentOutOfRangeException(...)
        }
    };
}
```

---

## 📝 Tips for Ensuring AOT Compatibility

Follow these tips to keep your entire project AOT-friendly when using Atc Source Generators:

### 1️⃣ Enable AOT Analysis

```xml
<PropertyGroup>
    <PublishAot>true</PublishAot>
    <IsAotCompatible>true</IsAotCompatible>
</PropertyGroup>
```

### 2️⃣ Avoid Reflection in Your Own Code

The generators do their part — make sure your code does too! 🤝

```csharp
// ❌ Avoid these patterns
var type = Type.GetType("MyNamespace.MyClass");
var instance = Activator.CreateInstance(type);
var value = Enum.Parse(typeof(MyEnum), someString);

// ✅ Use generated extension methods instead
var dto = myEntity.MapToMyDto();
var enumValue = mySourceEnum.MapToTargetEnum();
```

### 3️⃣ Bind AOT-critical options in your own code

The configuration binder source generator makes `Bind()` calls AOT-safe, but only the calls in your own source files:

```xml
<PropertyGroup>
    <EnableConfigurationBindingGenerator>true</EnableConfigurationBindingGenerator>
</PropertyGroup>
```

It doesn't intercept the `Bind()` calls that the Options Binding generator emits (generators can't see each other's output). For options that must bind without reflection in a Native AOT app, register them by hand with `services.AddOptions<T>().Bind(...)`. 🔗

### 4️⃣ Prefer Concrete Types Over Interfaces in DTOs

The mapping generator works best with concrete types that have public constructors:

```csharp
// ✅ AOT-friendly DTO
public class UserDto
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
}

// ✅ Also great — records with primary constructors
public record UserDto(int Id, string Name);
```

### 5️⃣ Test with Native AOT Publish

Always verify your AOT build before deploying:

```bash
dotnet publish -c Release -r win-x64   # 🪟 Windows
dotnet publish -c Release -r linux-x64  # 🐧 Linux
dotnet publish -c Release -r osx-arm64  # 🍎 macOS Apple Silicon
```

Check for trimming and AOT warnings in the build output! ⚠️

### 6️⃣ Use AnnotationConstants Instead of Reflection

If you need attribute metadata at runtime (e.g., for Blazor forms, validation messages), use the generated constants:

```csharp
// ❌ Reflection-based (NOT AOT-safe)
var maxLen = typeof(Product).GetProperty("Name")!
    .GetCustomAttribute<StringLengthAttribute>()!.MaximumLength;

// ✅ Generated constant (AOT-safe) 🎉
var maxLen = AnnotationConstants.Product.Name.MaximumLength;
```

### 7️⃣ Keep Enum Mappings Explicit

Always use `[MapTo]` on enums rather than casting, to ensure the generator produces safe switch expressions:

```csharp
// ✅ Generates AOT-safe switch expression
[MapTo(typeof(StatusDto), Bidirectional = true)]
public enum Status { Active, Inactive, Deleted }
```

---

## 📊 AOT Compatibility Summary

| Generator | AOT Safe | Technique | Reflection Used |
|---|---|---|---|
| 💉 DependencyRegistration | ✅ Yes | Direct `services.Add*<T>()` calls | ⚠️ Decorators only (`ActivatorUtilities.CreateInstance`) |
| ⚙️ OptionsBinding | ⚠️ No | Standard `Bind()` + validation | ⚠️ Configuration binder and `ValidateDataAnnotations()` |
| 🗺️ ObjectMapping | ✅ Yes | Property assignments + `UnsafeAccessor` | ❌ None |
| 🔧 ConfigurationMapping | ✅ Yes | Property assignments + switch expressions | ❌ None |
| 🔄 EnumMapping | ✅ Yes | Switch expressions | ❌ None |
| 📋 AnnotationConstants | ✅ Yes | `const` / `static readonly` fields | ❌ None |

**Bottom line:** The mapping, enum mapping, annotation constants and DI registration generators produce plain, statically typed C# code that works with Native AOT and trimming (decorators aside). Options binding uses Microsoft's reflection-based binder and validation; use `[OptionsValidator]` and bind AOT-critical options in your own code. 💪
