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

### Supported Profiles

We support the following profiles. The `profile_name` can be substituted anywhere in this document you see `profile_name` and the `profile_key` is the property you use in the profiles config object.

| profile_name         | profile_key            |
|----------------------|------------------------|
| AllergyIntolerance   | `allergyintolerance`   |
| CarePlan             | `careplan`             |
| CareTeam             | `careteam`             |
| Condition            | `condition`            |
| Device               | `device`               |
| DiagnosticReport     | `diagnosticreport`     |
| Goal                 | `goal`                 |
| Immunization         | `immunization`         |
| Location             | `location`             |
| Medication           | `medication`           |
| MedicationRequest    | `medicationrequest`    |
| MedicationStatement  | `medicationstatement`  |
| Observation          | `observation`          |
| Organization         | `organization`         |
| Patient              | `patient`              |
| Practitioner         | `practitioner`         |
| Procedure            | `procedure`            |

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

Currently each and every profile you intend to support, must conform to this interface. None of the profiles need extra methods at the moment but if/when they do, we will add a section to this Wiki documenting those as well on a per profile basis. The three methods that must be implemented in your service are `getCount`, `get<profile_name>`, and `get<profile_name>ById`. For example, in a patient service, you need three methods exported, `getCount`, `getPatient`, and `getPatientById`. Each method must also return a promise and will receive the following three arguments:

- `req` - The request object from Express
- `logger` - A Winston logger instance used by [`node-fhir-server-core`](https://github.com/Asymmetrik/node-fhir-server-core/).
- `context` - An object containing some information that may be useful when you are performing queries.

Here are some descriptions and examples of those three methods.

#### `getCount`

- **Description:** Return the number of resources of this type in your data store.
- **Return:** `Promise.<number, Error>`
- **Routes:** No specific route, this is required to support count in the capability statement under `[version]/metadata`.
- **Example:**
```javascript
module.exports.getCount = (req, logger, context) => new Promise((resolve, reject) => {
	logger.info(`Version >>> ${context.version}`);
	db.patients.count((err, count) => {
		if (err) {
			logger.error('Error with Patient.getCount');
			return reject(err);
		}
		return resolve(count);
	});
});
```

#### `get<profile_name>`

- **Description:** Get the resource given one of several valid argument(s) and/or  combination(s) of arguments in the req.query.
- **Return:** `Promise.<object, Error>`
- **Routes:** Enables `/[version]/[profile_name]` via GET and `/[version]/[profile_name]/_search` via POST
- **Example:**
```javascript
module.exports.getPatient = (req, logger, context) => new Promise((resolve, reject) => {
	let query = buildQuery(req.query);
	db.patients.find(query, (err, patients) => {
		if (err) {
			logger.error('Error with Patient.getPatient');
			return reject(err);
		}
		return resolve(patients);
	});
});
```

#### `get<profile_name>ById`

- **Description:** Get the patient given an id in the req.params.
- **Return:** `Promise.<object, Error>`
- **Routes:** Enables `[version]/[profile_name]/:id` via GET
- **Example:**
```javascript
// In patient service
module.exports.getPatientById = (req, logger, context) => new Promise((resolve, reject) => {
	db.patients.find({ _id: req.params.id }, (err, patient) => {
		if (err) {
			logger.error('Error with Patient.getPatientById');
			return reject(err);
		}
		return resolve(patient);
	});
});
```

## Profile(s) Arguments

Consult the table below to view any and all arguments supported by individual profiles. They all support this set of [common arguments](https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/common.arguments.js) as well as the ones defined in the argument files below.

| Profile              | Profile Arguments            |
|----------------------|------------------------------|
| AllergyIntolerance   | [https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/allergyintolerance/allergyintolerance.arguments.js](https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/allergyintolerance/allergyintolerance.arguments.js)|
| CarePlan             | [https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/careplan/careplan.arguments.js](https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/careplan/careplan.arguments.js)|
| CareTeam             | [https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/careteam/careteam.arguments.js](https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/careteam/careteam.arguments.js)|
| Condition            | [https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/condition/condition.arguments.js](https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/condition/condition.arguments.js)|
| Device               | [https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/device/device.arguments.js](https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/device/device.arguments.js)|
| DiagnosticReport     | [https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/diagnosticreport/diagnosticreport.arguments.js](https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/diagnosticreport/diagnosticreport.arguments.js)|
| Goal                 | [https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/goal/goal.arguments.js](https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/goal/goal.arguments.js)|
| Immunization         | [https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/immunization/immunization.arguments.js](https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/immunization/immunization.arguments.js)             |
| Location             | [https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/location/location.arguments.js](https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/location/location.arguments.js)|
| Medication           | [https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/medication/medication.arguments.js](https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/medication/medication.arguments.js)|
| MedicationRequest    | [https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/medicationrequest/medicationrequest.arguments.js](https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/medicationrequest/medicationrequest.arguments.js)|
| MedicationStatement  | [https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/medicationstatement/medicationstatement.arguments.js](https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/medicationstatement/medicationstatement.arguments.js) |
| Observation          | [https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/observation/observation.arguments.js](https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/observation/observation.arguments.js)|
| Organization         | [https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/organization/organization.arguments.js](https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/organization/organization.arguments.js)|
| Patient              | [https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/patient/patient.arguments.js](https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/patient/patient.arguments.js)| 
| Practitioner         | [https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/practitioner/practitioner.arguments.js](https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/practitioner/practitioner.arguments.js)|
| Procedure            | [https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/procedure/procedure.arguments.js](https://github.com/Asymmetrik/node-fhir-server-core/blob/master/src/server/profiles/procedure/procedure.arguments.js)   |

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
