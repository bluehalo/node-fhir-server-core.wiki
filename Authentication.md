## Overview
We are implementing Authentication based on the [SMART App Authorization Guide](http://docs.smarthealthit.org/authorization/).  All resources are protected and requires a valid token.  We provide a standard OPEN ID validator that may fit most use cases.  Since not all EHR Authz servers are implemented the same, we make it easy for the implementor to pass in their own validation service specific to their EHR specification.

## Token Validation
All protected endpoints requires a valid access_token.  The request must include an Authorization header that presents the access_token as a “Bearer” token.  The token is then verified based on your EHR Authz requirements.  
Based on the SMART App Authorization Guide - "The EHR’s FHIR resource server validates the access token and ensures that it has not expired and that its scope covers the requested FHIR resource. The resource server also validates that the aud parameter associated with the authorization (see above) matches the resource server’s own FHIR endpoint. The method used by the EHR to validate the access token is beyond the scope of this specification but generally involves an interaction or coordination between the EHR’s resource server and the authorization server."


## Configuration
Please refer to the [Config](https://github.com/Asymmetrik/node-fhir-server-core/wiki/Config) page for more information on how to configure the authorization portion of the app.

