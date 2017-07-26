## 1 Requirements

* Java 8
* [Maven 3.3.x](http://maven.apache.org)

## 2 Configuration

### 2.1 Dependencies

The SAML Sample needs JKS keystores. If you are using a web server to handle SSL, then you will only need 1 otherwise you need at least 2. Please see the [[Keystores|Keystores]] page for instructions.

### 2.2 Application Properties

This is a [Spring Boot](https://projects.spring.io/spring-boot/) project, so you can configure this application with just 1 file: `application.properties`, which is an ordinary [Java properties file](https://docs.oracle.com/javase/8/docs/api/java/util/Properties.html#load-java.io.Reader-) with the added feature of expanding [system properties](https://docs.oracle.com/javase/8/docs/api/java/lang/System.html#getProperties--), environment variables and referencing properties in the file through [`${property.name}` expansions](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html).

This file is embedded in the jar for this application so I would recommend that you either edit that copy and rebuild or start your own and place it in the `config` directory of the unpacked archive. The latter is preferred to the former.

The sections below explain the properties you can set along with a sample value.

#### 2.2.0 Editing Guide

When editing your properties file, please follow these guidelines.

- Use ' = ' (a space, an equals-sign, and a space) as the property name-value separator.
- Line up property name-value separators so that they are all in the same column.
- Continue lines whose values extend further than 80 characters on the following line under the beginning of the value column.
- Application specific properties follow the convention where CamelCased words in Java code (such as configuration classes) are separated by '-' and are all in lower-case meaning 'CamelCase' becomes 'camel-case'.
- Since a properties file in the `config/` directory will override the properties file contained in the jar, unset properties should have an empty value. That is, if you want to make sure 'foo.prop' does not have a value, set 'foo.prop = '. Otherwise, unexpected results may occur.

#### 2.2.1 Common Application Properties

The table below shows the [common properties to Spring Boot](https://docs.spring.io/spring-boot/docs/current/reference/html/common-application-properties.html) that can be set to configure the application server.

Setting | Description | Sample Value
:------ | :---------- | :-----------
`server.context-path` | Optional context path. Omitting would cause the application to be treated the same as Tomcat's ROOT | `/saml-webview`
`server.ssl.key-alias` | Optional setup for serving SSL from the application. Set this if the default key in your keystore is not named 'mykey'. | `saml-sample`
`server.ssl.key-store` | Optional setup for serving SSL from the application. Location for your private-public key pair. | `${user.home}/.keystore`
`server.ssl.key-store-password` | Optional setup for serving SSL from the application. Password for the file specified by `server.ssl.key-store` | `changeit`
`server.ssl.key-password` | Optional setup for serving SSL from the application. Password for the key aliased by `server.ssl.key-alias` | `changeit`
`server.ssl.key-store-type` | Optional setup for serving SSL from the application. The keystore type. | `JKS`
`server.ssl.trust-store` | Optional setup for serving SSL from the application. Location of your trust store. |  `${user.home}/saml-sample.jks`
`server.ssl.trust-store-password` | Optional setup for serving SSL from the application. Password for the trust store. | `changeit`
`server.ssl.trust-store-type` | Optional setup for serving SSL from the application. The keystore type for the trust store. | `JKS`
`server.port` | Optional setup for serving SSL from the application. Port for serving HTTPS. | `8443`

**NOTE:** There are several properties prefixed with `spring.thymeleaf.` set in the `application.properties` file. These values should not change. If you want the web pages to be in a different directory (thus overriding the default), change only the `spring.thymeleaf.prefix` property value.

#### 2.2.2 Application Specific Settings

The table below shows the configuration settings for this application.

Setting | Description | Sample Value
:------ | :---------- | :-----------
`sampleapp-saml-webview.key-store-file` | Keystore used to identify the application to the IdP. | `file:${user.home}/saml-sample.jks`
`sampleapp-saml-webview.key-store-password` | Password for the keystore. | `changeit`
`sampleapp-saml-webview.key-store-default-key` | Alias for the private key in the keystore. | `saml-sample`
`sampleapp-saml-webview.key-password` | Password for the private key in the keystore. | `changeit`
`sampleapp-saml-webview.idp-metadata-url` | URL to the IdP's metadata (part of SAML2 spec). | `http://www.testshib.org/metadata/testshib-providers.xml`
`sampleapp-saml-webview.entity-i-d` | Entity ID for the application (part of SAML2 spec). | `com:github:argherna:spring:sp`
`sampleapp-saml-webview.idp-discovery-url` | Optional URL to discovery service with a query parameter named `return` that is an encoded URL back to the login of your application. | `https://example.com/discovery?return=https%3A%2F%2F${HOST}%3A${server.port}%2Fsaml%2Flogin`
`sampleapp-saml-webview.idp-discovery-response-url` | Optional URL to service provider that should only be set when the public address of the SP differs from values seen by the application server. It is rare to set this. | `https://different.example.com/app/saml/login`
`sampleapp-saml-webview.default-i-d-p` | Optional URL to a default IDP. This will override the `idp-discovery-url` when set. | `https://example.com/myIdp`
`sampleapp-saml-webview.role-prefix` | Application-specific setting which will scan for values of a SAML2 attribute called `isMemberOf` containing this prefix and set a role. This is completely optional and will not break the application if not found. | `urn:my-ou-prefix`
`sampleapp-saml-webview.metadata-reload-delay-ms` |Configurable delay for reloading metadata (default is 4 hours) | `3600000`

#### 2.2.3 Logger Settings

The table below shows the recommended logger settings. These are [common properties to Spring Boot](https://docs.spring.io/spring-boot/docs/current/reference/html/common-application-properties.html) but with recommended values for this sample application.

Setting | Description | Sample Value
:------ | :---------- | :-----------
`logging.file` | File name for the log file | `spring-security-saml-sample.log`
`logging.path` | Directory to store log files in | `${user.dir}/logs`

Individual loggers can be tuned to a specific level. Prefix all logger names with `logging.level.` and use the logger name given below.

Logger Name | Description | Recommended Value
:---------- | :---------- | :----------------
`com.github.argherna` | Base logger for this sample application | `debug`
`org.springframework` | Base logger for the Spring framework; can be 'noisy' | `warn`
`org.springframework.security.saml` | Base logger for the Spring Security SAML library | `info`
`org.opensaml` | Base logger for the underlying OpenSAML library; can be 'noisy' but useful during setup | `warn` after setup, `debug` during setup
`PROTOCOL_MESSAGE` | Emits message protocol events | `debug` for demo, `info` otherwise
