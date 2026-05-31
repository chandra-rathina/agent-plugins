# SAM Template — Hello World

This is the base SAM template for the Hello World plugin. Replace the placeholder values
(`<RUNTIME>`, `<HANDLER>`, `<CODE_URI>`) with the runtime-specific values from each language
reference file.

## `template.yaml`

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Transform: AWS::Serverless-2016-10-31
Description: Hello World API endpoint on AWS Lambda and API Gateway

Globals:
  Function:
    Timeout: 10
    MemorySize: 128

Resources:
  HelloWorldFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: <CODE_URI>
      Handler: <HANDLER>
      Runtime: <RUNTIME>
      Architectures:
        - x86_64
      Events:
        HelloWorldApi:
          Type: HttpApi
          Properties:
            Path: /hello
            Method: get

Outputs:
  HelloWorldApiUrl:
    Description: "API Gateway endpoint URL"
    Value: !Sub "https://${ServerlessHttpApi}.execute-api.${AWS::Region}.amazonaws.com/hello"
  HelloWorldFunction:
    Description: "Hello World Lambda Function ARN"
    Value: !GetAtt HelloWorldFunction.Arn
```

## Runtime-Specific Values

| Language   | Runtime           | Handler                                            | CodeUri              |
| ---------- | ----------------- | -------------------------------------------------- | -------------------- |
| Python     | `python3.12`      | `app.lambda_handler`                               | `hello_world/`       |
| Node.js    | `nodejs22.x`      | `app.lambdaHandler`                                | `hello-world/`       |
| TypeScript | `nodejs22.x`      | `dist/app.lambdaHandler`                           | `hello-world/`       |
| Java       | `java21`          | `helloworld.App::handleRequest`                    | `HelloWorldFunction` |
| Go         | `provided.al2023` | `bootstrap`                                        | `hello-world/`       |
| .NET       | `dotnet8`         | `HelloWorld::HelloWorld.Function::FunctionHandler` | `src/HelloWorld/`    |
| Ruby       | `ruby3.3`         | `app.lambda_handler`                               | `hello_world/`       |
| Rust       | `provided.al2023` | `bootstrap`                                        | `hello_world/`       |

## Deployment

```bash
# First-time deploy (interactive)
sam build
sam deploy --guided

# Subsequent deploys
sam build
sam deploy
```

After deployment, `sam deploy --guided` writes a `samconfig.toml` file so that subsequent runs
use the same stack name, region, and S3 bucket without prompting.

## Sample `events/event.json`

```json
{
  "queryStringParameters": {
    "language": "spanish"
  },
  "requestContext": {
    "http": {
      "method": "GET"
    }
  }
}
```
