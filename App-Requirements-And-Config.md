## 1 Requirements

* Java 8
* [Maven 3.3.x](http://maven.apache.org)

## 2 Configuration

### 2.1 Dependencies

The SAML Sample needs JKS keystores. If you are using a web server to handle SSL, then you will only need 1 otherwise you need at least 2.

For the application's keystore it is recommended that you **copy** (not symlink) your Java installation's `cacerts` file to a location accessible by the application such as your home directory. It's also recommended that you give the file a new name like `~/saml-sample.jks`. This keystore will have 2 jobs. It will act as a trust store if you are using the application to serve HTTPS and it will hold your web server's certificate to allow it to identify itself to your IdP. The rest of this documentation will refer to this keystore as `saml-sample` or `saml-sample.jks`.

#### 2.1.1 Import from a Web Server (like Apache or Nginix)

Since `saml-sample` will be used to identify this application to the IdP, it will need a copy of your web server's private key inside it. That means it will have to be converted into something that `keytool` can use. The instructions below explain how to take a private key and public certificate created by `openssl` and convert them into a PKCS12 key.

1. Make sure your public certificate and private key are in a location where they are readable (like `~/myhost-pub.cer` and `~/myhost.key`).
1. Run `openssl` to convert both into a single PKCS12 key. Use a value for `ALIAS` in this export that you plan to use when the key is imported into `saml-sample`:

       openssl pkcs12 \
           -export \
           -inkey ~/myhost.key \
           -in ~/myhost-pub.cer \
           -out ~/myhost.p12 \
           -name ALIAS

1. When you run the command above, you'll be prompted for a password. Use the same password as the on on the keystore that this key will eventually be imported into. By default, this is `changeit`.
1. Import the PKCS12 key into `saml-sample.jks`:

       keytool -importkeystore \
           -srckeystore ~/myhost.p12 \
           -srcstoretype pkcs12 \
           -destkeystore ~/saml-sample.jks \
           -deststoretype jks \
           -destalias ALIAS

Your web server's SSL certificate is now installed in `saml-sample.jks`.

#### 2.1.2 Import from a Keystore

If you are not using a web server, you can use the public certificate and private key from your own keystore. We will assume you are using the default keystore `~/.keystore`. By default your public-private key pair has an alias of `mykey` in this keystore. If you used a different alias when you generated your pair, then be sure to specify the `-srcalias` option in the command below.

Run the command below to import your public-private key pair into `saml-sample.jks`:

```
keytool -importkeystore \
    -srckeystore ~/.keystore \
    -destkeystore ~/saml-sample.jks \
    -srcstoretype jks \
    -deststoretype jks \
    -srcstorepass changeit \
    -deststorepass changeit \
    -destalias saml-sample
```

You public-private key pair is now installed in `saml-sample.jks`.

### 2.2 Application Properties

This is a [Spring Boot|https://projects.spring.io/spring-boot/] project, so you can configure this application with just 1 file: `application.properties`, which is an ordinary [Java properties file](https://docs.oracle.com/javase/8/docs/api/java/util/Properties.html#load-java.io.Reader-) with the added feature of expanding [system properties](https://docs.oracle.com/javase/8/docs/api/java/lang/System.html#getProperties--), environment variables and referencing properties in the file through [`${property.name}` expansions](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html).

This file is embedded in the jar for this application so I would recommend that you either edit that copy and rebuild or start your own and place it in the `config` directory of the unpacked archive. The latter is preferred to the former.

The sections below explain the properties you can set along with a sample value.

#### 2.2.1 Common Application Properties

The table below shows the [common properties to Spring Boot](https://docs.spring.io/spring-boot/docs/current/reference/html/common-application-properties.html) that can be set to configure the application server.

Setting | Description | Sample Value
:------ | :---------- | :-----------
`server.context-path` | Optional context path. Omitting would cause the application to be treated the same as Tomcat's ROOT | `/saml-sample`
`server.ssl.key-alias` | Optional setup for serving SSL from the application. Set this if the default key in your keystore is not named 'mykey'. | `saml-sample`
`server.ssl.key-store` | Optional setup for serving SSL from the application. Location for your private-public key pair. | `${user.home}/.keystore`
`server.ssl.key-store-password` | Optional setup for serving SSL from the application. Password for the file specified by `server.ssl.key-store` | `changeit`
`server.ssl.key-password` | Optional setup for serving SSL from the application. Password for the key aliased by `server.ssl.key-alias` | `changeit`
`server.ssl.key-store-type` | Optional setup for serving SSL from the application. The keystore type. | `JKS`
`server.ssl.trust-store` | Optional setup for serving SSL from the application. Location of your trust store. |  `${user.home}/saml-sample.jks`
`server.ssl.trust-store-password` | Optional setup for serving SSL from the application. Password for the trust store. | `changeit`
`server.ssl.trust-store-type` | Optional setup for serving SSL from the application. The keystore type for the trust store. | `JKS`
`server.port` | Optional setup for serving SSL from the application. Port for serving HTTPS. | `8443`

**NOTE*** There are several properties prefixed with `spring.thymeleaf.` presented in the `application.properties` file. These values should not change. If you want the web pages to be in a different directory (thus overriding the default), change only the `spring.thymeleaf.prefix` property value.

#### 2.2.2 Application Specific Settings

The table below shows the configuration settings for this application.

Setting | Description | Sample Value
:------ | :---------- | :-----------

#### 2.2.3 Logger Settings

Setting | Description | Sample Value
:------ | :---------- | :-----------


