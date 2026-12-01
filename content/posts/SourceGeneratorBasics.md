+++
title = '.NET SourceGenerator 源生成器基础演练'
date = 2026-12-01
draft = false
description = ''
categories = ["C#", ".NET", "技术"]
tags = ["C#", "技术", ".NET", "全栈", "源生成器"]
author = ''
featuredImage = ''
featuredImageAlt = ''
+++

>SourceGenerator（源生成器）是 .NET 编译器（Roslyn）从 C# 9.0(.NET 5) 开始引入的特性。它可以让用户在编译阶段
>检查代码并自动生成新的 C# 源代码文件和原来项目一起同时编译。为了避免手工写重复的样本代码或者依赖缓慢的运行时反射，SourceGenerator 把这些
>工作转移到构建（build）代码阶段。

## 1. 工作原理和收益

### 1.1 如何工作

1. **分析输入：** 在编译阶段，生成器读取已有的代码语法，语义模块，或者其他非 C# 文件（JSON，XML ...)
2. **生成新代码：** 根据定义的规则和属性，生成器写出新的源码字符串并送入正在运行的编译管道
3. **仅添加，无修改：** 生成器只能添加新文件和类（基本是 partail 装饰的类或方法），不能修改或删除已存在的代码

根据微软描述：源生成器旨在启用编译时元编程,即可在编译时创建并添加到编译中的代码。源生成器在运行前能够读取编译内容,并访问任何附加文件,使生成器能够反省用户的
C#代码和发电机特定文件。生成器创建一个管道,从基础输入源开始,然后将其映射到他们希望生成的输出。越是存在曝光且可精确且可等化的状态,编译器越早能够切断更改并重
用相同的输出。
工作示意图：[https://learn.microsoft.com/en-us/dotnet/csharp/roslyn-sdk/media/source-generators/source-generator-visualization.png]

### 1.2 关键收益

1. **提升运行时效率：** 在编译时就提前运算慢速的动态任务，比如，类似通过反射再汇编的任务
2. **原生 AOT 支持：** 因为生成器释放的是标准的 C# 代码，在编译完成以前，Ahead-of-Time(AOT) 编译器能安全地优化它
3. **减少重复的样本代码：** 能让用户避免维护大量重复代码和文件
4. **及时回馈：** 因为生成器在编译器内运行，新代码可以马上显示在 IDE 的智能代码补全 (IntelliSense) 里

### 1.3 使用场景

- JSON 序列化
- 编译时优化正则表达式
- 对象映射
- 依赖注入
- 高性能日志

### 1.4 不适用场景

微软声明有 2 个主要领域不适用源生成器：

1. 添加语言特性：用源生成器添加新语言特性违反模式，因为语言应该原生地持续进化和添加新特性，用源生成器做这样的行为会导致与编译器不兼容。具体说来，允许 .NET
开发者为该语言添加新功能,这可能带来功能相互竞争、需求混乱以及某些 .NET 编译器与该功能不兼容的可能性
2. 代码重写：用户在其程序集中执行了许多后期处理任务都可以广义定义为“代码重写”，包括但不限于：
   - 优化 Optimization
   - 日志注入 Logging injection
   - 中间语言编织 IL Weaving
   - 调用的重写 Call site re-writing
     尽管这些技术有许多有价值的应用场景，但它们并不符合源生成的概念。根据定义，它们是**代码变更**操作，而源生成器的提议明确排除了这些操作

## 2. 示例项目

本项目使用最新的 Rosln API(version > 4.10.0)以及 .NET 9 以上的 IncrementalGenerator 增量生成器

**IncrementalGenerator 定义：** 增量生成器在设计和编译阶段执行，只对发生变化的部分重新生成代码，未受影响的部分直接复用，直接提高整
体性能。

### 2.1 创建项目

注意：*本项目在 WSL(Ubuntu) 里构建，在 bash 终端里执行命令，与在 Windows 11 里 PowerShell 在操作上大同小异*

按顺序在终端执行以下命令：

1. dotnet new sln -n IncremSourceGenEx
2. donnet new weabapi -n CheckPhoneNumber
3. dotnet sln add CheckPhoneNumber
4. dotnet new classlib -f netstandard2.0 -n SourceGenerator
5. dotnet sln add SourceGenerator
6. dotnet new classlib -f netstandard2.0 -n SourceGenSharedLib
7. dotnet sln add SourceGenSharedLib

源生成器强制使用 netstandard2.0 框架。

开始写代码前，先配置项目；修改 SourceGenerator.csproj 和 SourceGenSharedLib.csproj 内容为：

```
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>netstandard2.0</TargetFramework>
    <LangVersion>latest</LangVersion>
    <Nullable>enable</Nullable>
    <EnforceExtendedAnalyzerRules>true</EnforceExtendedAnalyzerRules>
    <IsRoslynComponent>true</IsRoslynComponent>
    <IncludeBuildOutput>false</IncludeBuildOutput>
  </PropertyGroup>

</Project>
```

接着，在 SourceGenerator.csproj 的 Project Tag 里继续添加如下内容：

```
  <ItemGroup>
    <PackageReference Include="Microsoft.CodeAnalysis.Analyzers" Version="*">
      <PrivateAssets>all</PrivateAssets>
      <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
    </PackageReference>
    <PackageReference Include="Microsoft.CodeAnalysis.CSharp" Version="*" />
    <PackageReference Include="PolySharp" Version="*">
      <PrivateAssets>all</PrivateAssets>
      <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
    </PackageReference>
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\SourceGenSharedLib\SourceGenSharedLib.csproj" OutputItemType="Analyzer" />
  </ItemGroup>
```

这个语句

```
    <LangVersion>latest</LangVersion>
```

保证使用最新的语言特性，如果没有的话，netStandard2.0 的目标框架默认使用 C# 7.3，即使当前使用的是新的 .NET SDK。特别是代码中将会
出现的 `namespace XXXXX.XXXX;` 是从 C# 10 才开始引入的，会出现编译错误。

`<EnforceExtendedAnalyzerRules>true</EnforceExtendedAnalyzerRules>` 保证生成器使用推荐规则

`<IsRoslynComponent>true</IsRoslynComponent>` 使项目行为符合生成器，适配 Roslyn 编译器，并能被调试

`<IncludeBuildOutput>false</IncludeBuildOutput>` 不包含在编译输出中，因为生成器应该只在编译时

最后的共享项目的 `OutputItemType=”Analyzer”` 配置让生成器在生成过程中能访问它。

给 CheckPhoneNumber.csproj 添加配置

```
<EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>
<CompilerGeneratedFilesOutputPath>.GeneratedFiles</CompilerGeneratedFilesOutputPath>
```

这两个选项是允许生成器生成的文件被写入文件系统。
最后，添加项目引用

```
  <ItemGroup>
   <ProjectReference Include="../SourceGenSharedLib/SourceGenSharedLib.csproj" />
    <ProjectReference Include="../SourceGenerator/SourceGenerator.csproj" ReferenceOutputAssembly="false" OutputItemType="Analyzer" />
  </ItemGroup>
```

因为编译后不需要生成器汇编输出，Webapi 设置`ReferenceOutputAssembly="false"`。

### 2.2 添加生成目标

设计一个简单的类 PhoneNumNormalizer.cs

```csharp
namespace CheckPhoneNumber;

public partial class PhoneNumNormalizer
{
    public string CountryCode { get; set; } = string.Empty;
    public string AreaCode { get; set; } = string.Empty;
    public string PhoneNumber { get; set; } = string.Empty;
}
```

接下来，我们为这个简单类生成正则化检查方法，生成国际标准格式，显示所属国家等方法和功能。 首先，必须注意的是这种类一定要标记为 partial ，因为我们只能
向现有类添加功能，这个标记表明这个类的很多代码可能在不同的文件里。

### 2.3 配置增量生成器

前面的基本准备工作完成后，我们进入核心过程。

#### 2.3.1 模板骨架

在 SourceGenerator 项目里，添加标准代码。 先新建 PhoneNumNormGenerator.cs 类 （可以直接把 Class1.cs 改名），此类包含如下代码:

```csharp
using System;
using Microsoft.CodeAnalysis;

namespace SourceGenerator;

[Generator]
public class PhoneNumNormGenerator : IIncrementalGenerator
{
    public void Initialize(IncrementalGeneratorInitializationContext context)
    {
        IncrementalValuesProvider<ClassDeclarationSyntax> phoneNumNormClassesProvider = context
            .SyntaxProvider.CreateSyntaxProvider(
                predicate: (SyntaxNode node, CancellationToken cancellationToken) =>
                {
                    return node is ClassDeclarationSyntax classDeclaration &&
                        classDeclaration.Identifier.ToString() == "PhoneNumNormalizer";
                },
                transform: (GeneratorSyntaxContext gsc, CancellationToken cancellationToken) =>
                {
                    var classDeclaration = (ClassDeclarationSyntax)gsc.Node;
                    return classDeclaration;
                }
            );

        context.RegisterSourceOutput(phoneNumNormClassesProvider, (sourceProductionContext, phoneNumNormClass)
            => ExecGen(phoneNumNormClass, sourceProductionContext));
    }

    public void ExecGen(ClassDeclarationSyntax phoneNumNormClass, SourceProductionContext spContext)
    {

    }
}
```

这是最初始的骨架，注意 2 点： 1. 此类用 `[Generator]` 属性装饰器；2. 此类必须实现 IIncrementalGenerator 接口的
唯一方法 `Initialize`。

我们需要实现这个方法里必须的增量生成器初始化上下文的提供者（provider），以调用底层的资源。基本有这些提供者：

- 编译提供者 CompilationProvider
- 语法提供者 SyntaxProvider
- 解析选项提供者 ParseOptionsProvider
- 额外文本提供者 AdditionalTextsProvider
- 元数据引用提供者 MetadataReferencesProvider
- 分析者配置提供者 AnalyzerConfigOptionsProvider

这里我们使用 CompilationProvider（可以访问与整个编译相关的数据）和 SyntaxProvider（访问语法树来分析，转换和选择工作节点）。

写 `IncrementalValuesProvider` 方法名时，注意中间是 `Values` 不是 `Value`，它们是不同的方法，后面内容再述。

`SyntaxProvider.CreateSyntaxProvider()` 方法接受 2 个参数：1. `predicate`，谓词 —— 接收输入，返回
bool 的筛选条件函数； 2. `transform`, 转换 —— 负责把 `predicate` 筛选出来的语法/语义节点，加工转换成后续增量生成器所需
的轻量模型数据。

`predicate` 的第一个参数是语法节点(`SyntaxNode`)，第二个参数是取消令牌(`CancellationToken`)。 取消令牌在异步任
务里常见且必要，用以在必要时中止任务。

`transform` 接收的第一个参数是接收过滤后的上下文，基本上就是节点和元数据。 必须要强制转换为 `ClassDeclarationSyntax` ，
因为 `SyntaxContext` 上下文需要明确知道传过来的是类声明，后续才能正确拆解出类成员，方法体等。

最后，`CreateSyntaxProvider` 返回增量管道提供者。 `IncrementalValuesProvider<T>` 是集合/多值流，常见来
源于 `SyntaxProvider`，下游可以用 `.Select()` `.Where()` `.SelectMany()` 转换，在注册源代码方法 `context.RegisterSourceOutpu()`
时，每个元素单独触发一次回调，按集合中单个元素 T 缓存与失效，意味着只会重新计算发生变化的那个 T。 而 `IncrementalValueProvider<T>`
是单值，常来源于 `CompilationProvider`, `ParseOptionsProvider` 等算出的单值。 在注册源代码方法中，单值变化时触发一次回调。

我们有了目标类型，过滤掉不需要的信息，接着用自定义的执行方法 `ExecGen()` 生成源码。

#### 2.3.2 自定义生成源码

这个自定义的方法接受 2 个参数：因为我们要用代码补全完成这个类 `PhoneNumNormalizer` ，所以第一个参数是类声明语法；第二个参数是在源码输
出阶段（`RegisterSourceOutput` 回调）传入的上下文对象，负责把生成的源文件提交给编译器。

```csharp
    public void ExecGen(ClassDeclarationSyntax phoneNumNormClass, SourceProductionContext spContext)
    {
        var phoneNumNormClassMembers = phoneNumNormClass.Members;

        // 检查方法是否存在
        var checkLegitMethod = phoneNumNormClassMembers.FirstOrDefault(
            member => member is MethodDeclarationSyntax method && method.Identifier.Text == "CheckLegit");
        var normalizeMethod = phoneNumNormClassMembers.FirstOrDefault(
            member => member is MethodDeclarationSyntax method && method.Identifier.Text == "Normalize");

        // 用高效的 StringBuilder 构建源代码
        StringBuilder genClassBuilder = new();

        // 取得语法树 root 和 Using 语句
        foreach (var usingStatements in phoneNumNormClass.SyntaxTree.GetCompilationUnitRoot().Usings)
            genClassBuilder.AppendLine(usingStatements.ToString());
        // 添加空行
        genClassBuilder.AppendLine();

        // 取得命名空间名称节点
        SyntaxNode? current = phoneNumNormClass.Parent;
        while (current is not null and not NamespaceDeclarationSyntax
            and not FileScopedNamespaceDeclarationSyntax)
        {
            current = current.Parent;
        }

        // 要提取两种可能的命名空间类型其中之一
        string? namespaceName = current switch
        {
            NamespaceDeclarationSyntax ns => ns.Name.ToString(),
            FileScopedNamespaceDeclarationSyntax fsns => fsns.Name.ToString(),
            _ => null
        };

        if (!string.IsNullOrEmpty(namespaceName))
        {
            genClassBuilder.AppendLine($"namespace {namespaceName};");
            genClassBuilder.AppendLine();
        }

        // 提取类声明
        genClassBuilder.AppendLine($"{phoneNumNormClass.Modifiers} class {phoneNumNormClass.Identifier}");
        genClassBuilder.AppendLine("{");
        
        // 提取方法，如果方法不存在，就直接添加
        if (checkLegitMethod is null)
        {
            genClassBuilder.AppendLine(
                """
                public bool CheckLegit(string numString)
                {
                    Regex phoneRegex = new Regex(@"^\+?[1-9]\d{1,14}$", RegexOptions.Compiled);
                    if (string.IsNullOrWhiteSpace(numString)) return false;
                    return phoneRegex.IsMatch(numString.Trim());
                }
                """
            );
        }

        if (normalizeMethod is null)
        {
            genClassBuilder.AppendLine(
                """
                public string? Normalize(string input)
                {
                    if (string.IsNullOrWhiteSpace(input)) return null;

                    var trimmed = input.Trim();

                    bool hasPlus = trimmed.StartsWith("+");

                    var digits = Regex.Replace(trimmed, @"[^\d]", "");

                    if (digits.Length == 0) return null;

                    if (!hasPlus && digits.StartsWith("00"))
                    {
                        digits = digits.Substring(2);
                        hasPlus = true;
                    }

                    if (digits.Length < 7 || digits.Length > 15) return null;

                    return "+" + digits;
                }
                """
            );
        }

        // 添加最后花括号
        genClassBuilder.AppendLine("}");

        spContext.AddSource("PhoneNumNormalizer.Generated.cs", genClassBuilder.ToString());
    }
```

代码 247 行开始有一个取得命名空间的部分，这里注意到我们使用 `NamespaceDeclarationSyntax` 和 `FileScopedNamespaceDeclarationSyntax`
两种类型，来取得正确的命名空间的名称。在 Roslyn 语法树中，两者都继承自 `BaseNamespaceDeclarationSyntax`, 分别对应
C# 中的传统块级命名空间和 C# 10 引入的文件作用域命名空间。核心区别对比：

| | `NamespaceDeclarationSyntax` | `FileScopedNamespaceDeclarationSyntax` |
| ------ | ---------------------------- | -------------------------------------- |
| 语法形式 | `namespace Foo { ... }` | `namespace Foo;` |
| 引入版本 | C# 1.0 开始支持 | C# 10 开始支持 |
| 作用域 | 仅限 `{ ... }` 内部；同一文件可以声明多个或者嵌套命名空间 | 作用于文件剩余的所有内容；一个文件最多一个，不能嵌套 |

两者因为都是派生自 `BaseNamespaceDeclarationSyntax` ，因此在大部分场景行为一致。 我们取得命名空间的方式可以保证不遗漏。

#### 2.3.3 开始构建

这个阶段的文件准备好了，我们开始 `dotnet build` ，不出所料，编译出错了：

```
SourceGenSharedLib netstandard2.0 succeeded (1.8s) → SourceGenSharedLib/bin/Debug/netstandard2.0/SourceGenSharedLib.dll
SourceGenerator netstandard2.0 succeeded (2.0s) → SourceGenerator/bin/Debug/netstandard2.0/SourceGenerator.dll
CheckPhoneNumber net10.0 succeeded with 1 warning(s) (5.0s) → CheckPhoneNumber/bin/Debug/net10.0/CheckPhoneNumber.dll
  CSC : warning CS9057: Analyzer assembly '/home/vbuser/workspace/PracticeArena/SourceGeneratorEx/SourceGenerator/bin/Debug/netstandard2.0/SourceGenerator.dll' cannot be used because it references version '5.12.0.0' of the compiler, which is newer than the currently running version '5.0.0.0'.
```

我觉得可能这几个包都比较新，没有一起协同进化，可以理解。 我们首先检查 `dotnet --info`；我的环境里，`Version: 10.0.115`，
接着，按照提示，我们修改 `SourceGenerator.csproj` ，把原来的两行

```
    <PackageReference Include="Microsoft.CodeAnalysis.Analyzers" Version="*">
    ...
    <PackageReference Include="Microsoft.CodeAnalysis.CSharp" Version="*" />
```

改为（把 * 改为目前最适合修正编译中错误描述的版本）：

```
    <PackageReference Include="Microsoft.CodeAnalysis.Analyzers" Version="5.12.0">
    ...
    <PackageReference Include="Microsoft.CodeAnalysis.CSharp" Version="5.0.0" />
```

接着执行 `dotnet clean`，`dotnet restore`；再 `dotnet build`。 现在出现新的错误，都集中在生成的 `PhoneNumNormalizer.Generated.cs`
文件里： 有 2 类错误，1 是自动生成的代码中需要显式的 `#nullable` 修饰，2 是 Regex 命名空间缺失。 下面我们试着修复它们。

#### 2.3.4 修正 BUG

首先，我们在生成文件的起始位置，就是在 `StringBuilder genClassBuilder = new();` 后加一行 `#nullable enable`，
原因是项目级的 `<Nullable>enable</Nullable>` 设置不会作用于生成的源文件。 接着，再加一行 `using System.Text.RegularExpressions;`。

```csharp
        // 允许 null
        genClassBuilder.AppendLine("#nullable enable");
        // 引用 Regex
        genClassBuilder.AppendLine("using System.Text.RegularExpressions;");
```

`dotnet clean`，`dotnet restore`，再 `dotnet build`，现在编译通过了。 编译完成后，我们可以查看如下文件内容：
`CheckPhoneNumber/.GeneratedFiles/SourceGenerator/SourceGenerator.PhoneNumNormGenerator/PhoneNumNormalizer.Generated.cs`，
应该已经正确生成了。

### 2.4 API 测试

我们用 WebApi 项目 —— CheckPhoneNumber 来测试生成的代码。先把该项目的 `Program.cs` 简化成这样：

```csharp
var builder = WebApplication.CreateBuilder(args);

// Add services to the container.
// Learn more about configuring OpenAPI at https://aka.ms/aspnet/openapi
builder.Services.AddOpenApi();

var app = builder.Build();

// Configure the HTTP request pipeline.
if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
}

app.UseHttpsRedirection();

app.Run();
```

在 `app.UseHttpsRedirection()` 后面添加测试代码：

```csharp
// 添加端点
app.MapGet("/test1", () =>
{
    PhoneNumNormalizer normalizer1 = new()
    {
        PhoneNumber = "90349328822332"
    };

    if (normalizer1.CheckLegit(normalizer1.PhoneNumber))
        Console.WriteLine($"{normalizer1.PhoneNumber} 是合法电话号码。");
    else
        Console.WriteLine($"{normalizer1.PhoneNumber} 是非法电话号码。");
});
```

`dotnet run` 这个项目后，记住运行时终端显示信息 `Now listening on: http://localhost:xxxx` 里的端口，
打开浏览器，在地址栏输入 `http://localhost:xxxx`，运行终端里会显示这个是合法电话号码。

为了在浏览器里显示信息，我们可以给该项目添加 `Swashbuckle.AspNetCore` 软件包。在软件包引用 `Microsoft.AspNetCore.OpenApi`
的条目下方添加引用：

```
    <PackageReference Include="Swashbuckle.AspNetCore" Version="10.3.1" />
```

在解决方案目录下，执行 `dotnet restore`，接着修改 `Program.cs` 内容为：

```csharp
using CheckPhoneNumber;

var builder = WebApplication.CreateBuilder(args);

// Add services to the container.
// Learn more about configuring OpenAPI at https://aka.ms/aspnet/openapi
builder.Services.AddOpenApi();

var app = builder.Build();

// Configure the HTTP request pipeline.
if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
    app.UseSwaggerUI(options =>
    {
        options.SwaggerEndpoint("/openapi/v1.json", "v1");
    });
}

app.UseHttpsRedirection();

// 添加端点
app.MapGet("/test1", () =>
{
    PhoneNumNormalizer normalizer1 = new()
    {
        PhoneNumber = "90349328822332"
    };

    string response = string.Empty;
    if (normalizer1.CheckLegit(normalizer1.PhoneNumber))
        response = $"{normalizer1.PhoneNumber} 是合法电话号码。";
    else
        response = $"{normalizer1.PhoneNumber} 是非法电话号码。";

    return response;
});

await app.RunAsync();
```

`dotnet run` CheckPhoneNumber 项目，同样在浏览器地址栏输入 `http://localhost:xxxx`，页面会显示
`90349328822332 是合法电话号码。`。

### 2.5 添加日志

在前面的设计，构建，直到最终输出，我们很幸运，基本上 BUG 不多，也容易解决。 但随着代码增加，复杂度增加，错误必将发生。同时，生成源码是在编译时运行的，我
们不能用传统的方式，在终端输出日志来捕获意外和显示日志。 取而代之，我们可以把日志存入文件。

现在 `SourceGenSharedLib` 终于派上用场，我们将在项目里构造一个简单的日志类。把该项目下自动生成的 `Class1.CS` 改名为 `GenLogging`，
添加如下代码：

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using System.IO;
using System;

namespace SourceGenSharedLib;

public class GenLogging
{
    private static LoggingLevel _loggingLevel = LoggingLevel.Info;
    private static readonly List<string> _logMessages = [];
    private static string? logFilePath;
    private static readonly object _lock = new();

    public static LoggingLevel GetLoggingLevel() => _loggingLevel;

    public static void SetLoggingLevel(LoggingLevel level) => _loggingLevel = level;

    public static void SetLogFilePath(string filePath) => logFilePath = filePath;

    public static async Task SetLogMessage(string message, LoggingLevel loggingLevel = LoggingLevel.Info)
    {
        lock (_lock)
        {
            try
            {
                if (string.IsNullOrEmpty(logFilePath)) return;

                if (!File.Exists(logFilePath))
                {
                    throw new Exception("logs file not exists");
                }

                string logMsg = loggingLevel switch
                {
                    LoggingLevel.Trace => "[+](Trace): ",
                    LoggingLevel.Info => "[+](Info): ",
                    LoggingLevel.Debug => "[+](Debug): ",
                    LoggingLevel.Warning => "[+](Warning): ",
                    LoggingLevel.Error => "[+](Error): ",
                    _ => "[+](Unkown): "
                } + message + "\n";

                File.AppendAllText(logFilePath, logMsg);
                _logMessages.Add(logMsg);
            }
            catch (Exception ex)
            {
                if (logFilePath is null)
                {
                    throw new Exception("File not found or created failed.");
                }
                throw new Exception($"Exception occured: {ex.Message}");
            }
        }
    }
}

public enum LoggingLevel
{
    Trace, Debug, Info, Warning, Error
}
```

其中的锁对象是必要的，保证只有一个实例记录日志，让多线程程序只能操作同一个文件。

接着，我们给原来的生成源代码的方法中加上捕获方法和日志。 修改 PhoneNumNormGenerator.cs 为：

```csharp
using System;
using System.Linq;
using System.Text;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp;
using Microsoft.CodeAnalysis.CSharp.Syntax;
using SourceGenSharedLib;

namespace SourceGenerator;

[Generator]
public class PhoneNumNormGenerator : IIncrementalGenerator
{
    public void Initialize(IncrementalGeneratorInitializationContext context)
    {
        IncrementalValuesProvider<ClassDeclarationSyntax> phoneNumNormClassesProvider = context
            .SyntaxProvider.CreateSyntaxProvider(
                predicate: (SyntaxNode node, CancellationToken cancellationToken) =>
                {
                    return node is ClassDeclarationSyntax classDeclaration &&
                        classDeclaration.Identifier.ToString() == "PhoneNumNormalizer";
                },
                transform: (GeneratorSyntaxContext gsc, CancellationToken cancellationToken) =>
                {
                    var classDeclaration = (ClassDeclarationSyntax)gsc.Node;
                    return classDeclaration;
                }
            );

        context.RegisterSourceOutput(phoneNumNormClassesProvider, async (sourceProductionContext, phoneNumNormClass)
            => await ExecGen(phoneNumNormClass, sourceProductionContext));
    }

    public async Task ExecGen(ClassDeclarationSyntax phoneNumNormClass, SourceProductionContext spContext)
    {
        try
        {
            // Windows 系统，绝对路径类似："C:\\paht1\\path2\\"
            // Linux 系统，绝对路径类似：“/home/user1/logpath/"
            GenLogging.SetLogFilePath("绝对路径/logs.txt");
            await GenLogging.SetLogMessage($"\n Start logging at: {DateTime.UtcNow.ToLongTimeString()}");

            var phoneNumNormClassMembers = phoneNumNormClass.Members;
            await GenLogging.SetLogMessage($"phoneNumNormClass 有 {phoneNumNormClassMembers.Count} 个成员。");

            // 检查方法是否存在
            var checkLegitMethod = phoneNumNormClassMembers.FirstOrDefault(
                member => member is MethodDeclarationSyntax method && method.Identifier.Text == "CheckLegit");
            var normalizeMethod = phoneNumNormClassMembers.FirstOrDefault(
                member => member is MethodDeclarationSyntax method && method.Identifier.Text == "Normalize");
            await GenLogging.SetLogMessage("检查和确认 phoneNumNormClass 的方法。");

            // 用高效的 StringBuilder 构建源代码
            StringBuilder genClassBuilder = new();
            // 允许 null
            genClassBuilder.AppendLine("#nullable enable");
            // 引用 Regex
            genClassBuilder.AppendLine("using System.Text.RegularExpressions;");

            // 取得语法树 root 和 Using 语句
            foreach (var usingStatements in phoneNumNormClass.SyntaxTree.GetCompilationUnitRoot().Usings)
            {
                genClassBuilder.AppendLine(usingStatements.ToString());
                await GenLogging.SetLogMessage($"生成 using 声明 {usingStatements.ToString()}");
                usingStatementsCount++;
            }
            
            // 添加空行
            genClassBuilder.AppendLine();

            // 取得命名空间名称节点
            SyntaxNode? current = phoneNumNormClass.Parent;
            while (current is not null and not NamespaceDeclarationSyntax
                and not FileScopedNamespaceDeclarationSyntax)
            {
                current = current.Parent;
            }

            // 要提取两种可能的命名空间类型其中之一
            string? namespaceName = current switch
            {
                NamespaceDeclarationSyntax ns => ns.Name.ToString(),
                FileScopedNamespaceDeclarationSyntax fsns => fsns.Name.ToString(),
                _ => null
            };

            if (!string.IsNullOrEmpty(namespaceName))
            {
                genClassBuilder.AppendLine($"namespace {namespaceName};");
                genClassBuilder.AppendLine();
                await GenLogging.SetLogMessage($"生成命名空间 {namespaceName}");
            }
            else
            {
                await GenLogging.SetLogMessage("命名空间缺失", LoggingLevel.Error);
            }

            // 提取类声明
            genClassBuilder.AppendLine($"{phoneNumNormClass.Modifiers} class {phoneNumNormClass.Identifier}");
            await GenLogging.SetLogMessage($"生成类： {phoneNumNormClass.Modifiers} class {phoneNumNormClass.Identifier}");
            genClassBuilder.AppendLine("{");

            // 提取方法，如果方法不存在，就直接添加
            if (checkLegitMethod is null)
            {
                genClassBuilder.AppendLine(
                    """
                public bool CheckLegit(string numString)
                {
                    Regex phoneRegex = new Regex(@"^\+?[1-9]\d{1,14}$", RegexOptions.Compiled);
                    if (string.IsNullOrWhiteSpace(numString)) return false;
                    return phoneRegex.IsMatch(numString.Trim());
                }
                """
                );
            }

            if (normalizeMethod is null)
            {
                genClassBuilder.AppendLine(
                    """
                public string? Normalize(string input)
                {
                    if (string.IsNullOrWhiteSpace(input)) return null;

                    var trimmed = input.Trim();

                    bool hasPlus = trimmed.StartsWith("+");

                    var digits = Regex.Replace(trimmed, @"[^\d]", "");

                    if (digits.Length == 0) return null;

                    if (!hasPlus && digits.StartsWith("00"))
                    {
                        digits = digits.Substring(2);
                        hasPlus = true;
                    }

                    if (digits.Length < 7 || digits.Length > 15) return null;

                    return "+" + digits;
                }
                """
                );
            }
            await GenLogging.SetLogMessage("生成所有方法");
            // 添加最后花括号
            genClassBuilder.AppendLine("}");

            spContext.AddSource("PhoneNumNormalizer.Generated.cs", genClassBuilder.ToString());
            await GenLogging.SetLogMessage("生成源码完毕");
            await GenLogging.SetLogMessage($"\n End logging at: {DateTime.UtcNow.ToLongTimeString()}");
        }
        catch (Exception ex)
        {
            throw new Exception($"生成源代码异常，信息：{ex.Message}");
        }
    }
}
```

因为我们的日志类是异步方法生成日志，所以修改 `ExecGen` 方法为异步方法。 接着把原来的生成逻辑放入 `try` 代码块，注意 `SetLogFilePath`
要现在系统里先建好文件。 注意，在生成源代码的逻辑中操作文件是不允许的，所以为了简化演示逻辑，直接使用硬编码。

### 2.6 完成总结

通过本次演练，我们完整搭建了一个基于 Roslyn `IIncrementalGenerator` 的增量源生成器解决方案，并跑通了从代码分析、源码生成到
`Web API` 集成测试与编译期日志记录的全流程。

#### 2.6.1 整体架构回顾

整个示例由三个职责清晰的项目组成：

- **`CheckPhoneNumber`（消费端 Web API 项目）**：定义标记为 `partial` 的目标类 `PhoneNumNormalizer`，
  并通过 `OutputItemType="Analyzer"` 与 `ReferenceOutputAssembly="false"` 引用生成器，在运行时直接调
  用编译期生成的 `CheckLegit` 等方法。
- **`SourceGenerator`（增量源生成器项目）**：实现 `IIncrementalGenerator` 接口，利用 `SyntaxProvider.CreateSyntaxProvider`
过滤并提取目标类语法节点，再通过 `RegisterSourceOutput` 拼接并提交 `.Generated.cs` 源码文件。
- **`SourceGenSharedLib`（共享库项目）**：作为公共依赖存放辅助工具（如示例中的 `GenLogging`），供生成器在编译阶段复用。

#### 2.6.2 实战关键点与避坑指南

1. **项目配置与框架约束**：源生成器项目必须以 `netstandard2.0` 为目标框架；为使用现代 C# 语法（如文件作用域命名空间、原始字符串字面
   量），需显式配置 `<LangVersion>latest</LangVersion>`，同时配合 `<IsRoslynComponent>true</IsRoslynComponent>`、
   `<EnforceExtendedAnalyzerRules>true</EnforceExtendedAnalyzerRules>` 和
   `<IncludeBuildOutput>false</IncludeBuildOutput>` 规范生成器打包与编译行为。
2. **Roslyn 包版本对齐**：`Microsoft.CodeAnalysis.CSharp` 的版本不能高于当前主机 .NET SDK 内置的编译器版
   本，否则会触发 `CS9057` 警告导致生成器无法加载。将 `Version="*"` 固定为与本地 SDK 匹配的精确版本是解决该问题的关键。
3. **生成文件的独立性**：项目级别的 `<Nullable>enable</Nullable>` 不会自动延伸到生成的源文件中，因此需要在生成代码的顶部显
   式写入 `#nullable enable` 及所需的 `using` 指令；提取命名空间时也应同时兼容 `NamespaceDeclarationSyntax`
   与 `FileScopedNamespaceDeclarationSyntax`。
4. **查看生成结果**：在消费端开启 `<EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>`
与 `<CompilerGeneratedFilesOutputPath>`，可以将编译产物落盘，方便直接检查生成代码的结构与语法。

#### 2.6.3 生产实践建议与进阶方向

- **尽量保持生成器纯函数化与同步执行**：本演练为了直观演示编译期运行过程，在 `SourceGenSharedLib` 中引入了异步文件日志（实际落地为
  `Action` 委托里的 `async` 调用）。但在正式项目中，生成器分析与输出阶段应避免文件 I/O 等副作用，并保持同步执行；若需反馈错误或提示信息，推
  荐使用 `SourceProductionContext.ReportDiagnostic(...)` 在 IDE 和编译输出中直接报告诊断信息。
- **使用特性驱动与轻量模型**：将目前按类名硬编码的匹配方式升级为自定义 `[Attribute]` 配合 `SyntaxProvider.ForAttributeWithMetadataName(...)`，
并将 `transform` 的返回值从完整的 `ClassDeclarationSyntax` 替换为仅包含必要字段的值类型或 `record` 模型，能真正发挥增量生成器的缓存裁剪能力。
- **完善测试覆盖**：后续可以引入 Roslyn 测试工具（如 `CSharpGeneratorDriver`）为源生成器编写单元测试，以替代手工构建和日志排查。
