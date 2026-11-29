# Intro to OAuth2, OpenIDConnect and JWT

- OAuth 2: delegating authorization with access tokens
- OIDC: authentication
- JWT: token format used by OIDC and most OAuth 2 implementations

## JSON Web Tokens

- info about issuer and subject
- trust relationship - key exchange
- agreed upon subset of crypto algos
- simpler than SAML
	- but more complicated than Simple Web Token
- de facto standard for OIDC and OAuth 2
- structure
	- header
		- metadata
		- algo and keys
	- claims
		- Extracted to [[2025-03-27-jwt-standard-claims]]
		- app-defined claims
- nuget: `Microsoft.IdentityModel.Tokens.JWT`

## Intro to OAuth 2

- goal: authorization, controlling access to resources
- analogy: valet parking : master key and valet k

![[Pluralsight course - Intro to OAuth2 - OpenIDConnect and JWT 2023-05-08 16.02.03.excalidraw]]

- access code vs access token
- can use fragment identifier so doesn't get sent to server / leak
	- (implicit flow)

## OpenID Connect

- Authentication is not the purpose as it doesn't have enough features to do securely
	- but is regularly abused for that purpose
	- e.g. by setting the scope as "signin"
	- i.e. get the token, assume they have authenticated
		- not a good assumption and gives too much trust
	- allows malicious app to take your access token and it to impersonate you in another app
- openid.net/connect
- Players
	- IdP
		- authorization endpoint
		- token endpoint
		- user info endpoint
	- user agent
		- client
- audience claim must be the app making the request
	- this is what was missing from naive implementation that allowed impersonation

## OAuth 2 Concerns and Criticism

- started as "Web Authorization Protocol"
- "Framework" to build your own protocol
- some `MUST`s but also lots of `SHOULD` and `MAY`
	- See [[IETF RFC 2119]]
- Token is not bound to the HTTP request
	- "Bearer token"
		- can impersonate unless HTTPS
		- lots of advice on dealing with SSL errors say to just ignore the errors
	- security theater / spoofing