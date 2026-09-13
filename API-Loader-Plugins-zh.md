# NativePluginKit.Loader.Plugins

---

## `Plugin`

```csharp
public abstract class Plugin
{
    public HostApiTable Api { get; }
    public abstract string Name { get; }
    public abstract string Description { get; }
    public abstract string Author { get; }
    public virtual Version? Version { get; }
    public abstract Version RequiredApiVersion { get; }

    protected abstract void OnStart();
    public abstract void OnStop();
}
```

所有插件的基类。

### 生命周期

1. **模块加载** —— `__GeneratedModuleInit`（标记 `[ModuleInitializer]`）调用 `SetPluginInfo(new YourPlugin())`，确保 `OnInit` 之前元数据已就绪。
2. **`OnInit`** —— 源生成器导出。它创建插件实例并调用 `Plugin.Initialize(hostApiTablePtr, instance)`：
   - 填充 `PluginContext.CurrentApi`。
   - 调用 `OnStart()`。
3. **`OnStop` 导出** —— 生成器产出 `__GeneratedOnStop`（导出为 `OnStop`），内部调用实例的 `OnStop()` 并清空引用。

### 必要写法

```csharp
public partial class MyPlugin : Plugin   // ← partial 是必需的
{
    public override string Name => "MyPlugin";
    public override string Description => "...";
    public override string Author => "...";
    public override Version RequiredApiVersion => new(1, 0, 0);

    protected override void OnStart() { /* ... */ }
    public override void OnStop() { /* ... */ }
}
```

---

## `PluginContext`

```csharp
public static class PluginContext
{
    public static HostApiTable CurrentApi { get; internal set; }
}
```

宿主 API 表的全局访问点。在 `Initialize` 期间设置一次，所有生成的 API 方法都会读取它。**插件不应修改**