# EnableI18n

**Type:** `Annotation` | **Module:** `microsphere-i18n-spring` | **Package:** `io.microsphere.i18n.spring.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-i18n-spring/src/main/java/io/microsphere/i18n/spring/annotation/EnableI18n.java`](https://github.com/microsphere-projects/microsphere-i18n/blob/main/microsphere-i18n-spring/src/main/java/io/microsphere/i18n/spring/annotation/EnableI18n.java)

## Overview

Enables the extension for Spring Internationalisation.



The feature could be disabled by the Spring property if
`I18nConstants#ENABLED_PROPERTY_NAME "microsphere.i18n.enabled"` is `false`

### Example Usage
<pre>{@code

### Declaration

```java
public @interface EnableI18n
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
@EnableI18n(sources = {"common", "myapp"}, exposeMessageSource = true)
  @Configuration
  public class I18nConfig { }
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
import io.microsphere.i18n.spring.annotation.EnableI18n;
```

## See Also

- `I18nImportBeanDefinitionRegistrar`
- `ServiceMessageSourceFactoryBean`

---

*This documentation was auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n).*
