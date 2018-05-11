## Overview
We are implementing Authentication based on the [SMART App Auhorization Guide](http://docs.smarthealthit.org/authorization/).  All resources are protected and require a valid token.  Since not all OAUTH 2 authorization servers are the same, we allow the implementor to pass in their own validation service specific to their use.  We do however provide a common OPEN ID validator that should be standard in most use cases.

## Configuration
Configuring the validation is simple.  In the [Config](https://github.com/Asymmetrik/node-fhir-server-core/wiki/Config), you need to specify the service you want to use to validate the TOKEN.