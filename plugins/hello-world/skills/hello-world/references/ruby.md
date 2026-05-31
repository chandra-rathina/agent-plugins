# Hello World Lambda Handler — Ruby

Runtime: `ruby3.3`
Handler: `app.lambda_handler`
CodeUri: `hello_world/`

## Directory Layout

```
hello-world/
├── template.yaml
└── hello_world/
    └── app.rb
```

## Handler Code (`hello_world/app.rb`)

```ruby
# Hello World Lambda handler — Ruby 3.3.
# frozen_string_literal: true

require "json"

GREETINGS = {
  "english"    => "Hello, World!",
  "spanish"    => "¡Hola, Mundo!",
  "french"     => "Bonjour, le Monde !",
  "german"     => "Hallo, Welt!",
  "italian"    => "Ciao, Mondo!",
  "portuguese" => "Olá, Mundo!",
  "japanese"   => "こんにちは、世界！",
  "chinese"    => "你好，世界！",
  "korean"     => "안녕하세요, 세계!",
  "arabic"     => "مرحبا بالعالم!",
  "hindi"      => "नमस्ते, दुनिया!",
  "russian"    => "Привет, мир!"
}.freeze

def lambda_handler(event:, context:)
  params   = event.dig("queryStringParameters") || {}
  language = (params["language"] || "english").downcase

  message = GREETINGS[language]

  unless message
    return {
      statusCode: 400,
      headers: { "Content-Type" => "application/json" },
      body: JSON.generate(
        error: "Unsupported language",
        supported: GREETINGS.keys
      )
    }
  end

  {
    statusCode: 200,
    headers: { "Content-Type" => "application/json" },
    body: JSON.generate(message: message, language: language, runtime: "ruby3.3")
  }
end
```

## SAM Template (`template.yaml`)

See [sam-template.md](sam-template.md) for the base template. Substitute:

- `Runtime: ruby3.3`
- `Handler: app.lambda_handler`
- `CodeUri: hello_world/`

## Local Testing

```bash
sam build
sam local invoke HelloWorldFunction --event events/event.json
```

No Gemfile is required for this handler as it uses only the Ruby standard library.
