# Getting Started

## Pipeline Host Builder

To begin creating your pipeline, your entry point is the `PipelineHostBuilder`. The recommended way is to create a console application and then using this Host builder in your `Program.cs` main method.

The `PipelineHostBuilder` is based off of the Microsoft Generic Host, and provides access to familiar functionality:
- Configuration Builders
- Dependency Injection

It also exposes methods specific for a Pipeline, such as registering your custom Modules, or plugging in custom services, such as time providers.
When registering Modules, you have access to your Host context, and therefore your Configuration. So you can use logic to register specific modules for specific environments.

Once your pipeline has been configured, simply call `ExecutePipelineAsync` and `await` it. 

An example pipeline can be seen here:

```csharp
await PipelineHostBuilder.Create()
    .ConfigureAppConfiguration((context, builder) =>
    {
        builder.AddJsonFile("appsettings.json")
            .AddUserSecrets<Program>()
            .AddEnvironmentVariables();
    })
    .ConfigureServices((context, collection) =>
    {
        collection.Configure<NuGetSettings>(context.Configuration.GetSection("NuGet"));
        collection.Configure<PublishSettings>(context.Configuration.GetSection("Publish"));

        collection.AddModule<Module1>()
            .AddModule<Module2>()
            .AddModule<Module3>()
            .AddModule<Module4>();
    })
    .ExecutePipelineAsync();
```

## Contexts
There are packages for providing out-of-the-box functonality for things like DotNet commands, or publishing a card to Microsoft teams.
The pipeline builder will try its best to automatically detect these and register missing dependencies. However, if you get any errors about missing dependencies, you can manually register them to your Service Collection.

e.g.
```csharp
collection.RegisterDotNetContext();
```

These packages are available to be consumed within your custom modules, via the `IModuleContext` object.
```csharp
await context.DotNet().Build(new DotNetOptions
            {
                TargetPath = SomePath
            }, cancellationToken)
```

## Defining Modules

Modules are defined by creating a class that inherits from the `Module<T>` base class.

`T` is the type of object that your Module will return, and that object can be seen by other Modules (if they depend on it.)
You can also just inherit from `Module` which will assume you're returning a dictionary of data. You can also return Nothing, which will be explained further down.

```csharp
public class FindAFileModule : Module<FileInfo>
{
    public FindAFileModule(IModuleContext context) : base(context)
    {
    }

    protected override async Task<ModuleResult<FileInfo>?> ExecuteAsync(IModuleContext context, CancellationToken cancellationToken)
    {
        await Task.Yield();
        return context.FileSystem
            .GetFiles("C:\\", SearchOption.AllDirectories, file => file.Name == "MyJsonFile.json")
            .Single();

        // or
        return await NothingAsync();
    }
}
```

You can also override things such as Timeouts, OnBefore and OnAfter methods, on a module by module basis.

## Execution and Dependencies

The default behaviour is for modules to run in parallel, to speed up a pipeline as much as possible. If you don't want a particular module to start until another one has finished, then you simply add a `[DependsOn<TModule>]` attribute to your module class

```csharp
[DependsOn<Module1>] // or [DependsOn(typeof(Module1))] for older language versions
public class Module2 : Module
{
    ...
}
```

## Sharing Data across modules

One module is able to see the data that another module has returned. Simply call `await GetModule<TModule>()` from within your module, and you'll have access to the object that it returned in its `ExecuteAsync` method.

```csharp
var myModuleResultObject = await GetModule<MyModule>();

await DoSomething(myModuleResultObject.Value);
```

## Hooks

As mentioned, we can define OnBefore and OnAfter behaviour in specific modules by overriding those methods. But if we want to have repeat behaviour for every module, we can register some 'Hook' classes during startup.

Pipeline Global Hooks will run once, before any modules have started, and/or after all modules have finished. Pipeline Module Hooks will run repeatedly, before every module, and/or after every module.

This can be useful if you want some standard logging behaviour for example.

```csharp
collection.AddPipelineGlobalHooks<MyGlobalHooks>()
            .AddPipelineModuleHooks<MyModuleHooks>()
```

```csharp
public class MyModuleHooks : IPipelineModuleHooks
{
    public Task OnBeforeModuleStartAsync(IModuleContext moduleContext, IModule module)
    {
        moduleContext.Logger.LogInformation("{Module} is starting", module.GetType().Name);
        return Task.CompletedTask;
    }

    public Task OnBeforeModuleEndAsync(IModuleContext moduleContext, IModule module)
    {
        moduleContext.Logger.LogInformation("{Module} finished after {Elapsed}", module.GetType().Name, module.Duration);
        return Task.CompletedTask;
    }
}
```

## Requirements

If you'd like to fail fast, you can register some `Requirement` classes that do some checks on start up to make sure things are as expected. Simply implement `IPipelineRequirement` and then call `IServiceCollection.AddRequirement<TRequirement>()`

```csharp
public class WindowsRequirement : IPipelineRequirement
{
    public async Task<bool> MustAsync(IModuleContext context)
    {
        await Task.Yield();
        return context.Environment.OperatingSystem == OSPlatform.Windows;
    }
}
```

## Inheriting

Each 'Module' is expected to be registered only once. If you build a custom module that you'd like to instantiate multiple times but with different options, then you should create a new Module type that inherits from an abstract base module.

## Working Example

The pipeline to test, generate and upload the NuGet packages for this library.. is made from this library. See the ModularPipelines.Build project in this repository.
