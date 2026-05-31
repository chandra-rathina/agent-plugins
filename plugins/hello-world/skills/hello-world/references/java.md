# Hello World Lambda Handler — Java

Runtime: `java21`
Handler: `helloworld.App::handleRequest`
CodeUri: `HelloWorldFunction`

## Directory Layout

```
hello-world/
├── template.yaml
└── HelloWorldFunction/
    ├── pom.xml
    └── src/
        └── main/
            └── java/
                └── helloworld/
                    └── App.java
```

## Handler Code (`App.java`)

```java
package helloworld;

import com.amazonaws.services.lambda.runtime.Context;
import com.amazonaws.services.lambda.runtime.RequestHandler;
import com.amazonaws.services.lambda.runtime.events.APIGatewayProxyRequestEvent;
import com.amazonaws.services.lambda.runtime.events.APIGatewayProxyResponseEvent;

import java.util.HashMap;
import java.util.Map;

/** Hello World Lambda handler — Java 21. */
public class App implements RequestHandler<APIGatewayProxyRequestEvent, APIGatewayProxyResponseEvent> {

    private static final Map<String, String> GREETINGS = new HashMap<>();

    static {
        GREETINGS.put("english", "Hello, World!");
        GREETINGS.put("spanish", "¡Hola, Mundo!");
        GREETINGS.put("french", "Bonjour, le Monde !");
        GREETINGS.put("german", "Hallo, Welt!");
        GREETINGS.put("italian", "Ciao, Mondo!");
        GREETINGS.put("portuguese", "Olá, Mundo!");
        GREETINGS.put("japanese", "こんにちは、世界！");
        GREETINGS.put("chinese", "你好，世界！");
        GREETINGS.put("korean", "안녕하세요, 세계!");
        GREETINGS.put("arabic", "مرحبا بالعالم!");
        GREETINGS.put("hindi", "नमस्ते, दुनिया!");
        GREETINGS.put("russian", "Привет, мир!");
    }

    @Override
    public APIGatewayProxyResponseEvent handleRequest(
            APIGatewayProxyRequestEvent event, Context context) {

        Map<String, String> params = event.getQueryStringParameters();
        String language = (params != null && params.containsKey("language"))
                ? params.get("language").toLowerCase()
                : "english";

        String message = GREETINGS.get(language);
        Map<String, String> headers = Map.of("Content-Type", "application/json");

        if (message == null) {
            String supported = String.join("\", \"", GREETINGS.keySet());
            return new APIGatewayProxyResponseEvent()
                    .withStatusCode(400)
                    .withHeaders(headers)
                    .withBody("{\"error\":\"Unsupported language\",\"supported\":[\"" + supported + "\"]}");
        }

        String body = String.format(
                "{\"message\":\"%s\",\"language\":\"%s\",\"runtime\":\"java21\"}",
                message, language);

        return new APIGatewayProxyResponseEvent()
                .withStatusCode(200)
                .withHeaders(headers)
                .withBody(body);
    }
}
```

## `pom.xml` (minimal)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
           http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>helloworld</groupId>
  <artifactId>HelloWorldFunction</artifactId>
  <version>1.0</version>
  <packaging>jar</packaging>

  <properties>
    <maven.compiler.source>21</maven.compiler.source>
    <maven.compiler.target>21</maven.compiler.target>
  </properties>

  <dependencies>
    <dependency>
      <groupId>com.amazonaws</groupId>
      <artifactId>aws-lambda-java-core</artifactId>
      <version>1.2.3</version>
    </dependency>
    <dependency>
      <groupId>com.amazonaws</groupId>
      <artifactId>aws-lambda-java-events</artifactId>
      <version>3.11.4</version>
    </dependency>
  </dependencies>

  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-shade-plugin</artifactId>
        <version>3.5.2</version>
        <executions>
          <execution>
            <phase>package</phase>
            <goals><goal>shade</goal></goals>
            <configuration>
              <createDependencyReducedPom>false</createDependencyReducedPom>
            </configuration>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
</project>
```

## SAM Template (`template.yaml`)

See [sam-template.md](sam-template.md) for the base template. Substitute:

- `Runtime: java21`
- `Handler: helloworld.App::handleRequest`
- `CodeUri: HelloWorldFunction`

## Local Testing

```bash
sam build
sam local invoke HelloWorldFunction --event events/event.json
```
