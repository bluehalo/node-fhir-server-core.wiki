## Overview
We are implementing Authentication based on the [SMART App Auhorization Guide](http://docs.smarthealthit.org/authorization/).  All resources are protected and requires a valid token.  We provide a standard OPEN ID validator that may fit most use cases.  Since not all OAUTH 2 authorization servers are implemented the same, we allow the implementor to pass in their own validation service specific to their specification.

## Configuration
Configuring the validation is simple.  In the [Config](https://github.com/Asymmetrik/node-fhir-server-core/wiki/Config), you need to set up properties in the 'auth' segment.

```javascript
// config.js
{
	auth: {
		clientId: 'my-client-id',
		secret: 'access token secret',
		protectedResourceClientId: 'protected-resource-id',
		protectedResourceClientSecret: 'protected-resource-secret',
		authorization_endpoint: 'https://sb-auth.smarthealthit.org/authorize',
		token_endpoint: 'https://sb-auth.smarthealthit.org/token',
		registration_endpoint: 'https://sb-auth.smarthealthit.org/register',
		introspection_endpoint: 'https://sb-auth.smarthealthit.org/introspect',
		issuer: 'https://sb-auth.smarthealthit.org/',
		resourceServer: 'https://sb-auth.smarthealthit.org/',
	}
}
```