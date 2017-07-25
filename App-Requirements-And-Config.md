## Requirements

* Java 8
* [Maven 3.3.x](http://maven.apache.org)

## Configuration

### Dependencies

The SAML Sample needs JKS keystores. If you are using a web server to handle SSL, then you will only need 1 otherwise you need at least 2.

For the application's keystore it is recommended that you **copy** (not symlink) your Java installation's `cacerts` file to a location accessible by the application such as your home directory. It's also recommended that you give the file a new name like `~/saml-sample.jks`. This keystore will have 2 jobs. It will act as a trust store if you are using the application to serve HTTPS and it will hold your web server's certificate to allow it to identify itself to your IdP. The rest of this documentation will refer to this keystore as `saml-sample` or `saml-sample.jks`.

#### Import from a Web Server (like Apache or Nginix)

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

#### Import from a Keystore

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


