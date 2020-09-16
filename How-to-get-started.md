## Local setup

### Get the app running

#### Clone the project

Run one of the following commands:

* SSH: `git clone git@github.com:Itera/mad-learning-web.git`; or
* HTTPS: `git clone https://github.com/Itera/mad-learning-web.git`.

Cloning with SSH is the recommended approach due to potential hassles with authentication when using HTTPS.

### Install dependencies

#### Node

Make sure you have Node installed on your computer. If not, we recommend you to [install Node](https://nodejs.org/en/) version 12.18.4 — which is the current LTS version at the time of this writing.

How you choose to install Node is up to you, but we recommend you to also install `nvm` or a similar tool to manage your Node versions — as you might end up working on other frontend applications that need another version of Node.

#### NPM dependencies

Run the following command *inside the root folder of the cloned project* to install all of the app's NPM dependencies:

`npm install`.

We use the `npm` package manager instead of `yarn`. There's no particularly important reason for why we've choosen the former over the latter, but we opted for using `npm` since it's the default package manager that comes with a standard Node installation. Previously, `yarn` might have had an edge over `npm` due to its lockfile, but this short-coming has since been remedied.

### Run the application locally

Run the following command to start a local instance of the application in development mode with Hot-Reloading enabled:

`npm start`.

### Deploy application

TBD