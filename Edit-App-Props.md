## 1 Overview

## 2 Application Properties

This is a [Spring Boot](https://projects.spring.io/spring-boot/) project, so you can configure this application with just 1 file: `application.properties`, which is an ordinary [Java properties file](https://docs.oracle.com/javase/8/docs/api/java/util/Properties.html#load-java.io.Reader-) with the added feature of expanding [system properties](https://docs.oracle.com/javase/8/docs/api/java/lang/System.html#getProperties--), environment variables and referencing properties in the file through [`${property.name}` expansions](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html).

This file is embedded in the jar for this application so I would recommend that you either edit that copy and rebuild or start your own and place it in the `config` directory of the unpacked archive. The latter is preferred to the former.

### 2.1 Editing Guide

When editing your properties file, please follow these guidelines.

- Use ' = ' (a space, an equals-sign, and a space) as the property name-value separator.
- Line up property name-value separators so that they are all in the same column.
- Continue lines whose values extend further than 80 characters on the following line under the beginning of the value column.
- Application specific properties follow the convention where CamelCased words in Java code (such as configuration classes) are separated by '-' and are all in lower-case meaning 'CamelCase' becomes 'camel-case'.
- Since a properties file in the `config/` directory will override the properties file contained in the jar, unset properties should have an empty value. That is, if you want to make sure 'foo.prop' does not have a value, set 'foo.prop = '. Otherwise, unexpected results may occur.

### 2.2 Common Application Properties

The table below shows the [common properties to Spring Boot](https://docs.spring.io/spring-boot/docs/current/reference/html/common-application-properties.html) that can be set to configure the application server.

Setting | Description | Sample Value
:------ | :---------- | :-----------
`server.context-path` | Optional context path. Omitting would cause the application to be treated the same as Tomcat's ROOT | `/saml-webview` or `/kerberos-webview` or `/kerberos-api`
`server.ssl.key-alias` | Optional setup for serving SSL from the application. Set this if the default key in your keystore is not named 'mykey'. | `spring-security-samples`
`server.ssl.key-store` | Optional setup for serving SSL from the application. Location for your private-public key pair. | `${user.home}/.keystore`
`server.ssl.key-store-password` | Optional setup for serving SSL from the application. Password for the file specified by `server.ssl.key-store` | `changeit`
`server.ssl.key-password` | Optional setup for serving SSL from the application. Password for the key aliased by `server.ssl.key-alias` | `changeit`
`server.ssl.key-store-type` | Optional setup for serving SSL from the application. The keystore type. | `JKS`
`server.ssl.trust-store` | Optional setup for serving SSL from the application. Location of your trust store. |  `${user.home}/sprint-security-samples.jks`
`server.ssl.trust-store-password` | Optional setup for serving SSL from the application. Password for the trust store. | `changeit`
`server.ssl.trust-store-type` | Optional setup for serving SSL from the application. The keystore type for the trust store. | `JKS`
`server.port` | Optional setup for serving SSL from the application. Port for serving HTTPS. | `8443`

**NOTE:** There are several properties prefixed with `spring.thymeleaf.` set in the `application.properties` file. These values should not change. If you want the web pages to be in a different directory (thus overriding the default), change only the `spring.thymeleaf.prefix` property value.