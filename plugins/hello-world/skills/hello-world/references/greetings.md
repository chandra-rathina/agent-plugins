# Hello World Greetings by Language

The `language` query parameter controls which localised greeting the endpoint returns. Use the
table below to map the parameter value to the greeting string included in the response body.

| `language` value    | Greeting string     |
| ------------------- | ------------------- |
| `english` (default) | Hello, World!       |
| `spanish`           | ¡Hola, Mundo!       |
| `french`            | Bonjour, le Monde ! |
| `german`            | Hallo, Welt!        |
| `italian`           | Ciao, Mondo!        |
| `portuguese`        | Olá, Mundo!         |
| `japanese`          | こんにちは、世界！  |
| `chinese`           | 你好，世界！        |
| `korean`            | 안녕하세요, 세계!   |
| `arabic`            | مرحبا بالعالم!      |
| `hindi`             | नमस्ते, दुनिया!        |
| `russian`           | Привет, мир!        |

When an unrecognised `language` value is supplied, respond with HTTP 400:

```json
{
  "error": "Unsupported language",
  "supported": [
    "english",
    "spanish",
    "french",
    "german",
    "italian",
    "portuguese",
    "japanese",
    "chinese",
    "korean",
    "arabic",
    "hindi",
    "russian"
  ]
}
```
