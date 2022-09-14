If you only want to work on the Frontend and have a low powered laptop (or don't want to use Docker), you can develop the frontend website just using Node.js and yarn.

## Coding Environment
[Visual Studio Code](https://code.visualstudio.com/) is highly recommended for beginners to write Javascript and execute git commands. ([Working with Javascript](https://code.visualstudio.com/docs/nodejs/working-with-javascript), [Working with Git](https://code.visualstudio.com/docs/editor/versioncontrol#_git-support)) After downloading the VS Code, go to the Extension Tab on the sidebar. You can install many useful extensions for frontend development:
- [Docker](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker) - The Docker extension makes it easy to build, manage and deploy containerized applications from Visual Studio Code.
- [React/Redux/GraphQL/React-Native snippets](https://marketplace.visualstudio.com/items?itemName=dsznajder.es7-react-js-snippets) - This extension provides you JavaScript and React/Redux snippets in ES7 with Babel plugin features for VS Code.
- [HTML Snippets](https://marketplace.visualstudio.com/items?itemName=abusaidm.html-snippets) - This extension adds rich language support for the HTML Markup to VS Code.
- [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens) - GitLens supercharges the Git capabilities built into Visual Studio Code.

## Installation
*TODO: WE use node version 14 - so node version manager (nvm) is super useful.*

Please go through each of the following steps to set up the front-end locally.

1. Install [Node JS](https://nodejs.org/en/). 
- FOR MACOS: 
Install Node 12.18.3 (https://nodejs.org/fr/blog/release/v12.18.3/)
2. Install [yarn](https://classic.yarnpkg.com/en/docs/install/).

3. Clone `FrontEnd` to your machine, and enter the repo
```
$ git clone https://github.com/classtranscribe/FrontEnd.git && cd FrontEnd
```
4. Use yarn to install Node.js dependencies.
```
$ yarn install
```
5. In the `public/`, create a `config.js` file 
(**This file should be obtained from an admin**). You can get an example one from here
https://classtranscribe.illinois.edu/config.js
<br/>[Update] config.js from dev server is automatically downloaded when `yarn install` is run

6. Change the backend address (Optional). Type `yarn backend -h` for help.
```
$ yarn backend --dev
```
7. Run the app at [localhost:3000](http://localhost:3000)
```
$ yarn start
```
## Next steps

For more details about the existing frontend structure and components, see [Front-End Structure](https://github.com/classtranscribe/FrontEnd/wiki/Front-End-Structure)
