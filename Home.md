# Microsphere Internationalisation - API Documentation

Welcome to the **Microsphere Internationalisation** wiki! This documentation is auto-generated from the project source code and provides detailed information about each Java component.

## Project Information

- **Current Version:** `0.2.17-SNAPSHOT`
- **Java Compatibility:** Java 17, Java 21, Java 25
- **License:** Apache License 2.0
- **Repository:** [microsphere-projects/microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n)

## Modules

### microsphere-i18n-core

**`io.microsphere.i18n`**

- 📦 [AbstractResourceServiceMessageSource](io-microsphere-i18n-AbstractResourceServiceMessageSource) - Class - Since 1.0.0
- 📦 [AbstractServiceMessageSource](io-microsphere-i18n-AbstractServiceMessageSource) - Class - Since 1.0.0
- 📦 [CompositeServiceMessageSource](io-microsphere-i18n-CompositeServiceMessageSource) - Class - Since 1.0.0
- 📦 [DefaultServiceMessageSource](io-microsphere-i18n-DefaultServiceMessageSource) - Class - Since 1.0.0
- 📦 [EmptyServiceMessageSource](io-microsphere-i18n-EmptyServiceMessageSource) - Class - Since 1.0.0
- 📦 [PropertiesResourceServiceMessageSource](io-microsphere-i18n-PropertiesResourceServiceMessageSource) - Class - Since 1.0.0
- 🔌 [ReloadableResourceServiceMessageSource](io-microsphere-i18n-ReloadableResourceServiceMessageSource) - Interface - Since 1.0.0
- 🔌 [ResourceServiceMessageSource](io-microsphere-i18n-ResourceServiceMessageSource) - Interface - Since 1.0.0
- 📦 [ServiceMessageException](io-microsphere-i18n-ServiceMessageException) - Class - Since 1.0.0
- 🔌 [ServiceMessageSource](io-microsphere-i18n-ServiceMessageSource) - Interface - Since 1.0.0

**`io.microsphere.i18n.util`**

- 📦 [I18nUtils](io-microsphere-i18n-util-I18nUtils) - Class - Since 1.0.0
- 📦 [MessageUtils](io-microsphere-i18n-util-MessageUtils) - Class - Since 1.0.0

### microsphere-i18n-openfeign

**`io.microsphere.i18n.feign`**

- 📦 [AcceptLanguageHeaderRequestInterceptor](io-microsphere-i18n-feign-AcceptLanguageHeaderRequestInterceptor) - Class - Since 1.0.0

### microsphere-i18n-spring

**`io.microsphere.i18n.spring`**

- 📦 [DelegatingServiceMessageSource](io-microsphere-i18n-spring-DelegatingServiceMessageSource) - Class - Since 1.0.0
- 📦 [PropertySourcesServiceMessageSource](io-microsphere-i18n-spring-PropertySourcesServiceMessageSource) - Class - Since 1.0.0

**`io.microsphere.i18n.spring.annotation`**

- 🏷️ [EnableI18n](io-microsphere-i18n-spring-annotation-EnableI18n) - Annotation - Since 1.0.0
- 📦 [I18nImportBeanDefinitionRegistrar](io-microsphere-i18n-spring-annotation-I18nImportBeanDefinitionRegistrar) - Class - Since 1.0.0

**`io.microsphere.i18n.spring.beans.factory`**

- 📦 [ServiceMessageSourceFactoryBean](io-microsphere-i18n-spring-beans-factory-ServiceMessageSourceFactoryBean) - Class - Since 1.0.0

**`io.microsphere.i18n.spring.beans.factory.support`**

- 📦 [ServiceMessageSourceBeanLifecyclePostProcessor](io-microsphere-i18n-spring-beans-factory-support-ServiceMessageSourceBeanLifecyclePostProcessor) - Class - Since 1.0.0

**`io.microsphere.i18n.spring.constants`**

- 🔌 [I18nConstants](io-microsphere-i18n-spring-constants-I18nConstants) - Interface - Since 1.0.0

**`io.microsphere.i18n.spring.context`**

- 📦 [I18nApplicationListener](io-microsphere-i18n-spring-context-I18nApplicationListener) - Class - Since 1.0.0
- 📦 [MessageSourceAdapter](io-microsphere-i18n-spring-context-MessageSourceAdapter) - Class - Since 1.0.0
- 📦 [ResourceServiceMessageSourceChangedEvent](io-microsphere-i18n-spring-context-ResourceServiceMessageSourceChangedEvent) - Class - Since 1.0.0

**`io.microsphere.i18n.spring.util`**

- 📦 [I18nBeanUtils](io-microsphere-i18n-spring-util-I18nBeanUtils) - Class - Since 1.0.0
- 📦 [LocaleUtils](io-microsphere-i18n-spring-util-LocaleUtils) - Class - Since 1.0.0

**`io.microsphere.i18n.spring.validation.beanvalidation`**

- 📦 [I18nLocalValidatorFactoryBeanPostProcessor](io-microsphere-i18n-spring-validation-beanvalidation-I18nLocalValidatorFactoryBeanPostProcessor) - Class - Since 1.0.0

**`io.microsphere.i18n.spring.web.servlet`**

- 📦 [AcceptHeaderLocaleResolverBeanPostProcessor](io-microsphere-i18n-spring-web-servlet-AcceptHeaderLocaleResolverBeanPostProcessor) - Class - Since 1.0.0

### microsphere-i18n-spring-boot

**`io.microsphere.i18n.spring.boot.actuate`**

- 📦 [I18nEndpoint](io-microsphere-i18n-spring-boot-actuate-I18nEndpoint) - Class - Since 1.0.0

**`io.microsphere.i18n.spring.boot.actuate.autoconfigure`**

- 📦 [I18nEndpointAutoConfiguration](io-microsphere-i18n-spring-boot-actuate-autoconfigure-I18nEndpointAutoConfiguration) - Class - Since 1.0.0

**`io.microsphere.i18n.spring.boot.autoconfigure`**

- 📦 [I18nAutoConfiguration](io-microsphere-i18n-spring-boot-autoconfigure-I18nAutoConfiguration) - Class - Since 1.0.0

**`io.microsphere.i18n.spring.boot.condition`**

- 🏷️ [ConditionalOnI18nAvailable](io-microsphere-i18n-spring-boot-condition-ConditionalOnI18nAvailable) - Annotation - Since 1.0.0

### microsphere-i18n-spring-cloud

**`io.microsphere.i18n.spring.cloud.autoconfigure`**

- 📦 [I18nCloudAutoConfiguration](io-microsphere-i18n-spring-cloud-autoconfigure-I18nCloudAutoConfiguration) - Class - Since 1.0.0

**`io.microsphere.i18n.spring.cloud.event`**

- 📦 [ReloadableResourceServiceMessageSourceListener](io-microsphere-i18n-spring-cloud-event-ReloadableResourceServiceMessageSourceListener) - Class - Since 1.0.0

### microsphere-i18n-spring-cloud-server

**`io.microsphere.i18n.spring.cloud.server.annotation`**

- 🏷️ [EnableI18nServer](io-microsphere-i18n-spring-cloud-server-annotation-EnableI18nServer) - Annotation - Since 1.0.0

**`io.microsphere.i18n.spring.cloud.server.autoconfigure`**

- 📦 [I18nServerAutoConfiguration](io-microsphere-i18n-spring-cloud-server-autoconfigure-I18nServerAutoConfiguration) - Class - Since 1.0.0

**`io.microsphere.i18n.spring.cloud.server.controller`**

- 📦 [I18nServerController](io-microsphere-i18n-spring-cloud-server-controller-I18nServerController) - Class - Since 1.0.0

## Quick Links

- [Getting Started](https://github.com/microsphere-projects/microsphere-i18n#getting-started)
- [Building from Source](https://github.com/microsphere-projects/microsphere-i18n#building-from-source)
- [Contributing](https://github.com/microsphere-projects/microsphere-i18n#contributing)
- [JavaDoc](https://javadoc.io/doc/io.github.microsphere-projects)

---

*This wiki is auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n). To update, trigger the `wiki-publish` workflow.*
