The system securely signs its SAML responses in order to verify the integrity of the response. In order to do this, the system requires access to a private/public key pair.

The *default* implementation of this requires a Java `keystore` to be present in the file system that contains your secure keys. Configuration options in your Config.cfc or through environment variables provide the credentials to access the keystore. 

### Generating a keystore

The default configured location for the store is at `/uploads/saml2/keystore`, the following commandline command will generate the keystore with a self signed certificate (which is sufficient for this use case):

```
keytool -genkey -alias saml2key -keyalg RSA -keystore /path/to/site/uploads/saml2/keystore -storepass "astrongpassword" -keysize 2048 -keypass "astrongpassword"
```

This will create a file `keystore` that contains a private/public key pair with an alias of `saml2key`. Both the keystore and key are "secured" with the password, `astrongpassword` (you should, of course, use your own passwords here).

### Telling the system about the keystore

#### Method 1: Environment variables

The application will detect the following environment variables on the host system and use them to setup access to your keystore file:

* `PRESIDE_SAMLKEYSTOREFILE` full filesystem path to the keystore file
* `PRESIDE_SAMLKEYSTOREPASSWORD` password to access the keystore
* `PRESIDE_SAMLCERTALIAS` alias of the certificate within the store
* `PRESIDE_SAMLCERTPASSWORD` password of the certificate within the store

#### Method 2: Injected Configuration

If the system detects a json file at `/application/config/.injectedConfiguration`, it will read the variables defined there and make them available to the application. Use the following variables to inject SAML settings:

```
{
	// ...
	"samlKeyStoreFile"     : "/path/to/keystore",
	"samlKeyStorePassword" : "somepassword",
	"samlCertAlias"        : "samlkey",
	"samlCertPassword"     : "keypassword",
	// ...
}
```
#### Method 3: In plain Config.cfc (not recommended)

You can store the keystore location and credentials directly in your application's config.cfc with:

```
settings.saml2.keystore = {
	  filepath     = ExpandPath( "/uploads/saml2/keystore" )
	, password     = "astrongpassword"
	, certAlias    = "saml2key"
	, certPassword = "astrongpassword"
};
```

### Using your own logic

If you require a more secure approach (the above should be 'ok' in many SSO scenarios), you can override the core logic to supply keys to the system in any way you like.

To do this, add your own `/services/SamlKeyStore.cfc` file that supplies the following methods (that take no arguments):

* `getPrivateKey()`, should return a `sun.security.provider.DSAPrivateKey` Java object
* `getCert()`, should return a `sun.security.x509.X509CertImpl` Java object
* `getFormattedX509Certificate()`, should return a formatted X509 Certificate string (formatted as you would expect it to appear in your application's metadata file)