# ServiceMessageSourceFactoryBean

**Type:** `Class` | **Module:** `microsphere-i18n-spring` | **Package:** `io.microsphere.i18n.spring.beans.factory` | **Since:** `1.0.0`

> **Source:** [`microsphere-i18n-spring/src/main/java/io/microsphere/i18n/spring/beans/factory/ServiceMessageSourceFactoryBean.java`](https://github.com/microsphere-projects/microsphere-i18n/blob/main/microsphere-i18n-spring/src/main/java/io/microsphere/i18n/spring/beans/factory/ServiceMessageSourceFactoryBean.java)

## Overview

`ServiceMessageSource` `FactoryBean` Implementation that creates and manages
`ServiceMessageSource` beans based on Spring Factories configuration.

### Example Usage
<pre>{@code
  // Typically auto-registered via @EnableI18n

### Declaration

```java
public final class ServiceMessageSourceFactoryBean extends CompositeServiceMessageSource implements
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
// Typically auto-registered via @EnableI18n
  @Bean
  public ServiceMessageSourceFactoryBean myServiceMessageSource() {
      return new ServiceMessageSourceFactoryBean("myapp");
  }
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
import io.microsphere.i18n.spring.beans.factory.ServiceMessageSourceFactoryBean;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `setOrder` | Constructs with the given source identifier and lowest precedence order. |
| `onApplicationEvent` |  |

### Method Details

#### `setOrder`

```java
public void setOrder(int order)
```

Constructs with the given source identifier and lowest precedence order.

## See Also

- `EnableI18n`

---

*This documentation was auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n).*
