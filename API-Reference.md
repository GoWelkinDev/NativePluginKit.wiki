# API Reference

The NativePluginKit API is organized into the following namespaces:

| Namespace | Types | Description |
| --- | --- | --- |
| [NativePluginKit.Features](API-Features) | 2 | Host-backed feature modules (`FMOD`, `Logger`). |
| [NativePluginKit.Loader](API-Loader) | 1 | Plugin loading and management. |
| [NativePluginKit.Loader.Constants](API-Loader-Constants) | 4 | Shared ABI constants and structures. |
| [NativePluginKit.Loader.Plugins](API-Loader-Plugins) | 2 | Plugin base class and runtime context. |

## File Naming Convention

For reference, API pages are laid out as follows:

| Symbol kind | Path pattern |
| --- | --- |
| Root namespace | `{Namespace}.md` |
| Child namespace | `{ParentPath}/{ChildName}.md` |
| Type | `{NamespacePath}/{TypeName}.md` |
| Nested type | `{NamespacePath}/{TypeName}/{NestedTypeName}.md` |
| Member | `{NamespacePath}/{TypeName}/{MemberName}.md` |
