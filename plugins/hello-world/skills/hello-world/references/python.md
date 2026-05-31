# Hello World Lambda Handler — Python

Runtime: `python3.12`
Handler: `app.lambda_handler`
CodeUri: `hello_world/`

## Directory Layout

```
hello-world/
├── template.yaml
└── hello_world/
    └── app.py
```

## Handler Code (`hello_world/app.py`)

```python
"""Hello World Lambda handler — Python 3.12."""

import json

GREETINGS: dict[str, str] = {
    "english": "Hello, World!",
    "spanish": "¡Hola, Mundo!",
    "french": "Bonjour, le Monde !",
    "german": "Hallo, Welt!",
    "italian": "Ciao, Mondo!",
    "portuguese": "Olá, Mundo!",
    "japanese": "こんにちは、世界！",
    "chinese": "你好，世界！",
    "korean": "안녕하세요, 세계!",
    "arabic": "مرحبا بالعالم!",
    "hindi": "नमस्ते, दुनिया!",
    "russian": "Привет, мир!",
}


def lambda_handler(event: dict, context: object) -> dict:
    """Return a Hello World greeting in the requested language."""
    params = event.get("queryStringParameters") or {}
    language = (params.get("language") or "english").lower()

    message = GREETINGS.get(language)
    if message is None:
        return {
            "statusCode": 400,
            "headers": {"Content-Type": "application/json"},
            "body": json.dumps(
                {
                    "error": "Unsupported language",
                    "supported": list(GREETINGS.keys()),
                }
            ),
        }

    return {
        "statusCode": 200,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps(
            {
                "message": message,
                "language": language,
                "runtime": "python3.12",
            }
        ),
    }
```

## SAM Template (`template.yaml`)

See [sam-template.md](sam-template.md) for the base template. Substitute:

- `Runtime: python3.12`
- `Handler: app.lambda_handler`
- `CodeUri: hello_world/`

## Local Testing

```bash
# Invoke with default language
sam local invoke HelloWorldFunction --event events/event.json

# Example event.json
# { "queryStringParameters": { "language": "spanish" } }
```

## Requirements

No third-party dependencies are required. The handler uses only the Python standard library.
