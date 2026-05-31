# Hello World Lambda Handler — Rust

Runtime: `provided.al2023`
Handler: `bootstrap`
CodeUri: `hello_world/`

Rust Lambdas use the `provided.al2023` custom runtime. The compiled binary must be named
`bootstrap`. Use the `cargo-lambda` build tool which SAM invokes automatically.

## Directory Layout

```
hello-world/
├── template.yaml
└── hello_world/
    ├── Cargo.toml
    └── src/
        └── main.rs
```

## Handler Code (`hello_world/src/main.rs`)

```rust
//! Hello World Lambda handler — Rust.
use lambda_http::{run, service_fn, Body, Error, Request, RequestExt, Response};
use serde_json::json;
use std::collections::HashMap;

fn greetings() -> HashMap<&'static str, &'static str> {
    let mut m = HashMap::new();
    m.insert("english", "Hello, World!");
    m.insert("spanish", "¡Hola, Mundo!");
    m.insert("french", "Bonjour, le Monde !");
    m.insert("german", "Hallo, Welt!");
    m.insert("italian", "Ciao, Mondo!");
    m.insert("portuguese", "Olá, Mundo!");
    m.insert("japanese", "こんにちは、世界！");
    m.insert("chinese", "你好，世界！");
    m.insert("korean", "안녕하세요, 세계!");
    m.insert("arabic", "مرحبا بالعالم!");
    m.insert("hindi", "नमस्ते, दुनिया!");
    m.insert("russian", "Привет, мир!");
    m
}

async fn function_handler(event: Request) -> Result<Response<Body>, Error> {
    let g = greetings();
    let language = event
        .query_string_parameters_ref()
        .and_then(|p| p.first("language"))
        .unwrap_or("english")
        .to_lowercase();

    let (status, body) = if let Some(&message) = g.get(language.as_str()) {
        (
            200u16,
            json!({ "message": message, "language": language, "runtime": "provided.al2023" }),
        )
    } else {
        let supported: Vec<&&str> = g.keys().collect();
        (
            400u16,
            json!({ "error": "Unsupported language", "supported": supported }),
        )
    };

    Ok(Response::builder()
        .status(status)
        .header("Content-Type", "application/json")
        .body(Body::from(body.to_string()))?)
}

#[tokio::main]
async fn main() -> Result<(), Error> {
    run(service_fn(function_handler)).await
}
```

## `hello_world/Cargo.toml`

```toml
[package]
name = "hello_world"
version = "0.1.0"
edition = "2021"

[[bin]]
name = "bootstrap"
path = "src/main.rs"

[dependencies]
lambda_http = "0.13"
serde_json  = "1"
tokio       = { version = "1", features = ["macros"] }
```

## SAM Template (`template.yaml`)

See [sam-template.md](sam-template.md) for the base template. Substitute:

- `Runtime: provided.al2023`
- `Handler: bootstrap`
- `CodeUri: hello_world/`
- `Architectures: [arm64]`

Add the following metadata block to trigger `cargo-lambda`:

```yaml
Metadata:
  BuildMethod: rust-cargolambda
  BuildProperties:
    Binary: bootstrap
```

## Prerequisites

Install `cargo-lambda`:

```bash
pip install cargo-lambda
# or
brew install cargo-lambda
```

## Local Testing

```bash
sam build
sam local invoke HelloWorldFunction --event events/event.json
```
