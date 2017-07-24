### Instructions

1. Generate a default keystore in your home directory (will be named `~/.keystore`). If you already have one, use that.
1. Copy the JDK's `cacerts` file to your home directory. This will double as the trust store and as your certificate to testshib.org.
1. Import the private key from your default keystore into `cacerts` using the `-importkeystore` command from `keytool`.
1. Configure `spring-security-saml-webview-sample`.
1. Run it.
1. Navigate to https://localhost:8443/saml-sample/saml/metadata. This will download the file `spring_saml_metadata.xml`.
1. Navigate to https://www.testshib.org/register.html to upload the metadata file.

You are ready to test your installation with testshib.org.

