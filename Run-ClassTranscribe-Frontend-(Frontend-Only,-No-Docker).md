If you only want to work on the Frontend and have a low powered laptop (or don't want to use Docker), you can develop the frontend website just using Node.js and yarn.

## Coding Environment
[Visual Studio Code](https://code.visualstudio.com/) is highly recommended for beginners to write Javascript and execute git commands. ([Working with Javascript](https://code.visualstudio.com/docs/nodejs/working-with-javascript), [Working with Git](https://code.visualstudio.com/docs/editor/versioncontrol#_git-support)) After downloading the VS Code, go to the Extension Tab on the sidebar. You can install many useful extensions for frontend development:
- [Docker](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker) - The Docker extension makes it easy to build, manage and deploy containerized applications from Visual Studio Code.
- [React/Redux/GraphQL/React-Native snippets](https://marketplace.visualstudio.com/items?itemName=dsznajder.es7-react-js-snippets) - This extension provides you JavaScript and React/Redux snippets in ES7 with Babel plugin features for VS Code.
- [HTML Snippets](https://marketplace.visualstudio.com/items?itemName=abusaidm.html-snippets) - This extension adds rich language support for the HTML Markup to VS Code.
- [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens) - GitLens supercharges the Git capabilities built into Visual Studio Code.

## Installation

Please go through each of the following steps to set up the front-end locally.


1. Clone `FrontEnd` to your machine, and enter the repo
```sh
$ git clone https://github.com/classtranscribe/FrontEnd.git && cd FrontEnd
```

2. Install Node Version manager. Here's some [instructions](https://www.freecodecamp.org/news/node-version-manager-nvm-install-guide/) installation on Windows,Linux and OSX].

3. The project has a `.nvmrc` file which contains the node version. Make sure you're in the `FrontEnd/` folder and then run:

```sh
$ nvm install
$ nvm use
$ node -v
```

  If you have lots of different node projects you can look into [automatically](https://stackoverflow.com/questions/57110542/how-to-write-a-nvmrc-file-which-automatically-change-node-version) switching to the `.nvmrc` version as you enter the directory.

4. Install [classic (v1) yarn](https://classic.yarnpkg.com/en/docs/install/).

5. Use yarn to install Node.js dependencies.
```sh
$ yarn install
```

6. Change the backend address (Optional). Type `yarn backend -h` for help.
```sh
$ yarn backend --dev
```

7. Run the app at [localhost:3000](http://localhost:3000)
This will take a while (a minute or so) initially but is much faster when you make a change
```sh
$ yarn start
```

8. if you are getting the error "There might be a problem with the project dependency tree" follow the steps on [this link](https://stackoverflow.com/questions/56528222/npm-start-returns-error-there-might-be-a-problem-with-the-project-dependency#:~:text=get%20this%20issue%3A-,There%20might%20be%20a%20problem%20with%20the%20project%20dependency%20tree,you%20need%20to%20fix%20locally.&text=Manually%20installing%20incompatible%20versions%20is,add%20SKIP_PREFLIGHT_CHECK%3Dtrue%20to%20an%20.)

9. Run the build process and local test cases to ensure everything works (if start worked, these will probably work too).

```sh
$ yarn test
$ yarn build
```

## Next steps

Now as you edit the frontend code it will automatically rebuild and reload the app in your browser. In the development server you can use the test user to login.

For more details about the existing frontend structure and components, see [Front-End Structure](https://github.com/classtranscribe/FrontEnd/wiki/Front-End-Structure)
