# Managing Packages

## [Installing Packages](https://docs.npmjs.com/cli/install)

[npm](https://github.com/npm/npm) is the default package manager for Node.js. It consists of a command line client, also called npm, and an online database of public and paid-for private packages, called the npm registry. The registry is accessed via the client, and the available packages can be browsed and searched via the [npm website](https://www.npmjs.com). 

Installing a package locally 
In a console window `cd` to the root directory of your application 

Type `npm install <package_name>`

This will create the `node_modules` directory in your current directory (if one doesn't exist yet) and will download the package to that directory.

It will be added to the dependencies in the package.json. 

`  "dependencies": {
    "body-parser": "^1.18.2",
    "express": "^4.15.2"
  }`

The preceding caret ^ range specifier indicates that automatic upgrades to minor version increments of a package is permitted in order to safely inherit un-backported bug-fixes introduced in minor versions.

For more information see [Semver: Tilde and Caret](https://nodesource.com/blog/semver-tilde-and-caret/)

### Installing a package for development only

The --save-dev flag is added to install a package for use in the development environment only. 

e.g. `npm install <package_name> --save-dev`

It will be added to the dev-dependencies in the package.json.

`  "devDependencies": {`
    `"nodemon": "^1.11.0"`
  `}`

## Selecting Packages

## Packages Used in the Solution