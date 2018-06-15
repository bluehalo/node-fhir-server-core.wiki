## Quick Overview

The core FHIR server is intended to simplify the process of standing up your own FHIR server. We try to abstract a lot of the security and boilerplate away so all you need to do is setup some basic configurations, and make queries. In this getting started guide, we will walk through installing all the dependencies, configuring the server, adding support for a profile, and querying for your FHIR data.

## Creating a server

**You must have Node >= 7.7 installed**.  You can use [Homebrew](https://brew.sh/) (macOS), [nvm](https://github.com/creationix/nvm#installation) (macOS/Linux), or [nvm-windows](https://github.com/coreybutler/nvm-windows#node-version-manager-nvm-for-windows) to easily install Node. If you prefer to download directly from node, you can find the [download links here](https://nodejs.org/en/).

Once you have node installed, install node-fhir-server-core.

```shell
## Install with yarn
yarn add git+https://github.com/Asymmetrik/node-fhir-server-core.git
```

Now that you have all of your dependencies installed, it's time to start building our server. We'll start by deciding what profiles and interactions to support. For complete documentation on profiles and how they work, please see the [Profile](https://github.com/Asymmetrik/node-fhir-server-core/wiki/Profile) wiki.

For the sake of this guide, we are going to only support one profile and we will support only the read interaction for that profile. Let's create a file called `patient.service.js`. The interactions are how people can interact with a profile, essentially the basic CRUD (create, read, update, and delete) operations.

```javascript
// Each method must return a promise and will receive a set of sanitized arguments and a logger instance
// The implementations here change depending on your backend, this is where you need to do your queries
// to retrieve data, for the example, we are going to return json objects to keep things simple.

// This method is required for any profile because the server needs it to generate a conformance statement
module.exports.count = (args, logger) => new Promise ((resolve, reject) => {
  // Let's assume we only have one patient currently, this method needs to return a number
  resolve(1);
});

// This method is for searching
module.exports.search = (args, logger) => new Promise ((resolve, reject) => {
  // This method needs to return an array of patients
  // You will need to implement findPatientsWithArgs yourself
  let patients = findPatientsWithArgs(args);
  // Make sure to return an array
  resolve(patients);
});

// This method is for searching by id
module.exports.searchById = (args, logger) => new Promise ((resolve, reject) => {
  // This method needs to return a single patient
  // You will need to implement findPatientsWithArgs yourself
  let patient = findPatientById(args.id);
  // Make sure to return an array
  resolve(patient);
});
```

