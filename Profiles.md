## Overview

We are currently focused on being fully compliant with the [US Core](https://www.hl7.org/fhir/us/core/) implementation of FHIR. In order to do this, we need to offer support for many resource profiles. On this Wiki page you will find all the current resource profiles we are supporting and instructions for how you can use them in an app leveraging [`node-fhir-server-core`](https://github.com/Asymmetrik/node-fhir-server-core/).

## Getting Started

Supporting a profile in your application using [`node-fhir-server-core`](https://github.com/Asymmetrik/node-fhir-server-core/) is very easy. We take care of a lot of the hard work for you like defining arguments, sanitizing arguments, checking scopes, token and user validation, defining routes, and converting the data into compliant US Core resources. All profiles are opt-in only and to tell the core server that you want to support a particular profile, you just need to provide the service that conforms to the profiles interface and the versions you intend to support. There are other configuration options available which will be covered below.

Here is a simple example of setting up a config object to be used in [`node-fhir-server-core`](https://github.com/Asymmetrik/node-fhir-server-core/). In particular, pay attention to the profiles section in `config.js`.

```javascript
// config.js
const { VERSIONS } = require('@asymmetrik/node-fhir-server-core/constants');

module.exports = {
  server: {
    port: 3000
  },
  profiles: {
    // These profile keys, e.g. patient, observation, etc
    // are defined in the Profile Configuration section below
    patient: {
      service: path.resolve('./src/patient/patient.service.js'),
      versions: [ VERSIONS.STU3 ]
    }
  }
};

// app.js
// Assuming you have already installed all the required dependencies
const fhirServerCore = require('@asymmetrik/node-fhir-server-core');
const config = require('./config');

fhirServerCore(config).then(server => {
  server.logger.verbose('Server is up and running!');
}).catch(console.error);
```

## Profile Configuration

Profiles have the following configuration options:

#### `service`

- **Type:** `string|object`
- **Description:** Path to a service module or the actual module itself (e.g. `require('path/to/service')`).
- **Required:** `Yes`
- **Default:** `none`

#### `versions`

- **Type:** `Array<string>
- **Description:** An array of strings containing the versions you intend to support. You cannot add anything you want here, only valid versions supported in core will be used. See [`exports.VERSIONS`](https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/constants.js) in the constants file.
- **Required:** `Yes`
- **Default:** `none`

#### `corsOptions`

- **Type:** `object`
- **Description:** Set profile specific cors options. These will override the default `corsOptions` set in the server config.  Please see [https://github.com/expressjs/cors#configuration-options](https://github.com/expressjs/cors#configuration-options) for details. The `methods` configuration will not be honored if specified here. This is controlled by `@asymmetrik/node-fhir-server-core` and cannot be overridden.
- **Required:** `No`
- **Default:** `none`

## Profile(s) Interface

## Profile(s) Information

## Additional Resources

#### Profile Specifications

* [AllergyIntolerance](https://www.hl7.org/fhir/us/core/StructureDefinition-us-core-allergyintolerance.html)
* [CarePlan](https://www.hl7.org/fhir/us/core/StructureDefinition-us-core-careplan.html)
* [CareTeam](https://www.hl7.org/fhir/us/core/StructureDefinition-us-core-careteam.html)
* [Condition](https://www.hl7.org/fhir/us/core/StructureDefinition-us-core-condition.html)
* [Device](https://www.hl7.org/fhir/us/core/StructureDefinition-us-core-device.html)
* [DiagnosticReport](https://www.hl7.org/fhir/us/core/StructureDefinition-us-core-diagnosticreport.html)
* [Goal](https://www.hl7.org/fhir/us/core/StructureDefinition-us-core-goal.html)
* [Immunization](https://www.hl7.org/fhir/us/core/StructureDefinition-us-core-immunization.html)
* [Location](https://www.hl7.org/fhir/us/core/StructureDefinition-us-core-location.html)
* [Medication](https://www.hl7.org/fhir/us/core/StructureDefinition-us-core-medication.html)
* [MedicationRequest](https://www.hl7.org/fhir/us/core/StructureDefinition-us-core-medicationrequest.html)
* [MedicationStatement](https://www.hl7.org/fhir/us/core/StructureDefinition-us-core-medicationstatement.html)
* [Organization](https://www.hl7.org/fhir/us/core/StructureDefinition-us-core-organization.html)
* [Patient](https://www.hl7.org/fhir/us/core/StructureDefinition-us-core-patient.html)
* [Practitioner](https://www.hl7.org/fhir/us/core/StructureDefinition-us-core-practitioner.html)
* [Procedure](https://www.hl7.org/fhir/us/core/StructureDefinition-us-core-procedure.html)
* [Results](https://www.hl7.org/fhir/us/core/StructureDefinition-us-core-observationresults.html)
* [SmokingStatus](https://www.hl7.org/fhir/us/core/StructureDefinition-us-core-smokingstatus.html)
