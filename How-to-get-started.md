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

Before running the app, you'll need to unpack the secrets required to authenticate the users and communicate with the API. These secrets can be found in the `scripts/generate-local-secrets-env.sh` file, however, the file is encrypted.

To decrypt the file, you'll need a [GPG key](https://docs.github.com/en/authentication/managing-commit-signature-verification/generating-a-new-gpg-key) and [git-crypt](https://github.com/AGWA/git-crypt). Create an issue in the repository requesting to be added as a collaborator. Remember to include the public version of your GPG key so we can add you. When the issue has been addressed, you can finally decrypt the secrets by running:

`git-crypt unlock`

Finally, you can run the following command to start the application in development mode with Hot Reloading locally:

`npm start`.

### Deploy application

TBD

### Development environment

#### Editor

We recommend using the [Visual Studio Code](https://code.visualstudio.com/) text editor for working with frontend applications, but any text editor or IDE with sufficient language support works.

Relevant plugins when using Visual Studio Code is:

* [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
* [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
* [vscode-styled-components](https://marketplace.visualstudio.com/items?itemName=jpoissonnier.vscode-styled-components)
* [Jest](https://marketplace.visualstudio.com/items?itemName=Orta.vscode-jest)


## Known issues when starting web client

These issues requires that the docker container is set up and the backend is running.

### User not logged in
This issue might come up if it is the first time you run the project locally.
> Failed to load resource: net:: ERR_CONNECTION_REFUSED

**Fix:** Restart your computer

### Invalid certificates
There might be a possibility that your web browser deems your certificates invalid.\
**Fix:** [Enable "allow insecure host"](https://stackoverflow.com/a/53985755) in Google Chrome will alleviate this issue. 