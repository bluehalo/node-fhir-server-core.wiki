## Overview
We are implementing Authentication based on the [SMART App Authorization Guide](http://docs.smarthealthit.org/authorization/).  All resources are protected and requires a valid token.  We provide a standard OPEN ID validator that may fit most use cases.  Since not all EHR Authz servers are implemented the same, we make it easy for the implementor to pass in their own validation service specific to their EHR specification.

"The EHR’s FHIR resource server validates the access token and ensures that it has not expired and that its scope covers the requested FHIR resource. The resource server also validates that the aud parameter associated with the authorization (see above) matches the resource server’s own FHIR endpoint. The method used by the EHR to validate the access token is beyond the scope of this specification but generally involves an interaction or coordination between the EHR’s resource server and the authorization server." - SMART App Authorization Guide


### Registering AUTH Server
You will need to register your working server with an EHR AuthZ server.  This will provide you with a client_id and client_secret that you will need to configure into your server.  Once you are registered, you should also get the endpoints necessary to create an access token.  Place these endpoints into the config.

#### Authorize Endpoint
This endpoint allows a client to generate a code.  This code is then exchanged for an access tokenb.  The client will need to send in the necessary information for the Auth server to validate.  Once it's validated, it will redirect the request with the code to the redirect_uri it was re.

#### Token Endpoint
This endpoint is used by the client to exchange their code for an access token.

#### Introspection Endpoint
This endpoint is used by the resource server to validate the access token.

## Configuration
Please refer to the [Config](https://github.com/Asymmetrik/node-fhir-server-core/wiki/Config) page for more information on how to configure the authorization portion of the app.

