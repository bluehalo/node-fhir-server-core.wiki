## Overview
We are implementing Authentication based on the [SMART App Auhorization Guide](http://docs.smarthealthit.org/authorization/).  All resources are protected and requires a valid token.  We provide a standard OPEN ID validator that may fit most use cases.  Since not all EHR Authz servers are implemented the same, we make it easy for the implementor to pass in their own validation service specific to their EHR specification.

## Configuration
Configuring the validation is simple.  In the [Config](https://github.com/Asymmetrik/node-fhir-server-core/wiki/Config), you need to set up properties in the 'auth' segment.  To specify your own validator, just override the service property with the PATH to your custom validator.

```javascript
// config.js
{
	auth: {
		protectedResourceClientId: 'protected-resource-id',
		protectedResourceClientSecret: 'protected-resource-secret',
		authorization_endpoint: 'https://sb-auth.smarthealthit.org/authorize',
		token_endpoint: 'https://sb-auth.smarthealthit.org/token',
		registration_endpoint: 'https://sb-auth.smarthealthit.org/register',
		introspection_endpoint: 'https://sb-auth.smarthealthit.org/introspect',
		issuer: 'https://sb-auth.smarthealthit.org/',
		resourceServer: 'https://sb-auth.smarthealthit.org/',
		service: './src/server/utils/auth.openid.service.js'
	}
}
```

#### `protectedResourceClientId`

- **Type:** `string
- **Description:** The client ID given when you register your resource server with the Authorization server.
- **Required:** `Yes`
- **Default:** `none`

#### `protectedResourceClientSecret`

- **Type:** `string
- **Description:** The client secret given when you register your resource server with the Authorization server.
- **Required:** `Yes`
- **Default:** `none`

#### `authorization_endpoint`

- **Type:** `string
- **Description:** The authorize endpoint of the Authorization server.
- **Required:** `Yes`
- **Default:** `none`

#### `token_endpoint`

- **Type:** `string
- **Description:** The token endpoint of the Authorization server.
- **Required:** `Yes`
- **Default:** `none`

#### `registration_endpoint`

- **Type:** `string
- **Description:** The registration endpoint of the Authorization server.  This endpoint is used to let the consumer know where they need to register to gain access to the server.
- **Required:** `No`
- **Default:** `none`

#### `introspection_endpoint`

- **Type:** `string
- **Description:** The introspection endpoint of the Authorization server.  This endpoint is used to validate the token if available.
- **Required:** `No`
- **Default:** `none`

#### `resourceServer`

- **Type:** `string
- **Description:** The url of this resource server.  This is used to validate that the token is granted for this server.
- **Required:** `Yes`
- **Default:** `none`

#### `issuer`

- **Type:** `string
- **Description:** The URL of the Authorization Server.  This is used to validate that the token was generated from the correct source.
- **Required:** `Yes`
- **Default:** `none`

#### `service`

- **Type:** `string
- **Description:** The PATH of the module used to validate the access token.
- **Required:** `Yes`
- **Default:** `./src/server/utils/auth.openid.service.js`