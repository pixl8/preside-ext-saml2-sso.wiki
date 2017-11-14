Out of the box, this extension will work as an Identity Provider (IDP) for website users. To disable or enable this feature, use the following in your Config.cfc$configure() method:

```
settings.features.samlSsoProvider.enabled = true; // or false
```

This will provide you with an admin user interface in which you can add Service Providers that will be able to use your application as an authentication provider. (TODO, full guide on using the admin UI).

## Customization guide

### Provide alternative response data attributes

If you require non-default data attributes to be passed back to your external Service Provider applications, you can do so my registering your attributes in `Config.cfc` and providing an alternative handler for retrieving attributes for the currently logged in user. For example:

```
// Config.cfc
// configure additional supported attribute:
settings.saml2.attributes.supported.membershipNumber = {
	  friendlyName="MembershipNumber"
	, samlNameFormat="urn:oasis:names:tc:SAML:2.0:attrname-format:uri"
};

// configure alternative attribute retrieval handler
settings.saml2.attributes.retrievalHandler = "mycustom.attribHandlerAction";
```

```
// /handler/MyCustom.cfc
...

private struct function attribHandlerAction() {
	var userDetails = membershipService.getMemberDetails( userId=getLoggedInUserId() );

	return {
		  email            = userDetails.email_address
		, displayName      = userDetails.full_name
		, firstName        = userDetails.first_name
		, lastName         = userDetails.last_name
		, memberShipNumber = userDetails.membership_number
	};
}
...
```

### Provide alternative authentication logic

The extension performs logic to authenticate user's that uses the built-in website user system to check login and to run any additional access conditions that are set against the particular third party Service Provider. To provide your own logic, specify an alternative coldbox handler in `Config.cfc`:

```
settings.saml2.authCheckHandler = "mycustom.authHandlerAction";
```

See `/handlers/Saml2.cfc$authenticationCheck()` for the default implementation.

### Customize your login page

When logging into the system as a result of a Single-Sign-On request, users may be able to see a custom login message that has been entered specifically for the external Service Provider application. 

Your login page should check for a `rc.ssoLoginMessage` variable and display it should it not be empty. You may wish to seek some design input if it has not already been considered.

### Customize your access denied page

When a user does not have access to the external Service Provider application, the system will show the standard access denied message (see [Preside documentation for creating custom access denied pages](https://docs.presidecms.com/devguides/customerrorpages.html#401-access-denied-pages)). In addition, it may send through an editorially created error message specifically for the external Service Provider application.

Your access denied page should check for an `args.accessDeniedMessage` variable and display it should it not be empty. You may wish to seek some design input if it has not already been considered.

### Customize the 'Bad request' page

The extension adds a new system page type, `samlSsoBadRequest`. This page will be shown when the system cannot corrently parse the current single sign on request (e.g. missing SAML XML, etc.).

Your content editors can visit the site tree and customize the content of this page and you may wish to tweak the HTML markup, etc. of the page to match your site's design. You can override the view at `/views/page-types/samlSsoBadRequest/index.cfm`.