# Building

Build Admins from source.

---

## Requirements

| What | Version |
|------|---------|
| .NET SDK | 10 |
| SwiftlyS2 | Restored from NuGet |

---

## Clone

```bash
git clone https://github.com/SwiftlyS2-Plugins/Admins.git
cd Admins
```

---

## Build

```bash
dotnet publish Admins.csproj -c Release
```

This writes the plugin to `build/publish/Admins/` and a zip of that folder to `build/Admins.zip`. Unzip it into `addons/swiftlys2/plugins/`, as in [Installation](Installation).

---

## Layout

```
Admins.csproj           the plugin
Admins.Contract/        the API other plugins reference, published to resources/exports/
src/                    the plugin's code, one folder per feature under Services/
resources/translations/ en.jsonc, pt-BR.jsonc
```

---

## Contributing

How the code is laid out, its rules and how to verify a change: [`.github/copilot-instructions.md`](https://github.com/SwiftlyS2-Plugins/Admins/blob/master/.github/copilot-instructions.md).
