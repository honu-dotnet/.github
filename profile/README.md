# Honu

**A family of .NET libraries, built to last.**

Honu is a set of independent .NET libraries with a strong focus on .NET MAUI.
Like the scutes of a turtle shell, each library grows on its own, ships its own versions
and can be used alone. Together they cover the path from a business model to a working app.

## Libraries

| Library | What it does | Status |
|---|---|---|
| [**Honu.EntityBlueprint**](https://github.com/honu-dotnet/Honu.EntityBlueprint) | Neutral business model in YAML (EAR notation) as the single source of truth. Generates persistence code for XPO, EF Core and LiteDB. Generated code lives in `.Design.cs` files, your code in partial classes. | In development |
| **Honu.Maui** | Enterprise workflow for .NET MAUI: List–Detail–Edit flows per entity (EntityFlow), wizard, navigation, toolbar, controls and data adapters. | Coming soon |
| **Honu.LocaleNames** | Localized names of countries, languages and currencies based on CLDR data, independent of platform culture behaviour. Successor of LocaleNames. | Coming soon |

## Principles

- **Reduce first.** Less code, fewer dependencies, smaller surface.
- **Generate the rough work, write the rest.** Tools do the repetitive 70 %, you own the 30 % that matters.
- **Dependencies flow one way.** `Honu.Maui.*` may depend on `Honu.*`, never the other way around.
- **Built for the long run.** Sustainability over feature count.

## Packages

All packages are published on NuGet under the `Honu.` prefix.
