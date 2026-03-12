# 🔀 Integration with Atc.Rest.Api.SourceGenerator

This guide explains how to use **Atc.SourceGenerators** (mapping, DI registration, options binding) together with **[Atc.Rest.Api.SourceGenerator](https://github.com/atc-net/atc-rest-api-source-generator)** (OpenAPI code generation) in the same solution.

---

## ⚠️ The Problem: Sibling Source Generators

Both packages are Roslyn source generators. When two source generators run in the **same project**, neither can see the types produced by the other. This is a fundamental Roslyn limitation — each generator receives the original user-authored source and compiled references, but not sibling generator output.

In practice, this means:
- `[MappingConfiguration]` methods cannot reference types generated from your OpenAPI spec (e.g., `Product`, `ManufacturerType`)
- The generator emits `ATCMCF014` ("Type could not be resolved") or `ATCMCF010` ("Return type must be a class, record, or struct")
- Your code is correct — the types just aren't visible yet during compilation

---

## ✅ The Solution: Multi-Project Setup

Separate the OpenAPI-generated types into their own **Contracts assembly**. When the consuming project references this compiled assembly, all generated types become visible to `Atc.SourceGenerators`.

This aligns with the [Multi-Project Setup recommended by Atc.Rest.Api.SourceGenerator](https://github.com/atc-net/atc-rest-api-source-generator/wiki/Getting-Started-with-Basic).

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│ MyApp.Api  (ASP.NET Core host)                              │
│ - Program.cs                                                │
│ - References: MyApp.Api.Contract, MyApp.Domain              │
└─────────────────────────────────────────────────────────────┘
                            │
          ┌─────────────────┼─────────────────┐
          ▼                                   ▼
┌──────────────────────────┐   ┌──────────────────────────────┐
│ MyApp.Api.Contract       │   │ MyApp.Domain                 │
│                          │   │                              │
│ Atc.Rest.Api.Source-     │   │ Atc.SourceGenerators         │
│ Generator runs here      │   │ runs here                    │
│                          │   │                              │
│ - .atc-rest-api-server   │   │ - Domain models              │
│ - openapi.yaml           │   │ - [MappingConfiguration]     │
│ - Generated: models,     │   │ - [Registration]             │
│   endpoints, handler     │   │ - [OptionsBinding]           │
│   interfaces, results    │   │                              │
│                          │   │ References:                  │
│ No Atc.SourceGenerators  │   │   MyApp.Api.Contract ───────►│
│ reference needed         │   │   (compiled types visible)   │
└──────────────────────────┘   └──────────────────────────────┘
```

---

## 📋 Step-by-Step Setup

### 1️⃣ Create the Contracts project

```bash
dotnet new classlib -n MyApp.Api.Contract
dotnet sln add MyApp.Api.Contract
```

If your OpenAPI spec uses Minimal API endpoint generation, use `Microsoft.NET.Sdk.Web`:

```xml
<!-- MyApp.Api.Contract.csproj -->
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <NoDefaultLaunchSettingsFile>true</NoDefaultLaunchSettingsFile>
    <NoWarn>$(NoWarn);CS0436</NoWarn>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Atc.Rest.Api.SourceGenerator" Version="x.x.x" />
  </ItemGroup>
</Project>
```

### 2️⃣ Move the OpenAPI files

Move these files from your existing project to `MyApp.Api.Contract/`:
- `.atc-rest-api-server` (marker/config file)
- Your OpenAPI YAML specification (e.g., `openapi.yaml`)

### 3️⃣ Configure the Domain project

```xml
<!-- MyApp.Domain.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <NoWarn>$(NoWarn);CS0436</NoWarn>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Atc.SourceGenerators" Version="x.x.x" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\MyApp.Api.Contract\MyApp.Api.Contract.csproj" />
  </ItemGroup>
</Project>
```

### 4️⃣ Write your mapping configuration

Now `[MappingConfiguration]` methods can reference OpenAPI-generated types because they come from a compiled assembly:

```csharp
using Atc.SourceGenerators.Annotations;
using MyApp.Domain.Models;
using MtsProductApi.Generated.Products.Models;  // from Contracts assembly

namespace MyApp.Domain.Mappings;

[MappingConfiguration]
public static partial class ProductMappingConfig
{
    /// <summary>
    /// Maps domain ManufacturerProduct to API-generated Product record.
    /// </summary>
    public static partial Product MapToProduct(this ManufacturerProduct source);
}
```

### 5️⃣ Build and verify

```bash
dotnet build
```

The build order ensures:
1. `MyApp.Api.Contract` compiles first — `Atc.Rest.Api.SourceGenerator` generates the API types
2. `MyApp.Domain` compiles next — `Atc.SourceGenerators` can now see the API types from the compiled Contract assembly
3. `MyApp.Api` compiles last — references everything

---

## 🗺️ Mapping Positional Records from OpenAPI

`Atc.Rest.Api.SourceGenerator` typically generates **positional records** (e.g., `public sealed record Product(string? Name, ...)`). The mapping generator handles these with full support:

### 🏗️ Constructor mapping
The generator automatically detects positional record constructors and uses constructor-call syntax instead of object initializers:

```csharp
// Generated code for a positional record target:
return new Product(
    source.DefaultLanguageA2,
    source.Manufacturer.MapToManufacturerType(),
    source.Scale.MapToScaleType(),
    source.ProductNumber,
    // ...
);
```

### 🧩 Partial constructor matching
When the target record has parameters that don't exist on the source type, the generator fills them with sensible defaults:

| Parameter type | Default |
|---|---|
| `string?`, nullable references | `null` |
| `int`, `bool`, value types | `default` |
| Enum types (`ProductBoxType`) | `default` (first value) |
| `string`, non-nullable references | `default!` |

### 📦 Collection enum mapping
When mapping `List<SourceEnum>` to `List<TargetEnum>`, the generator automatically detects the different enum types and generates a switch-expression mapper for the element type.

### 🔄 Enum auto-detection
The generator uses intelligent name matching (case-insensitive, plus special cases like `None`↔`Unknown`, `Active`↔`Enabled`) to map between source and target enum values without any manual configuration.

---

## 💉 Using with DI Registration and Options

The multi-project setup also works well with the other generators:

```csharp
// MyApp.Domain — services can depend on Contract types
[Registration(Lifetime.Scoped)]
public class ProductService : IProductService
{
    // Product type from MyApp.Api.Contract is available
    public async Task<Product> GetProductAsync(string id) { ... }
}

// MyApp.Api — Program.cs
builder.Services.AddDependencyRegistrationsFromDomain();
builder.Services.AddOptionsFromDomain(builder.Configuration);
```

---

## 🔧 Handler Implementation with Domain Project

If you use the `Atc.Rest.Api.SourceGenerator` handler pattern, the Domain project holds handler implementations:

```
MyApp.Domain/
├── .atc-rest-api-server-handlers    ← handler stub generation
├── Handlers/
│   └── Pets/
│       ├── ListPetsHandler.cs       ← implements IListPetsHandler from Contract
│       └── CreatePetHandler.cs
├── Mappings/
│   └── ProductMappingConfig.cs      ← [MappingConfiguration]
├── Services/
│   └── PetService.cs                ← [Registration]
└── Options/
    └── ApiOptions.cs                ← [OptionsBinding]
```

All generators coexist in the Domain project because `Atc.Rest.Api.SourceGenerator` only runs in the Contract project.

---

## 🔧 Troubleshooting

| Issue | Cause | Fix |
|---|---|---|
| `ATCMCF014` warning | Type from sibling generator | Move to multi-project setup |
| `CS7036` on positional record | Generator used object initializer instead of constructor | Update to latest `Atc.SourceGenerators` with constructor detection fix |
| Missing enum mapper for `List<EnumType>` | Collection element enum not auto-detected | Update to latest version with collection enum mapping fix |
| Build order issues | Domain compiles before Contract | Ensure `<ProjectReference>` from Domain to Contract exists |

For more troubleshooting, see the [[Troubleshooting]] page.