# I18nImportBeanDefinitionRegistrar

**Type:** `Class` | **Module:** `microsphere-i18n-spring` | **Package:** `io.microsphere.i18n.spring.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-i18n-spring/src/main/java/io/microsphere/i18n/spring/annotation/I18nImportBeanDefinitionRegistrar.java`](https://github.com/microsphere-projects/microsphere-i18n/blob/main/microsphere-i18n-spring/src/main/java/io/microsphere/i18n/spring/annotation/I18nImportBeanDefinitionRegistrar.java)

## Overview

I18n `ImportBeanDefinitionRegistrar` that registers i18n-related Spring beans
when `EnableI18n` is present.

### Example Usage
<pre>{@code
  // Automatically invoked via @EnableI18n annotation

### Declaration

```java
class I18nImportBeanDefinitionRegistrar implements ImportBeanDefinitionRegistrar, EnvironmentAware
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.12-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// Automatically invoked via @EnableI18n annotation
  @EnableI18n(sources = {"common"})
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
import io.microsphere.i18n.spring.annotation.I18nImportBeanDefinitionRegistrar;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `registerBeanDefinitions` |  |
| `setEnvironment` |  |

## See Also

- `EnableI18n`
- `ImportBeanDefinitionRegistrar`
- `ServiceMessageSourceFactoryBean`
- `MessageSourceAdapter`
- `I18nApplicationListener`
- `ServiceMessageSourceBeanLifecyclePostProcessor`
- `I18nLocalValidatorFactoryBeanPostProcessor`
- `AcceptHeaderLocaleResolverBeanPostProcessor`

---

*This documentation was auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n).*
