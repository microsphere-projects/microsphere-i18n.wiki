# AcceptLanguageHeaderRequestInterceptor

**Type:** `Class` | **Module:** `microsphere-i18n-openfeign` | **Package:** `io.microsphere.i18n.feign` | **Since:** `1.0.0`

> **Source:** [`microsphere-i18n-openfeign/src/main/java/io/microsphere/i18n/feign/AcceptLanguageHeaderRequestInterceptor.java`](https://github.com/microsphere-projects/microsphere-i18n/blob/main/microsphere-i18n-openfeign/src/main/java/io/microsphere/i18n/feign/AcceptLanguageHeaderRequestInterceptor.java)

## Overview

HTTP Header "Accept-Language" `RequestInterceptor` that propagates the
`Accept-Language` header from the current HTTP request to Feign client requests.

### Example Usage
<pre>{@code
  // Register as a Feign RequestInterceptor bean

### Declaration

```java
public class AcceptLanguageHeaderRequestInterceptor implements RequestInterceptor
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
// Register as a Feign RequestInterceptor bean
  @Bean
  public AcceptLanguageHeaderRequestInterceptor acceptLanguageInterceptor() {
      return new AcceptLanguageHeaderRequestInterceptor();
  }
  // The interceptor automatically copies the Accept-Language header
  // from the incoming request to outgoing Feign requests
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-i18n-openfeign</artifactId>
    <version>${microsphere-i18n.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-i18n-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-i18n#getting-started) guide.

### Import

```java
import io.microsphere.i18n.feign.AcceptLanguageHeaderRequestInterceptor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `apply` |  |

## See Also

- `AcceptHeaderLocaleResolver`

---

*This documentation was auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n).*
