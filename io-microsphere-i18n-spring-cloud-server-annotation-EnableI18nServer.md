# EnableI18nServer

**Type:** `Annotation` | **Module:** `microsphere-i18n-spring-cloud-server` | **Package:** `io.microsphere.i18n.spring.cloud.server.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-i18n-spring-cloud-server/src/main/java/io/microsphere/i18n/spring/cloud/server/annotation/EnableI18nServer.java`](https://github.com/microsphere-projects/microsphere-i18n/blob/main/microsphere-i18n-spring-cloud-server/src/main/java/io/microsphere/i18n/spring/cloud/server/annotation/EnableI18nServer.java)

## Overview

Enable I18n Server that exposes a REST endpoint for serving
internationalized messages from all discovered services.

### Example Usage
<pre>{@code

### Declaration

```java
public @interface EnableI18nServer
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.17-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
@EnableI18nServer
  @SpringBootApplication
  public class I18nServerApplication {
      public static void main(String[] args) {
          SpringApplication.run(I18nServerApplication.class, args);
      }
  }
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-i18n-spring-cloud-server</artifactId>
    <version>${microsphere-i18n.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-i18n-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-i18n#getting-started) guide.

### Import

```java
import io.microsphere.i18n.spring.cloud.server.annotation.EnableI18nServer;
```

---

*This documentation was auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n).*
