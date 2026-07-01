# DelegatingServiceMessageSource

**Type:** `Class` | **Module:** `microsphere-i18n-spring` | **Package:** `io.microsphere.i18n.spring` | **Since:** `1.0.0`

> **Source:** [`microsphere-i18n-spring/src/main/java/io/microsphere/i18n/spring/DelegatingServiceMessageSource.java`](https://github.com/microsphere-projects/microsphere-i18n/blob/main/microsphere-i18n-spring/src/main/java/io/microsphere/i18n/spring/DelegatingServiceMessageSource.java)

## Overview

The delegating `ServiceMessageSource` class composited by Spring `ServiceMessageSource` beans.
Registered as the primary `ServiceMessageSource` bean and auto-discovers all other
`ServiceMessageSource` beans in the `BeanFactory`.

### Example Usage
<pre>{@code
  // Automatically configured via @EnableI18n

### Declaration

```java
public class DelegatingServiceMessageSource extends CompositeServiceMessageSource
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
// Automatically configured via @EnableI18n
  @EnableI18n(sources = {"common", "test"})
  public class AppConfig { }
  // The DelegatingServiceMessageSource is registered as "serviceMessageSource" bean
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-i18n-spring</artifactId>
    <version>${microsphere-i18n.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-i18n-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-i18n#getting-started) guide.

### Import

```java
import io.microsphere.i18n.spring.DelegatingServiceMessageSource;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `afterPropertiesSet` |  |
| `setBeanFactory` |  |
| `destroy` |  |

## See Also

- `AbstractServiceMessageSource`
- `ServiceMessageSource`

---

*This documentation was auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n).*
