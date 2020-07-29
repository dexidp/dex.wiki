Dex is an identity service that uses OpenID Connect to drive authentication for other apps.

Dex acts as a portal to other identity providers through "connectors." This lets dex defer authentication to LDAP servers, SAML providers, or established identity providers like GitHub, Google, and Active Directory. Clients write their authentication logic once to talk to dex, then dex handles the protocols for a given backend.
ID Tokens

ID Tokens are an OAuth2 extension introduced by OpenID Connect and dex's primary feature. ID Tokens are JSON Web Tokens (JWTs) signed by dex and returned as part of the OAuth2 response that attest to the end user's identity. An example JWT might look like:

ID Tokens contains standard claims assert which client app logged the user in, when the token expires, and the identity of the user.

Because these tokens are signed by dex and contain standard-based claims other services can consume them as service-to-service credentials. Systems that can already consume OpenID Connect ID Tokens issued by dex include:

    Kubernetes
    AWS STS

For details on how to request or validate an ID Token, see "[Writing apps that use dex](https://github.com/dexidp/dex/blob/master/Documentation/using-dex.md)".

## Kubernetes + dex

Dex's main production use is as an auth-N addon in CoreOS's enterprise Kubernetes solution, Tectonic. Dex runs natively on top of any Kubernetes cluster using Third Party Resources and can drive API server authentication through the OpenID Connect plugin. Clients, such as the Tectonic Console and kubectl, can act on behalf users who can login to the cluster through any identity provider dex supports.

More docs for running dex as a Kubernetes authenticator can be found here.

## Connectors

When a user logs in through dex, the user's identity is usually stored in another user-management system: a LDAP directory, a GitHub org, etc. Dex acts as a shim between a client app and the upstream identity provider. The client only needs to understand OpenID Connect to query dex, while dex implements an array of protocols for querying other user-management systems.

A "connector" is a strategy used by dex for authenticating a user against another identity provider. Dex implements connectors that target specific platforms such as GitHub, LinkedIn, and Microsoft as well as established protocols like LDAP and SAML.

Depending on the connectors limitations in protocols can prevent dex from issuing refresh tokens or returning group membership claims. For example, because SAML doesn't provide a non-interactive way to refresh assertions, if a user logs in through the SAML connector dex won't issue a refresh token to its client. Refresh token support is required for clients that require offline access, such as kubectl.

Dex implements the following connectors:

| Name |supports refresh tokens |supports groups claim 	|status |notes|
| :------------- |:-------------:| :-----:|:-----:|:-------------------:|
| LDAP |	yes |	yes |	stable 	||
| GitHub |	yes |	yes |	stable 	||
| SAML 2.0 |	no 	|yes |	stable 	||
| GitLab |	yes 	|yes |	beta 	||
| OpenID Connect |yes |	no (#1065) |	beta |	Includes Google, Salesforce, Azure, etc.|
| LinkedIn |	yes |	no |	beta 	||
| Microsoft |	yes |	yes 	|beta 	||
| AuthProxy |	no 	|no 	|alpha |Authentication proxies such as Apache2 mod_auth, etc.|
| Bitbucket Cloud |	yes |	yes |	alpha 	||

**Stable, beta, and alpha are defined as:**

* Stable: well tested, in active use, and will not change in backward incompatible ways.
* Beta: tested and unlikely to change in backward incompatible ways.
* Alpha: may be untested by core maintainers and is subject to change in backward incompatible ways.

All changes or deprecations of connector features will be announced in the release notes.

## Reporting a security vulnerability

Due to their public nature, GitHub and mailing lists are NOT appropriate places for reporting vulnerabilities. Please refer to CoreOS's security disclosure process when reporting issues that may be security related.
Getting help

* For feature requests and bugs, file an issue.
* For general discussion about both using and developing dex, join the dex-dev mailing list.
