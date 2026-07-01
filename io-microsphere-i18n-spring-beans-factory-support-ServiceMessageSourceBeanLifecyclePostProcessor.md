# ServiceMessageSourceBeanLifecyclePostProcessor

**Type:** `Class` | **Module:** `microsphere-i18n-spring` | **Package:** `io.microsphere.i18n.spring.beans.factory.support` | **Since:** `1.0.0`

> **Source:** [`microsphere-i18n-spring/src/main/java/io/microsphere/i18n/spring/beans/factory/support/ServiceMessageSourceBeanLifecyclePostProcessor.java`](https://github.com/microsphere-projects/microsphere-i18n/blob/main/microsphere-i18n-spring/src/main/java/io/microsphere/i18n/spring/beans/factory/support/ServiceMessageSourceBeanLifecyclePostProcessor.java)

## Overview

The PostProcessor that automatically processes the lifecycle of `ServiceMessageSource` beans
by setting `init` and `destroy` method names on their bean definitions.

### Example Usage
<pre>{@code
  // Automatically registered via @EnableI18n
  // Ensures ServiceMessageSource beans have proper init/destroy lifecycle methods

### Declaration

```java
public class ServiceMessageSourceBeanLifecyclePostProcessor implements MergedBeanDefinitionPostProcessor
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
// Automatically registered via @EnableI18n
  // Ensures ServiceMessageSource beans have proper init/destroy lifecycle methods
  @EnableI18n
  @Configuration
  public class AppConfig { }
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
import io.microsphere.i18n.spring.beans.factory.support.ServiceMessageSourceBeanLifecyclePostProcessor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `postProcessMergedBeanDefinition` |  |

## See Also

- `ServiceMessageSource`
- `MergedBeanDefinitionPostProcessor`
- `EnableI18n`

---

*This documentation was auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n).*
