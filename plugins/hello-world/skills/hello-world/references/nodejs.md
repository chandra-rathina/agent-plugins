# Hello World Lambda Handler — Node.js / TypeScript

## Node.js (JavaScript)

Runtime: `nodejs22.x`
Handler: `app.lambdaHandler`
CodeUri: `hello-world/`

### Directory Layout

```
hello-world/
├── template.yaml
└── hello-world/
    └── app.mjs
```

### Handler Code (`hello-world/app.mjs`)

```javascript
/** Hello World Lambda handler — Node.js 22.x (ESM). */

const GREETINGS = {
  english: "Hello, World!",
  spanish: "¡Hola, Mundo!",
  french: "Bonjour, le Monde !",
  german: "Hallo, Welt!",
  italian: "Ciao, Mondo!",
  portuguese: "Olá, Mundo!",
  japanese: "こんにちは、世界！",
  chinese: "你好，世界！",
  korean: "안녕하세요, 세계!",
  arabic: "مرحبا بالعالم!",
  hindi: "नमस्ते, दुनिया!",
  russian: "Привет, мир!",
};

export const lambdaHandler = async (event) => {
  const language = (
    event?.queryStringParameters?.language ?? "english"
  ).toLowerCase();

  const message = GREETINGS[language];
  if (!message) {
    return {
      statusCode: 400,
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        error: "Unsupported language",
        supported: Object.keys(GREETINGS),
      }),
    };
  }

  return {
    statusCode: 200,
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ message, language, runtime: "nodejs22.x" }),
  };
};
```

### SAM Template (`template.yaml`)

See [sam-template.md](sam-template.md) for the base template. Substitute:

- `Runtime: nodejs22.x`
- `Handler: app.lambdaHandler`
- `CodeUri: hello-world/`

---

## TypeScript

Runtime: `nodejs22.x`
Handler: `app.lambdaHandler`
CodeUri: `hello-world/`

### Directory Layout

```
hello-world/
├── template.yaml
└── hello-world/
    ├── package.json
    ├── tsconfig.json
    └── app.ts
```

### Handler Code (`hello-world/app.ts`)

```typescript
/** Hello World Lambda handler — TypeScript on Node.js 22.x. */

import { APIGatewayProxyEventV2, APIGatewayProxyResultV2 } from "aws-lambda";

const GREETINGS: Record<string, string> = {
  english: "Hello, World!",
  spanish: "¡Hola, Mundo!",
  french: "Bonjour, le Monde !",
  german: "Hallo, Welt!",
  italian: "Ciao, Mondo!",
  portuguese: "Olá, Mundo!",
  japanese: "こんにちは、世界！",
  chinese: "你好，世界！",
  korean: "안녕하세요, 세계!",
  arabic: "مرحبا بالعالم!",
  hindi: "नमस्ते, दुनिया!",
  russian: "Привет, мир!",
};

export const lambdaHandler = async (
  event: APIGatewayProxyEventV2,
): Promise<APIGatewayProxyResultV2> => {
  const language = (
    event.queryStringParameters?.language ?? "english"
  ).toLowerCase();

  const message = GREETINGS[language];
  if (!message) {
    return {
      statusCode: 400,
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        error: "Unsupported language",
        supported: Object.keys(GREETINGS),
      }),
    };
  }

  return {
    statusCode: 200,
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ message, language, runtime: "nodejs22.x" }),
  };
};
```

### `package.json`

```json
{
  "name": "hello-world",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "build": "tsc"
  },
  "dependencies": {},
  "devDependencies": {
    "@types/aws-lambda": "^8",
    "typescript": "^5"
  }
}
```

### `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "outDir": "dist"
  },
  "include": ["*.ts"]
}
```

### SAM Template (`template.yaml`)

See [sam-template.md](sam-template.md) for the base template. Substitute:

- `Runtime: nodejs22.x`
- `Handler: dist/app.lambdaHandler`
- `CodeUri: hello-world/`

Add a `BuildMethod: esbuild` metadata block or rely on `sam build` with the TypeScript runtime.

## Local Testing

```bash
sam build
sam local invoke HelloWorldFunction --event events/event.json
```
