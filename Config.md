## Overview




## Configurations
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
		resourceServer: 'http://myserver.com',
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
	profiles: {
		stu3: {
			patient: {
				service: './patient/patient.controller',
				corsOptions: {
					// Have a different max age for all the routes in the patient profile
					maxAge: 3600
				}
			},
			observation: {
				service: require('./observation/observation.controller'),
				corsOptions: {
					// Disable cors on this profile, maybe this is for internal use only
					origin: false
				}
			}
		}
	}
}

```