---
name: hello-world
description: >
  Create a Hello World API endpoint on AWS Lambda and API Gateway in a chosen programming language.
  Triggers on phrases like: hello world endpoint, hello world API, create a simple Lambda endpoint,
  print hello world from an API, hello world in Python/Node.js/TypeScript/Java/Go/Rust/.NET/Ruby,
  getting started Lambda endpoint, first Lambda function, simple REST endpoint on AWS.
metadata:
  tags: [hello-world, lambda, api-gateway, getting-started, aws]
---

# Hello World API Endpoint on AWS

Create a Hello World HTTP endpoint backed by AWS Lambda and Amazon API Gateway in any supported
runtime. The endpoint accepts an optional `language` query parameter and responds with
"Hello, World!" (or its equivalent) in the requested language.

## Supported Runtimes

| Runtime                   | Language Identifier |
| ------------------------- | ------------------- |
| Python 3.12               | `python`            |
| Node.js 22.x (JavaScript) | `nodejs`            |
| Node.js 22.x (TypeScript) | `typescript`        |
| Java 21                   | `java`              |
| Go 1.x                    | `go`                |
| .NET 8                    | `dotnet`            |
| Ruby 3.3                  | `ruby`              |
| Rust (custom runtime)     | `rust`              |

## Workflow

1. **Identify language** — ask the user which runtime they want, or default to Python if not specified.
2. **Scaffold code** — generate the Lambda handler and IaC (SAM template by default, CDK on request).
3. **Explain the endpoint** — show the URL pattern, the request/response contract, and the
   `language` query parameter behaviour.
4. **Deploy** — guide the user through `sam build && sam deploy --guided` (or equivalent CDK
   command) with user confirmation before execution.

## Endpoint Contract

```
GET /hello?language=<lang>
```

Response (HTTP 200):

```json
{
  "message": "Hello, World!",
  "language": "<lang>",
  "runtime": "<aws-runtime-identifier>"
}
```

The `language` query parameter is **optional**. When omitted the handler returns the greeting in
the native language of the chosen runtime. When provided, the handler returns the corresponding
localised greeting (see [references/greetings.md](references/greetings.md)).

## IaC Framework Selection

Default: **SAM (AWS Serverless Application Model)**

Override syntax:

- "use CDK" → generate CDK TypeScript constructs
- "use CloudFormation" → generate raw CloudFormation YAML
- "use Terraform" → generate Terraform HCL

## Instructions

### Step 1 — Choose Runtime

Ask the user: _"Which programming language would you like for the Hello World endpoint?"_

If the user has already stated a language, skip this question.

Supported values: `python`, `nodejs`, `typescript`, `java`, `go`, `dotnet`, `ruby`, `rust`.
Default to `python` when no preference is given.

### Step 2 — Generate Lambda Handler

Read the relevant reference for the chosen runtime and generate a complete, working Lambda handler:

- **Python** → [references/python.md](references/python.md)
- **Node.js / TypeScript** → [references/nodejs.md](references/nodejs.md)
- **Java** → [references/java.md](references/java.md)
- **Go** → [references/go.md](references/go.md)
- **.NET** → [references/dotnet.md](references/dotnet.md)
- **Ruby** → [references/ruby.md](references/ruby.md)
- **Rust** → [references/rust.md](references/rust.md)

### Step 3 — Generate SAM Template

Use the SAM template pattern from [references/sam-template.md](references/sam-template.md).
Substitute the correct `Runtime`, `Handler`, and `CodeUri` values for the chosen language.

### Step 4 — Deploy

Walk the user through:

```bash
sam build
sam deploy --guided
```

After the first deploy the user may use `sam deploy` (without `--guided`) for subsequent
deployments.

## Security Defaults

- Function execution role is **least-privilege** (AWSLambdaBasicExecutionRole only).
- API Gateway stage is HTTP API (lowest cost, lowest latency for simple endpoints).
- No authentication is required for this getting-started example; remind the user to add an
  authorizer before exposing the endpoint publicly in production.

## Error Scenarios

### MCP Server Unavailable

- Inform user: "AWS Serverless MCP not responding."
- Ask: "Proceed without MCP support?"
- DO NOT continue without user confirmation.
