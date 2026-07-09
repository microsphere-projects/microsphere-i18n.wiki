# I18nAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-i18n-spring-boot` | **Package:** `io.microsphere.i18n.spring.boot.autoconfigure` | **Since:** `1.0.0`

> **Source:** [`microsphere-i18n-spring-boot/src/main/java/io/microsphere/i18n/spring/boot/autoconfigure/I18nAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-i18n/blob/main/microsphere-i18n-spring-boot/src/main/java/io/microsphere/i18n/spring/boot/autoconfigure/I18nAutoConfiguration.java)

## Overview

I18n Auto-Configuration for Spring Boot that automatically enables i18n support
and registers an application-specific `ServiceMessageSourceFactoryBean`.

### Example Usage
<pre>`// Auto-configured when microsphere.i18n.enabled=true (default)
  // In application.properties:
  // spring.application.name=myapp
  // microsphere.i18n.enabled=true
`</pre>

### Declaration

```java
public class I18nAutoConfiguration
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
// Auto-configured when microsphere.i18n.enabled=true (default)
  // In application.properties:
  // spring.application.name=myapp
  // microsphere.i18n.enabled=true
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
import io.microsphere.i18n.spring.boot.autoconfigure.I18nAutoConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `applicationServiceMessageSource` | Creates a `ServiceMessageSourceFactoryBean` for the application-specific i18n source. |

### Method Details

#### `applicationServiceMessageSource`

```java
public ServiceMessageSourceFactoryBean applicationServiceMessageSource(
            @Value("${spring.application.name}")
```

Creates a `ServiceMessageSourceFactoryBean` for the application-specific i18n source.

---

*This documentation was auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n).*
