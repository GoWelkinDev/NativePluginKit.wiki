# NativePluginKit.Features

Host-backed feature modules. These classes provide a convenient, strongly-typed façade over the raw function pointers in [`HostApiTable`](API-Loader-Constants#hostapitable).

| Namespace | Types | Description |
| --- | --- | --- |
| [NativePluginKit.Features.FMOD](API-Features#nativepluginkitfeaturesfmod) | 1 | Scene transition helpers. |
| [NativePluginKit.Features.Logger](API-Features#nativepluginkitfeatureslogger) | 1 | Logging helpers. |

---

## NativePluginKit.Features.FMOD

| Type | Description |
| --- | --- |
| [`Transition`](#transition) | 提供场景切换功能，调用宿主 API 的 `TransitionToScene` 函数。 |

### Transition

```csharp
public class Transition
```

Provides scene-transition functionality by invoking the host's `TransitionToScene` function.

#### Methods

##### `TransitionToScene(string scenePath, bool fadeOut)`

```csharp
public static void TransitionToScene(string scenePath, bool fadeOut)
```

请求宿主程序切换到指定场景。

| Parameter | Type | Description |
| --- | --- | --- |
| `scenePath` | `string` | 场景路径 (UTF-8) |
| `fadeOut` | `bool` | 是否使用淡出过渡效果，默认为 `true` |

The scene path is passed as an unmanaged UTF-8 string. Memory is released immediately after the call.

---

## NativePluginKit.Features.Logger

| Type | Description |
| --- | --- |
| [`Log`](#log) | 提供插件端日志输出功能，调用宿主 API 的 `PrintLog` 函数。 |

### Log

```csharp
public class Log
```

Provides plugin-side logging by invoking the host's `PrintLog` function.

#### Methods

##### `PrintLog(string message)`

```csharp
public static void PrintLog(string message)
```

向宿主程序输出一条日志消息。

| Parameter | Type | Description |
| --- | --- | --- |
| `message` | `string` | 要输出的日志内容 |

The message is converted to an unmanaged UTF-8 string and passed to the host API. Memory is released immediately after the call.
