NLog是适用于各种.net平台(包括.net standard)的灵活而免费的日志记录平台。通过NLog, 可以轻松地写入多个目标。(数据库、文件、控制台), 并动态更改日志记录配置。

NLog支持结构化和传统日志记录。NLog的特点: 高性能、易于使用、易于扩展和灵活配置。

### 目的

本文为了探究NLog的使用方式，以及如何通过NLog将日志统一收集查看并管理。

---
 ⚠️   Needs NLog.Web.AspNetCore 4.5+

---
 ℹ️  Missing the trace/debug logs in .NET Core 2? [Check your appsettings.json](https://github.com/NLog/NLog.Web/wiki/Missing-trace%5Cdebug-logs-in-ASP.NET-Core-2%3F)

---
 ℹ️  See also [example in GitHub](https://github.com/NLog/NLog.Web/tree/master/examples/ASP.NET%20Core%202/Visual%20Studio%202017/ASP.NET%20Core%202%20-%20VS2017)

--- 
 ℹ️  ASP.NET Core ver. 1 -> [go here](https://github.com/NLog/NLog.Web/wiki/Getting-started-with-ASP.NET-Core-(csproj---vs2017))

---

.NET 4.6+ or .NET standard 2 are required

---

How to use for ASP.NET Core with csproj (VS2017 only)

### 0. Create a new ASP.NET Core project

In Visual Studio 2017.

### 1. Add dependency in csproj manually or using NuGet

Install the latest:
- [NLog.Web.AspNetCore](https://www.nuget.org/packages/NLog.Web.AspNetCore/) 4.5+
在**浏览**选项卡下，搜索输入框输入NLog.Web.AspNetCore，参考下图，安装NLog.Web.AspNetCore 4.7.1版本
![20190116185155](https://user-images.githubusercontent.com/46446425/51244401-fe746680-19bf-11e9-84d2-6ef773045f70.png)

或者通过Nuget获取NLog库包

`Install-Package NLog -Version 4.5.11`

`Install-Package NLog.Web.AspNetCore -Version 4.7.1`

- Update the [NLog](https://www.nuget.org/packages/NLog/) package if possible 
在**浏览**选项卡下，搜索输入框输入NLog，参考下图，安装NLog 4.5.11版本
![20190116185650](https://user-images.githubusercontent.com/46446425/51244630-835f8000-19c0-11e9-806a-f78706fd7bb0.png)

in csproj:

```xml
<PackageReference Include="NLog.Web.AspNetCore" Version="4.7.1" />
<PackageReference Include="NLog" Version="4.5.11" />
```

### 2. Create a nlog.config file. 
Create nlog.config (lowercase all) file in the root of your project.
在web或者api项目根目录下创建文件nlog.config，文件名全部小写
![20190116190137](https://user-images.githubusercontent.com/46446425/51244895-2d3f0c80-19c1-11e9-89a9-bb82a968f021.png)

NLog可以通过配置方式轻松的记录不同等级，不同结构的日志。

We use this example:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      autoReload="true"
      internalLogLevel="info"
      internalLogFile="c:\temp\internal-nlog.txt">

  <!-- enable asp.net core layout renderers -->
  <extensions>
    <add assembly="NLog.Web.AspNetCore"/>
  </extensions>

  <!-- the targets to write to -->
  <targets>
    <!-- write logs to file  -->
    <target xsi:type="File" name="allfile" fileName="c:\temp\nlog-all-${shortdate}.log"
            layout="${longdate}|${event-properties:item=EventId_Id}|${uppercase:${level}}|${logger}|${message} ${exception:format=tostring}" />

    <!-- another file log, only own logs. Uses some ASP.NET core renderers -->
    <target xsi:type="File" name="ownFile-web" fileName="c:\temp\nlog-own-${shortdate}.log"
            layout="${longdate}|${event-properties:item=EventId_Id}|${uppercase:${level}}|${logger}|${message} ${exception:format=tostring}|url: ${aspnet-request-url}|action: ${aspnet-mvc-action}" />
  </targets>

  <!-- rules to map from logger name to target -->
  <rules>
    <!--All logs, including from Microsoft-->
    <logger name="*" minlevel="Trace" writeTo="allfile" />

    <!--Skip non-critical Microsoft logs and so log only own logs-->
    <logger name="Microsoft.*" maxLevel="Info" final="true" /> <!-- BlackHole without writeTo -->
    <logger name="*" minlevel="Trace" writeTo="ownFile-web" />
  </rules>
</nlog>
```

### 基本配置
```xml
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      autoReload="true"
      throwConfigExceptions="true"
      internalLogLevel="info"
      internalLogFile="./internal-nlog-AspNetCore2.txt">
```
NLog 根节点以下几种配置需要注意

* **autoReload**:配置修改是否自动加载。
* **throwExceptions**:日志出现异常时是否需要抛出异常，若配置为true日志记录异常时由于没有捕获异常，会导致程序挂掉。
* **internalLogLevel**:表示nlog日志的执行日志记录等级。
* **internalLogFile**:表示nlog日志的执行日志记录的位置。通过./XXXX的方式可以配置到程序的相对目录。

More details of the config file are [here](https://github.com/NLog/NLog/wiki/Configuration-file).

If you like to include other targets or layout renderers, check the  [Platform support](https://github.com/nlog/nlog/wiki/platform-support) table, as there is a limited set implemented. Check the column `NetStandard`. To read more about  NetStandard, see [the docs from Microsoft](https://docs.microsoft.com/en-us/dotnet/articles/standard/library)

### 3. Enable copy to bin folder

Enable copy to bin folder for nlog.config

![image](https://user-images.githubusercontent.com/5808377/31509268-36c82ca6-af81-11e7-8194-bd9bb1cbb570.png)

or edit `.csproj` file manually and add:
```xml
  <ItemGroup>
    <Content Update="nlog.config" CopyToOutputDirectory="PreserveNewest" />
  </ItemGroup>
```

### 4. Update program.cs
Update the program.cs

add `using NLog.Web;` and `using Microsoft.Extensions.Logging;`

```c#
public static void Main(string[] args)
{
    // NLog: setup the logger first to catch all errors
    var logger = NLog.Web.NLogBuilder.ConfigureNLog("nlog.config").GetCurrentClassLogger();
    try
    {
        logger.Debug("init main");
        BuildWebHost(args).Run(); 
    }
    catch (Exception ex)
    {
        //NLog: catch setup errors
        logger.Error(ex, "Stopped program because of exception");
        throw;
    }
    finally
    {
        // Ensure to flush and stop internal timers/threads before application-exit (Avoid segmentation fault on Linux)
        NLog.LogManager.Shutdown();
    }
}

public static IWebHost BuildWebHost(string[] args) =>
    WebHost.CreateDefaultBuilder(args)
        .UseStartup<Startup>()
        .ConfigureLogging(logging =>
        {
            logging.ClearProviders();
            logging.SetMinimumLevel(Microsoft.Extensions.Logging.LogLevel.Trace);
        })
        .UseNLog()  // NLog: setup NLog for Dependency injection
        .Build();
```

### 5. Configure appsettings.json
The Logging configuration specified in `appsettings.json` overrides any call to `SetMinimumLevel`. So either remove `"Default":` or adjust it correctly to your needs.

```json
{
    "Logging": {
        "LogLevel": {
            "Default": "Trace",
            "Microsoft": "Information"
        }
    }
}
```

Remember to also update any environment specific configuration to avoid any surprises. Ex `appsettings.Development.json` 

### 6. Write logs

Inject the ILogger in your controller:

```c#
using Microsoft.Extensions.Logging;

public class HomeController : Controller
{
    private readonly ILogger<HomeController> _logger;

    public HomeController(ILogger<HomeController> logger)
    {
        _logger = logger;
    }

    public IActionResult Index()
    {
        _logger.LogInformation("Index page says hello");
        return View();
    }

```

### 7. Example Output

When starting the ASP.NET Core website, we get two files:

#### nlog-own-2019-01-16.log

```
2019-01-16 19:40:06.6020|0|DEBUG|Tendbot.Web.Program|Program -> Main |url: |action: |Tendbot.Web.Program.Main
2019-01-16 19:40:11.4618|0|INFO|Tendbot.Web.Controllers.ValuesController|GET api/values |url: https://localhost/api/values|action: Get|Tendbot.Web.Controllers.ValuesController.Get
```

#### nlog-all-2019-01-16.log

```
2019-01-16 19:40:06.6020|0|DEBUG|Tendbot.Web.Program|Program -> Main 
2019-01-16 19:40:08.3057|0|INFO|Microsoft.AspNetCore.DataProtection.KeyManagement.XmlKeyManager|User profile is available. Using 'C:\Users\Tao\AppData\Local\ASP.NET\DataProtection-Keys' as key repository and Windows DPAPI to encrypt keys at rest. 
2019-01-16 19:40:08.8850|1|INFO|Microsoft.AspNetCore.Hosting.Internal.WebHost|Request starting HTTP/1.1 DEBUG http://localhost:7987/  0 
2019-01-16 19:40:08.8850|1|INFO|Microsoft.AspNetCore.Hosting.Internal.WebHost|Request starting HTTP/1.1 GET http://localhost:44354/api/values   
2019-01-16 19:40:08.9289|2|INFO|Microsoft.AspNetCore.Hosting.Internal.WebHost|Request finished in 37.4248ms 200  
2019-01-16 19:40:09.1052|1|INFO|Microsoft.AspNetCore.Mvc.Internal.ControllerActionInvoker|Route matched with {action = "Get", controller = "Values"}. Executing action Tendbot.Web.Controllers.ValuesController.Get (Tendbot) 
2019-01-16 19:40:09.1633|1|INFO|Microsoft.AspNetCore.Mvc.Internal.ControllerActionInvoker|Executing action method Tendbot.Web.Controllers.ValuesController.Get (Tendbot) - Validation state: Valid 
2019-01-16 19:40:11.4618|0|INFO|Tendbot.Web.Controllers.ValuesController|GET api/values 
2019-01-16 19:40:11.4618|2|INFO|Microsoft.AspNetCore.Mvc.Internal.ControllerActionInvoker|Executed action method Tendbot.Web.Controllers.ValuesController.Get (Tendbot), returned result Microsoft.AspNetCore.Mvc.ObjectResult in 2302.3169ms. 
2019-01-16 19:40:11.4753|1|INFO|Microsoft.AspNetCore.Mvc.Infrastructure.ObjectResultExecutor|Executing ObjectResult, writing value of type 'System.String[]'. 
2019-01-16 19:40:11.5111|2|INFO|Microsoft.AspNetCore.Mvc.Internal.ControllerActionInvoker|Executed action Tendbot.Web.Controllers.ValuesController.Get (Tendbot) in 2403.4764ms 
2019-01-16 19:40:11.5111|2|INFO|Microsoft.AspNetCore.Hosting.Internal.WebHost|Request finished in 2630.5124ms 200 application/json; charset=utf-8 
```
