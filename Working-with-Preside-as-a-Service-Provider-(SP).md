As of v3.0.0, this extension allows you to work with external Identity Providers (IDPs), turning your Preside application into a Service Provider (SP).

The framework allows you to define IDPs from which you can authenticate users. At this stage, logic to auto-login is not provided, your own code will take a completed authentication request with an IDP and continue to either register or auto-login the authenticated user.

## Enabling the feature

Add the following to your application's `Config.cfc$configure()` method:

```
settings.feature.samlSsoConsumer.enabled = true;
```

## Defining an IDP

### 1. Define in Config.cfc

IDPs are defined in your Config.cfc. For example:

```
settings.saml2.identityProviders = settings.saml2.identityProviders ?: {};
settings.saml2.identityProviders.myIdp = {
	  postAuthHandler = "admin.myIdp.postAuth"
	, loginUrl        = "/myIdpLogin/"
};
```

The `postAuthHandler` is a private handler action that will be invoked after a successful SAML2 assertion response from the IDP containing user credentials.

The `loginUrl` is the URL, prefixed with your site's domain, that will initialize the single sign on process.

### 2. Define title and description

Title and description for your identity provider must be defined in `/i18n/saml2/identityProviders.properties`. Title and description keys must be prefixed with the ID of the IDP. For example:

```
myIdp.title=My IDP
myIdp.description=Single Sign On with My IDP for secure access to the administrator
```

### 3. Define postAuthHandler

As described in step 1, your postAuthHandler will be used to either login the user, or do something else. See example below for expected arguments:

```
/**
 * After successful auth with SAML sso, we get here.
 * Do the magic to register / autologin
 */
private void function postAuth( event, rc, prc, samlResponse={}, issuerEntity={}, relayState="", samlXml="" ) {
	var userEmail   = arguments.samlResponse.nameId     ?: "";
	var attributes  = arguments.samlResponse.attributes ?: {};
	var loggedIn    = myLoginService.doSamlLogin( userEmail, attributes );

	if ( loggedIn ) {
		// redirect, or do other stuff
	}
}
```

### 4. Activation through the UI

Once registered in config/code, your IDP requires uploading of MetaData + enabling through the admin. In the admin, navigate to **System -> SAML2 Single Sign On -> Identity Providers (tab)**. From there, find your IDP and click on its name. You should now see a form to enter Metadata from your IDP and a switch to enable the provider.

### 5. Getting SP metadata to pass to your IDP

In the admin, navigate to **System -> SAML2 Single Sign On -> Download metadata (tab)**. You can find the MetaData under the **Service Provider Metadata** sub-tab.