## Quick Overview

The core FHIR server is intended to simplify the process of standing up your own FHIR server. We try to abstract a lot of the security and boilerplate away so all you need to do is setup some basic configurations, and make queries.

## Creating a server

**You must have Node >= 7.7 installed**.  You can use [Homebrew](https://brew.sh/) (macOS), [nvm](https://github.com/creationix/nvm#installation) (macOS/Linux), or [nvm-windows](https://github.com/coreybutler/nvm-windows#node-version-manager-nvm-for-windows) to easily install Node. If you prefer to download directly from node, you can find the [download links here](https://nodejs.org/en/).

Once you have node installed, install node-fhir-server-core.

```shell
## Install with yarn
yarn add git+https://github.com/Asymmetrik/node-fhir-server-core.git
```

