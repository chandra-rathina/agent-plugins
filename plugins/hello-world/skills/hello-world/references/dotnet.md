# Hello World Lambda Handler — .NET

Runtime: `dotnet8`
Handler: `HelloWorld::HelloWorld.Function::FunctionHandler`
CodeUri: `src/HelloWorld/`

## Directory Layout

```
hello-world/
├── template.yaml
└── src/
    └── HelloWorld/
        ├── HelloWorld.csproj
        └── Function.cs
```

## Handler Code (`Function.cs`)

```csharp
using Amazon.Lambda.Core;
using Amazon.Lambda.APIGatewayEvents;
using System.Text.Json;

[assembly: LambdaSerializer(typeof(Amazon.Lambda.Serialization.SystemTextJson.DefaultLambdaJsonSerializer))]

namespace HelloWorld;

/// <summary>Hello World Lambda handler — .NET 8.</summary>
public class Function
{
    private static readonly Dictionary<string, string> Greetings = new(StringComparer.OrdinalIgnoreCase)
    {
        ["english"]    = "Hello, World!",
        ["spanish"]    = "¡Hola, Mundo!",
        ["french"]     = "Bonjour, le Monde !",
        ["german"]     = "Hallo, Welt!",
        ["italian"]    = "Ciao, Mondo!",
        ["portuguese"] = "Olá, Mundo!",
        ["japanese"]   = "こんにちは、世界！",
        ["chinese"]    = "你好，世界！",
        ["korean"]     = "안녕하세요, 세계!",
        ["arabic"]     = "مرحبا بالعالم!",
        ["hindi"]      = "नमस्ते, दुनिया!",
        ["russian"]    = "Привет, мир!",
    };

    public APIGatewayHttpApiV2ProxyResponse FunctionHandler(
        APIGatewayHttpApiV2ProxyRequest request,
        ILambdaContext context)
    {
        request.QueryStringParameters?.TryGetValue("language", out var lang);
        var language = string.IsNullOrEmpty(lang) ? "english" : lang.ToLowerInvariant();

        if (!Greetings.TryGetValue(language, out var message))
        {
            var errorBody = JsonSerializer.Serialize(new
            {
                error = "Unsupported language",
                supported = Greetings.Keys,
            });
            return new APIGatewayHttpApiV2ProxyResponse
            {
                StatusCode = 400,
                Headers = new Dictionary<string, string> { ["Content-Type"] = "application/json" },
                Body = errorBody,
            };
        }

        var body = JsonSerializer.Serialize(new { message, language, runtime = "dotnet8" });
        return new APIGatewayHttpApiV2ProxyResponse
        {
            StatusCode = 200,
            Headers = new Dictionary<string, string> { ["Content-Type"] = "application/json" },
            Body = body,
        };
    }
}
```

## `HelloWorld.csproj`

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <GenerateRuntimeConfigurationFiles>true</GenerateRuntimeConfigurationFiles>
    <AWSProjectType>Lambda</AWSProjectType>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Amazon.Lambda.Core" Version="2.2.0" />
    <PackageReference Include="Amazon.Lambda.APIGatewayEvents" Version="2.7.0" />
    <PackageReference Include="Amazon.Lambda.Serialization.SystemTextJson" Version="2.4.1" />
  </ItemGroup>
</Project>
```

## SAM Template (`template.yaml`)

See [sam-template.md](sam-template.md) for the base template. Substitute:

- `Runtime: dotnet8`
- `Handler: HelloWorld::HelloWorld.Function::FunctionHandler`
- `CodeUri: src/HelloWorld/`

## Local Testing

```bash
sam build
sam local invoke HelloWorldFunction --event events/event.json
```
