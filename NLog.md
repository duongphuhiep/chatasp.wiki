To get NLog working
[Take this tutorial](https://github.com/NLog/NLog.Web/wiki/Getting-started-with-ASP.NET-Core-(project.json))

If you rename `nlog.config` to the right uppercase `NLog.config`, you won't need to do this in code

```C#
public Startup(IHostingEnvironment env)
{
    env.ConfigureNLog("nlog.config");
}
```

* [it is recommended](https://github.com/NLog/NLog.Extensions.Logging) to put `NLog.xsd` from the [nuget package `NLog.Schema`](https://www.nuget.org/packages/NLog.Schema/) at the same place with `NLog.config`

So, just download it: 

`nuget install NLog.Schema` 

* it will sit on the same folder as you run the command
* now do the copy then throw it away `rm -rf NLog.Schema`

