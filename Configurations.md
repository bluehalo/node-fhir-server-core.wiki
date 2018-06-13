## Overview
The config drives the entire server.  We try to make it easy to adopt this solution by passing in which part of the server you want to use.  There are 3 main sections of the config.  

#### Auth
This section of the config drives the authentication layer of the server.  If the EHR Authz server provides you with an introspection endpoint, fill that into the Auth section.  The core library comes with a common validator that utilizes the introspection endpoint to validate the token.  If the EHR Authz server does not provide an introspection endpoint, or if the common validator doesn't fit your usecase, you can write your own adaptor and hook that into the server by passing in the PATH of the validator module into the auth.service configuration.

#### Server
This section of the config sets up the [Express](https://expressjs.com/) framework and certain middleware.  You can specify which port your app runs on, the cors options, and ssl support.  For more information, scroll down to the description of each property below.

#### Profiles
This section of the config sets up which version of the FHIR specification you want to support and which resource from that version you want to support.  You can support multiple versions.  The core library will automatically set up all of the routes and required parameters for each version and resource.

## Configurations
Here is an example config with all the currently supported options. See descriptions below.

```javascript
{
	auth: {
		protectedResourceClientId: 'protected-resource-id',
		protectedResourceClientSecret: 'protected-resource-secret',
		authorization_endpoint: 'https://sb-auth.smarthealthit.org/authorize',
		token_endpoint: 'https://sb-auth.smarthealthit.org/token',
		registration_endpoint: 'https://sb-auth.smarthealthit.org/register',
		introspection_endpoint: 'https://sb-auth.smarthealthit.org/introspect',
		issuer: 'https://sb-auth.smarthealthit.org/',
		resourceServer: 'https://myserver.com/',
		jwkSet: {
			keys: [{
				kty: 'RSA',
				e: 'AQAB',
				kid: 'rsa1',
				alg: 'RS256',
				n: 'big_string'
			}]
		}
	},
	server: {
		port: 3000,
		corsOptions: {
			maxAge: 86400
		},
		sessionStore: null,
		ssl: {
			key: 'path/to/key.pem',
			cert: 'path/to.cert.pem'
		},
		publicDirectory: '/path/to/public'
	},
	logging: {
		level: 'debug'
	},
        events: {
                auditEvent: service.writeAuditEventRecords,
                provenance: service.writeProvenanceRecords,
        },
	profiles: {
		patient: {
			service: './patient/patient.controller',
                        versions: [ VERSIONS.STU3 ],
			corsOptions: {
				// Have a different max age for all the routes in the patient profile
				maxAge: 3600
			}
		},
		observation: {
			service: require('./observation/observation.controller'),
                        versions: [ VERSIONS.STU3 ]
			corsOptions: {
				// Disable cors on this profile, maybe this is for internal use only
				origin: false
			}
		}
	}
}
```

#### `auth.protectedResourceClientId`

- **Type:** `string`
- **Description:** The Client ID given to this resource server to authorize the resource server to make calls to the introspection endpoint of the authentication server. This is only required if this resource server is using introspection when verifying a token.
- **Required:** false
- **Default:** undefined

#### `auth.protectedResourceClientSecret`

- **Type:** `string`
- **Description:** The Client Secret given to this resource server to authorize the resource server to make calls to the introspection endpoint of the authentication server. This is only required if this resource server is using introspection when verifying a token.
- **Required:** false
- **Default:** undefined

#### `auth.authorization_endpoint`

- **Type:** `string`
- **Description:** The endpoint a client application must use to receive an access code as described by the OAuth2 standard.
- **Required:** true
- **Default:** undefined

#### `auth.registration_endpoint`

- **Type:** `string`
- **Description:** The endpoint a client application must use to register their application with the authentication server.
- **Required:** false
- **Default:** undefined

#### `auth.token_endpoint`

- **Type:** `string`
- **Description:** The endpoint a client application must use to receive an access token as described by the OAuth2 standard.
- **Required:** true
- **Default:** undefined

#### `auth.introspection_endpoint`

- **Type:** `string`
- **Description:** The endpoint the resource server calls to introspect the token as described by RFC 662 OAuth 2.0 Token Introspection. If the authentication server does not support introspection, this is not required.
- **Required:** false
- **Default:** undefined

#### `auth.issuer`

- **Type:** `string`
- **Description:** The name of the authentication server. All access tokens should have an `iss` value set to this value, otherwise they will not pass validation.
- **Required:** true
- **Default:** undefined

#### `auth.resourceServer`

- **Type:** `string`
- **Description:** The URL of this server.  This is also the AUD of the token and is used to verify that the token is generated specifically for this server.
- **Required:** true
- **Default:** undefined

#### `auth.jwkSet`

- **Type:** `object`
- **Description:** A JSON Web Key (JWK) as described by RFC 7517. If there is more than one key, they each must have a key identifier `kid` so that the resource server knows which key to use when verifying a given access token. If you are using a private key to verify the signature, use `secret`.
- **Required:** false
- **Default:** undefined

#### `server.port`

- **Type:** `number`
- **Description:** Port the express app will listen to.
- **Required:** Yes
- **Default:** `none`

#### `server.corsOptions`

- **Type:** `object`
- **Description:** Any default cors options you would like applied to all routes. Please see [https://github.com/expressjs/cors#configuration-options](https://github.com/expressjs/cors#configuration-options) for details. The `methods` configuration will not be honored if specified here. That is the only option controlled by `@asymmetrik/node-fhir-server-core` and cannot be overridden.
- **Required:** No
- **Default:** `none`

#### `server.sessionStore`

- **Type:** `object`
- **Description:** Instance of an `express-session`. Depending on your back end, you can create and configure your own session store and pass it in. For example:

```javascript
const session = require('express-session');
const expressSessionStore = session({
	resave: true,
	saveUninitialized: true,
	secret: appConfig.auth.sessionSecret,
	cookie: appConfig.auth.sessionCookie,
	store: new MongoStore({
		mongooseConnection: connection,
		collection: appConfig.auth.collection
	})
});

const fhirConfig = {
	server: {
		sessionStore: expressSessionStore
	}
}
```
- **Required:** No
- **Default:** `none`

#### `server.ssl.key`

- **Type:** `string`
- **Description:** Path to your private key. See [Contributor's guide](./.github/CONTRIBUTING.md#generate-self-signed-certs) for how to generate a self-signed cert for local development.
- **Required:** No. If you want to setup express to use ssl, you need both a key and cert.
- **Default:** `none`

#### `server.ssl.cert`

- **Type:** `string`
- **Description:** Path to your certificate. See [Contributor's guide](./.github/CONTRIBUTING.md#generate-self-signed-certs) for how to generate a self-signed cert for local development.
- **Required:** No. If you want to setup express to use ssl, you need both a key and cert.
- **Default:** `none`

#### `server.publicDirectory`

- **Type:** `string`
- **Description:** Path to your public directory. Some certificate authorities need to validate your server, for example, Let's Encrypt. You can use this to enable a public directory to serve the challenge file from `/.well-known/acme-challenge`.
- **Required:** No.
- **Default:** `none`

#### `logging.level`
> Currently this is the only logging configuration supported. We use Winston for logging and will eventually add support for more options.

- **Type:** `string`
- **Description:** Logging level to use for Winston. Logging level can be anything supported by Winston. See https://github.com/winstonjs/winston#using-logging-levels.
- **Required:** No
- **Default:** `error`

#### `events.auditEvent`
> Subscribe to incidents that create audit events.

- **Type:** `function`
- **Description:** Occasionally certain security/privacy related events occur on the server and those events need to be recorded. You can subscribe to audit events with any function that will receive an AuditEvent resource anytime these events occur. The scope of these events may increase over time so it is up to you to decide what to do with them based on their internal values.
- **Required:** No. However we strongly advise you use this.
- **Default:** `none`
- **Example:**

```javascript
// In config object
{
	events: {
		// This function is inlined just for the example, probably better to have in a service somewhere
		auditEvent: function (auditEventResource) {
			// insert the resource into your DB here
		}
	}
}
```

#### `events.provenance`
> Subscribe to incidents that create provenance resources.

- **Type:** `function`
- **Description:** Provenance resources are created when a resource changes "how it came to be". This means on updates, creates, and deletes. These are useful for tracking these kinds of changes. When the server adds write support, this will be very useful. Until then, we are not emitting these events.
- **Required:** No. However we strongly advise you use this.
- **Default:** `none`
- **Example:**

```javascript
// In config object
{
	events: {
		provenance: function (provenanceResource) {
			// insert the resource into your DB here
		}
	}
}
```

#### `profiles[key]`
All profiles configurations are defined in the profiles section, [https://github.com/Asymmetrik/node-fhir-server-core/wiki/Profiles#profile-configuration](https://github.com/Asymmetrik/node-fhir-server-core/wiki/Profiles#profile-configuration). There are also examples of them in the [Getting Started](https://github.com/Asymmetrik/node-fhir-server-core/wiki/Profiles#getting-started) section of the Profiles wiki page.
