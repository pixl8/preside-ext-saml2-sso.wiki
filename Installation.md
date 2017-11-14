In the terminal, from the root of your Preside application, use either the CommandBox or Git Submodule approach below to install the extension. For Preside 10.8 and below, see additional instructions, below.

## CommandBox approach (preferred)

```
box install preside-ext-saml2-sso
```

## Submodule approach (avoid if possible!)

```
git submodule add https://github.com/pixl8/preside-ext-saml2-sso.git application/extensions/preside-ext-saml2-sso
```

## Preside 10.8 and below

For those using 10.8 and below: 

1. Login to the preside admin
2. Open up the Preside developer console and enter:

```
extension enable preside-ext-saml2-sso
reload all
```
