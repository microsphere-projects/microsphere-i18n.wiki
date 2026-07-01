# I18nEndpointAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-i18n-spring-boot` | **Package:** `io.microsphere.i18n.spring.boot.actuate.autoconfigure` | **Since:** `1.0.0`

> **Source:** [`microsphere-i18n-spring-boot/src/main/java/io/microsphere/i18n/spring/boot/actuate/autoconfigure/I18nEndpointAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-i18n/blob/main/microsphere-i18n-spring-boot/src/main/java/io/microsphere/i18n/spring/boot/actuate/autoconfigure/I18nEndpointAutoConfiguration.java)

## Overview

I18n Spring Boot Actuator Endpoint Auto-Configuration that registers the
`I18nEndpoint` for monitoring and managing i18n messages.

### Example Usage
<pre>`// Auto-configured when Spring Boot Actuator and i18n are both enabled
  // Access via: GET /actuator/i18n
`</pre>

### Declaration

```java
public class I18nEndpointAutoConfiguration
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
// Auto-configured when Spring Boot Actuator and i18n are both enabled
  // Access via: GET /actuator/i18n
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
import io.microsphere.i18n.spring.boot.actuate.autoconfigure.I18nEndpointAutoConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `i18nEndpoint` | Creates the `I18nEndpoint` bean. |

## See Also

- `I18nEndpoint`
- `I18nAutoConfiguration`

---

*This documentation was auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n).*
