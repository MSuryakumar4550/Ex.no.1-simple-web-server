# Ex 01 – Simple Web Server using Spring Boot

## AIM:
To develop a Simple Web Server using Spring Boot that can handle basic HTTP requests and return appropriate responses through RESTful endpoints.

## ALGORITHM:
1. Create a new Spring Boot project using Spring Initializr.
2. Add the Spring Web dependency to the project.
3. Create the main application class with the `@SpringBootApplication` annotation.
4. Create a controller class using the `@RestController` annotation.
5. Define a GET endpoint using the `@GetMapping` annotation.
6. Return a welcome message when the `/hello` endpoint is accessed.
7. Configure the server port as 8081 in the `application.properties` file.
8. Run the Spring Boot application.
9. Open a browser or Postman and access `http://localhost:8081/hello`.
10. Verify the response displayed by the server.
11. Stop the application after successful execution.

## PROGRAM:

### Project Structure

```text
simple-web-server/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/demo/
│       │       ├── DemoApplication.java
│       │       └── HelloController.java
│       └── resources/
│           └── application.properties
└── pom.xml
```

### 1. pom.xml

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>simple-web-server</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.1.2</version>
        <relativePath/>
    </parent>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

</project>
```

### 2. DemoApplication.java

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

### 3. HelloController.java

```java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

    @GetMapping("/hello")
    public String sayHello() {
        return "Hello, Spring Boot!";
    }
}
```

### 4. application.properties

```properties
server.port=8081
```

## OUTPUT:

### 1. Console Output

```text
:: Spring Boot :: (v3.1.2)

Tomcat started on port 8081 (http)
Started DemoApplication
```

### 2. Browser Output

**URL:**

```text
http://localhost:8081/hello
```

**Response:**

```text
Hello, Spring Boot!
```

**HTTP Status:** 200 OK

## RESULT:

Thus, the Simple Web Server was successfully developed using Spring Boot. The application handled the HTTP GET request through the `/hello` REST endpoint and returned the response "Hello, Spring Boot!" successfully.
