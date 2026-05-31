# Hello World Lambda Handler — Go

Runtime: `provided.al2023`
Handler: `bootstrap`
CodeUri: `hello-world/`

Go Lambdas use a custom runtime (`provided.al2023`). SAM compiles the binary with
`GOOS=linux GOARCH=arm64` and names it `bootstrap`.

## Directory Layout

```
hello-world/
├── template.yaml
└── hello-world/
    ├── go.mod
    └── main.go
```

## Handler Code (`hello-world/main.go`)

```go
// Hello World Lambda handler — Go.
package main

import (
	"context"
	"encoding/json"
	"strings"

	"github.com/aws/aws-lambda-go/events"
	"github.com/aws/aws-lambda-go/lambda"
)

var greetings = map[string]string{
	"english":    "Hello, World!",
	"spanish":    "¡Hola, Mundo!",
	"french":     "Bonjour, le Monde !",
	"german":     "Hallo, Welt!",
	"italian":    "Ciao, Mondo!",
	"portuguese": "Olá, Mundo!",
	"japanese":   "こんにちは、世界！",
	"chinese":    "你好，世界！",
	"korean":     "안녕하세요, 세계!",
	"arabic":     "مرحبا بالعالم!",
	"hindi":      "नमस्ते, दुनिया!",
	"russian":    "Привет, мир!",
}

type response struct {
	Message  string `json:"message"`
	Language string `json:"language"`
	Runtime  string `json:"runtime"`
}

type errorResponse struct {
	Error     string   `json:"error"`
	Supported []string `json:"supported"`
}

func handler(
	_ context.Context,
	event events.APIGatewayV2HTTPRequest,
) (events.APIGatewayV2HTTPResponse, error) {
	language := strings.ToLower(event.QueryStringParameters["language"])
	if language == "" {
		language = "english"
	}

	message, ok := greetings[language]
	if !ok {
		keys := make([]string, 0, len(greetings))
		for k := range greetings {
			keys = append(keys, k)
		}
		body, _ := json.Marshal(errorResponse{
			Error:     "Unsupported language",
			Supported: keys,
		})
		return events.APIGatewayV2HTTPResponse{
			StatusCode: 400,
			Headers:    map[string]string{"Content-Type": "application/json"},
			Body:       string(body),
		}, nil
	}

	body, _ := json.Marshal(response{
		Message:  message,
		Language: language,
		Runtime:  "provided.al2023",
	})
	return events.APIGatewayV2HTTPResponse{
		StatusCode: 200,
		Headers:    map[string]string{"Content-Type": "application/json"},
		Body:       string(body),
	}, nil
}

func main() {
	lambda.Start(handler)
}
```

## `go.mod`

```
module hello-world

go 1.22

require github.com/aws/aws-lambda-go v1.47.0
```

## SAM Template (`template.yaml`)

See [sam-template.md](sam-template.md) for the base template. Substitute:

- `Runtime: provided.al2023`
- `Handler: bootstrap`
- `CodeUri: hello-world/`
- `Architectures: [arm64]`

Add the following metadata block to the `HelloWorldFunction` resource to trigger cross-compilation:

```yaml
Metadata:
  BuildMethod: go1.x
  BuildProperties:
    Flags:
      - -tags=lambda.norpc
    GOOS: linux
    GOARCH: arm64
```

## Local Testing

```bash
sam build
sam local invoke HelloWorldFunction --event events/event.json
```
