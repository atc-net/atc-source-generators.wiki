# 🎯 Atc Source Generators

A collection of Roslyn C# source generators for .NET that eliminate boilerplate code and improve developer productivity. All generators are designed with **Native AOT compatibility** in focus, enabling faster startup times, smaller deployment sizes, and optimal performance for modern cloud-native applications.

## ✨ Key Features

| Area | Feature | Description |
|------|---------|-------------|
| **💉 DI Registration** | 🎯 Auto-Detection | Decorate with `[Registration]` — interfaces auto-detected, lifetimes configurable |
| | 🔑 Keyed & Factory | Keyed services, factory methods, decorators, conditional registration |
| | 🔗 Transitive | One call registers services from all referenced assemblies |
| **⚙️ Options Binding** | 🧠 Smart Sections | Section names inferred from class, `SectionName` const, or explicit path |
| | 🔒 Validation | DataAnnotations, `ValidateOnStart`, custom `IValidateOptions<T>` |
| | 🔔 OnChange | Auto-generated callbacks for runtime configuration updates |
| **🗺️ Object Mapping** | 🔁 Bidirectional | Forward + reverse mappings from a single `[MapTo]` attribute |
| | 🪆 Nested & Chains | Automatic nested object mapping and multi-layer chains |
| | 📊 Projections | IQueryable projections for EF Core server-side optimization |
| **🔧 Configuration Mapping** | 📦 Third-party types | Map types you can't annotate with `[MappingConfiguration]`, `[MapTypes]` or `AddMappings()` |
| | 🧭 Nested paths | `[MapConfigProperty("Customer.Address.City", "City")]` reads nested members null-safely |
| **🔄 Enum Mapping** | 🔀 Special Cases | None ↔ Unknown ↔ Default auto-detected |
| | 🔤 Case-Insensitive | Matches regardless of casing differences |
| **📋 Annotations** | 🔍 Zero Reflection | Compile-time access to DataAnnotation metadata |
| | 🎯 Blazor-Ready | Perfect for dynamic forms without runtime reflection |

## ✨ See It In Action

All generators work together seamlessly in a typical 3-layer architecture:

```csharp
// 1️⃣ Domain Layer - Your business logic
[MapTo(typeof(PetStatusDto), Bidirectional = true)]
public enum PetStatus { Available, Adopted }

[MapTo(typeof(PetDto))]
public partial class Pet
{
    public Guid Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public PetStatus Status { get; set; }
}

[Registration(Lifetime.Scoped)]
public class PetService : IPetService
{
    public async Task<Pet> GetPetAsync(Guid id) { /* ... */ }
}

[OptionsBinding("PetStore")]
public partial class PetStoreOptions
{
    [Required] public int MaxPetsPerPage { get; set; }
}

// 2️⃣ Program.cs - One line per concern
using Atc.DependencyInjection;
using Atc.Mapping;

// Register all services from Domain layer
builder.Services.AddDependencyRegistrationsFromDomain();

// Bind all options from Domain layer
builder.Services.AddOptionsFromDomain(builder.Configuration);

// 3️⃣ Usage - Clean and type-safe
app.MapGet("/pets/{id}", async (Guid id, IPetService service) =>
{
    var pet = await service.GetPetAsync(id);
    return Results.Ok(pet.MapToPetDto());  // ✨ Generated mapping
});
```

**Result:** Zero boilerplate, full type safety, Native AOT ready! 🚀

## ⚡ Quick Start

### 1. 📦 Install the Package

```bash
dotnet add package Atc.SourceGenerators
```

💡 Optional (recommended for better IntelliSense):

```bash
dotnet add package Atc.SourceGenerators.Annotations
```

### 2. 🏷️ Decorate Your Code

Add attributes like `[Registration]`, `[OptionsBinding]`, `[MapTo]` to your classes and enums.

### 3. 🔨 Build

```bash
dotnet build
```

✅ Generated extension methods are ready to use!

> 📖 See [[Getting Started]] for detailed installation and setup instructions.

## ⚙️ Requirements

This package uses **Roslyn 5.0.0 (.NET 10)** for source generation.

- 🛠️ **.NET 10 SDK** required at build time
- 🎯 Projects can still **target** .NET 9, .NET 8, or earlier
- 💡 This is a build-time requirement only, not a runtime requirement

## 📖 Documentation

| Page | Description |
|------|-------------|
| 🚀 [[Getting Started]] | Installation, packages, and SDK requirements |
| 💉 [[Working with Dependency Registration]] | Automatic DI service registration with `[Registration]` |
| ⚙️ [[Working with Options Binding]] | Configuration binding with `[OptionsBinding]` |
| 🗺️ [[Working with Object Mapping]] | Object-to-object mapping with `[MapTo]` |
| 🔄 [[Working with Enum Mapping]] | Enum-to-enum mapping with special case handling |
| 📋 [[Working with Annotation Constants]] | Compile-time access to DataAnnotation metadata |
| 💻 [[Sample Projects]] | Working code examples for each generator |
| 🐾 [[PetStore API Example]] | Full application using all generators together |

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a [Pull Request](https://github.com/atc-net/atc-source-generators/pulls).

## 📄 License

[MIT License](https://github.com/atc-net/atc-source-generators/blob/main/LICENSE)
