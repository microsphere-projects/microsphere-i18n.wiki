# I18nEndpoint

**Type:** `Class` | **Module:** `microsphere-i18n-spring-boot` | **Package:** `io.microsphere.i18n.spring.boot.actuate` | **Since:** `1.0.0`

> **Source:** [`microsphere-i18n-spring-boot/src/main/java/io/microsphere/i18n/spring/boot/actuate/I18nEndpoint.java`](https://github.com/microsphere-projects/microsphere-i18n/blob/main/microsphere-i18n-spring-boot/src/main/java/io/microsphere/i18n/spring/boot/actuate/I18nEndpoint.java)

## Overview

I18n Spring Boot Actuator Endpoint providing read and write operations
for internationalized messages.

### Example Usage
<pre>`// Access via Spring Boot Actuator:
  // GET /actuator/i18n              - List all messages
  // GET /actuator/i18n/{code`       - Get message by code
  // POST /actuator/i18n             - Add a new message
}</pre>

### Declaration

```java
public class I18nEndpoint
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.14-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// Access via Spring Boot Actuator:
  // GET /actuator/i18n              - List all messages
  // GET /actuator/i18n/{code}       - Get message by code
  // POST /actuator/i18n             - Add a new message
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-i18n-spring-boot</artifactId>
    <version>${microsphere-i18n.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-i18n-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-i18n#getting-started) guide.

### Import

```java
import io.microsphere.i18n.spring.boot.actuate.I18nEndpoint;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `onApplicationReadyEvent` |  |

---

*This documentation was auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n).*
