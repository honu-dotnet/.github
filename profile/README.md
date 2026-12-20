# Honu

**A family of .NET libraries, built to last.**

Honu is a set of independent .NET libraries with a strong focus on .NET MAUI.
Like the scutes of a turtle shell, each library grows on its own, ships its own versions
and can be used alone. Together they cover the path from a business model through a service to a working app.

## Libraries

| Library | What it does | Status |
|---|---|---|
| [**Honu.EntityBlueprint**](https://github.com/honu-dotnet/Honu.EntityBlueprint) | Describe your domain model once in a *blueprint*, a compact YAML file with entities, enums, relations, mixins and inheritance. The `honu-blueprint` tool generates XPO, EF Core and LiteDB code, DTOs and Mermaid ER diagrams. Generated code lives in `*.g.cs` files, your code in partial classes. Built-in instructions let AI coding agents edit the blueprint and regenerate. | [![NuGet](https://img.shields.io/nuget/vpre/Honu.EntityBlueprint.Tool.svg)](https://www.nuget.org/packages/Honu.EntityBlueprint.Tool/) Preview |
| [**Honu.OData**](https://github.com/honu-dotnet/Honu.OData) | OData v4 services for DevExpress XPO and EF Core models without writing a controller per entity. Generic controllers for every published entity type, several services with their own models and route prefixes in one app, full CRUD with navigations and `$ref` links, and contract checks between client types and the service model. | [![NuGet](https://img.shields.io/nuget/vpre/Honu.OData.Core.svg)](https://www.nuget.org/packages/Honu.OData.Core/) Preview |
| [**Honu.Maui**](https://github.com/honu-dotnet/Honu.Maui) | Lists, details and edit forms for .NET MAUI business apps, without writing them again for every entity. EntityFlow adds search, sorting, filters, paging, saving and the question about unsaved changes, over EF Core, DevExpress XPO or an OData service with an offline cache. Navigation, toolbar, wizard and popups can be used on their own. | [![NuGet](https://img.shields.io/nuget/vpre/Honu.Maui.Core.svg)](https://www.nuget.org/packages/Honu.Maui.Core/) Preview |
| **Honu.LocaleNames** | Localized names of countries, languages and currencies based on CLDR data, independent of platform culture behaviour. Successor of LocaleNames. | Coming soon |
| [**Honu.Starter**](https://github.com/honu-dotnet/Honu.Starter) | A starting point for an app on Honu: fork it, replace the model, regenerate everything. One blueprint gives an OData service on EF Core and a .NET MAUI app with list, detail and edit screens per entity. Also the integration test of the Honu packages. | Source on GitHub |

## Principles

- **Reduce first.** Less code, fewer dependencies, smaller surface.
- **Generate the rough work, write the rest.** Tools do the repetitive 70 %, you own the 30 % that matters.
- **Dependencies flow one way.** `Honu.Maui.*` may depend on `Honu.*`, never the other way around.
- **Built for the long run.** Sustainability over feature count.

## Packages

Packages are published on [NuGet](https://www.nuget.org/packages?q=Honu.) under the `Honu.` prefix.
