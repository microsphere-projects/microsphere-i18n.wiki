# I18nBeanUtils

**Type:** `Class` | **Module:** `microsphere-i18n-spring` | **Package:** `io.microsphere.i18n.spring.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-i18n-spring/src/main/java/io/microsphere/i18n/spring/util/I18nBeanUtils.java`](https://github.com/microsphere-projects/microsphere-i18n/blob/main/microsphere-i18n-spring/src/main/java/io/microsphere/i18n/spring/util/I18nBeanUtils.java)

## Overview

The utilities class for i18n Beans, providing methods to retrieve i18n-related
beans from a `BeanFactory`.

### Example Usage
<pre>`BeanFactory beanFactory = applicationContext;
  ServiceMessageSource source = I18nBeanUtils.getServiceMessageSource(beanFactory);
  MessageSource messageSource = I18nBeanUtils.getMessageSource(beanFactory);
  MessageSourceAdapter adapter = I18nBeanUtils.getMessageSourceAdapter(beanFactory);
`</pre>

### Declaration

```java
public abstract class I18nBeanUtils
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
BeanFactory beanFactory = applicationContext;
  ServiceMessageSource source = I18nBeanUtils.getServiceMessageSource(beanFactory);
  MessageSource messageSource = I18nBeanUtils.getMessageSource(beanFactory);
  MessageSourceAdapter adapter = I18nBeanUtils.getMessageSourceAdapter(beanFactory);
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
import io.microsphere.i18n.spring.util.I18nBeanUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getMessageSource` | Get the `MessageSource` bean from the specified `BeanFactory`. |
| `getMessageSourceAdapter` | Get the `MessageSourceAdapter` bean from the specified `BeanFactory`. |
| `getServiceMessageSource` | Get the `ServiceMessageSource` primary bean from the specified `BeanFactory`. |

### Method Details

#### `getMessageSource`

```java
public static MessageSource getMessageSource(@Nonnull BeanFactory beanFactory)
```

Get the `MessageSource` bean from the specified `BeanFactory`.

#### `getMessageSourceAdapter`

```java
public static MessageSourceAdapter getMessageSourceAdapter(@Nonnull BeanFactory beanFactory)
```

Get the `MessageSourceAdapter` bean from the specified `BeanFactory`.

#### `getServiceMessageSource`

```java
public static ServiceMessageSource getServiceMessageSource(@Nonnull BeanFactory beanFactory)
```

Get the `ServiceMessageSource` primary bean from the specified `BeanFactory`.

## See Also

- `EnableI18n`

---

*This documentation was auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n).*
