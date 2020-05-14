If you only want to work on the Frontend and have a low powered laptop (or don't want to use Docker), you can develop the frontend website just using Node.js and yarn.

## Installation

1. Install [Node JS](https://nodejs.org/en/).
2. Install `yarn` (download [here](https://classic.yarnpkg.com/en/docs/install/)).

3. Clone `FrontEnd` to your machine, and enter the repo
```
$ git clone https://github.com/classtranscribe/FrontEnd.git && cd FrontEnd
```
4. In the root directory, add a `.env` file (This file should be obtained from an admin).

5. Use yarn to install Node.js dependencies.
```
$ yarn install
```
6. Run the app at [localhost:3000](http://localhost:3000)
```
$ yarn start
```
## Next steps

For more details about the existing frontend structure and components, see [src/README.md](https://github.com/classtranscribe/FrontEnd/blob/master/src/README.md)
