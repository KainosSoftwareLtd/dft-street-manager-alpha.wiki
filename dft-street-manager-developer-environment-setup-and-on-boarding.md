# Environment setup
Macs are highly recommended for developers, as the tooling for Gov Digital services projects is much easier to use (**nix based terminal commands etc.). However it is possible is develop on a Windows machine using Docker containers to maintain consistency with others.

- [Installing Git](#installing-githttpsgit-scmcom)
- [Installing NodeJS](#installing-nodejshttpsnodejsorgen)
- [Installing Docker](#installing-dockerhttpswwwdockercomwhat-docker)
- [(Optional) Installing OhMyZsh for Mac terminal](#optional-installing-ohmyzshhttpsgithubcomrobbyrusselloh-my-zsh-for-mac-terminal)
- [(Optional) Installing VSCode for IDE](#optional-installing-vscode-for-ide)
- [FAQs](#faqs)

## Installing [Git](https://git-scm.com/)

You will also need a [GitHub](https://github.com/) user account and it is recommended you add your GitHub account to the [Kainos organisation](https://github.com/KainosSoftwareLtd) (contact Systems).

**For Mac**

Already installed and available in terminal.

**For Windows**

Install Git Bash, [here](https://git-scm.com/downloads).

## Installing [NodeJS](https://nodejs.org/en/)

NodeJS is the JavaScript runtime engine we will be building the application with, so the application will have a single language (JavaScript) for both client side and server side components.

We will be using 8.x.x LTS version (as of writing 8.11.1).

**For Mac**

Install latest LTS via NVM (Node Version Manager) - follow the instructions [here](https://github.com/creationix/nvm)

NVM allows you to install and control which version of Node you run, making staying consistent with production and team version much easier.

**For Windows**

Install via [here](https://nodejs.org/en/download/)

## Installing [Docker](https://www.docker.com/what-docker)

Docker is the containerisation framework (virtualisation) we will be using to host instances of our applications in production. Developers will need docker to run instances of containers locally, allowing them to run and test the solution in the same containers that production will use.

**For Mac**

Install app from [here](https://store.docker.com/editions/community/docker-ce-desktop-mac)

**For Windows**

Install app from [here](https://store.docker.com/editions/community/docker-ce-desktop-windows)

## (Optional) Installing [OhMyZsh](https://github.com/robbyrussell/oh-my-zsh) for Mac terminal

Collection of terminal plugins that make using it much nicer, such as coloured output and showing your current git branch.

Install instructions are [here](https://github.com/robbyrussell/oh-my-zsh).

## (Optional) Installing VSCode for IDE

We aren't prescriptive on IDE, but VSCode is a great choice for new NodeJS devs and experienced devs. It is an ATOM based text editor with a large collection of extensions that make NodeJS development easier, including syntax completion and simple debugging.

Install it [here](https://code.visualstudio.com/)

**Recommended extensions:**
* Node.js Extension Pack
* Debugger for Chrome
* TSLint

[Cheat Sheet for Mac](https://code.visualstudio.com/shortcuts/keyboard-shortcuts-macos.pdf)

**User settings (`Code -> Preferences -> Settings`):**

```
{
    "editor.tabSize": 2,
    "files.trimTrailingWhitespace": true
    ...
}
```

### FAQs

* **How do I run and test a Node application?**

First install dependencies with `npm install`, then run the application using a command [script](https://docs.npmjs.com/misc/scripts) in the `package.json` file under `scripts` section, with `start` and `test` being the default ones needed.

To run them:

```
npm install # installs dependencies under folder node_modules
npm start # runs whatever commands are defined under "\"scripts\":{\"start\": \"...\"}"
npm test # runs whatever commands are defined under "\"scripts\":{\"test\": \"...\"}"
npm run my-custom-script # runs a custom command under "\"scripts\":{\"my-custom-script\": \"...\"}"
```

You can chain commands inside scripts (e.g. `"\"scripts\":{\"start\": \"npm run build && node start.js"}"`) and there are [special commands](https://docs.npmjs.com/misc/scripts) that hook before and after others like `preinstall`.

* **How do I install packages?** - 

See [Package Management](https://github.com/KainosSoftwareLtd/dft-street-manager-alpha/wiki/dft-street-manager-doc-0000-managing-packages)

* **How do I test my code?**

See [Testing Strategy](https://github.com/KainosSoftwareLtd/dft-street-manager-alpha/wiki/dft-street-manager-doc-0004-test-strategy)

* **How do I debug?**

See [here](https://medium.com/@paul_irish/debugging-node-js-nightlies-with-chrome-devtools-7c4a1b95ae27) for how to debug a running Node app using Chrome DevTools.

See [here](https://code.visualstudio.com/docs/nodejs/debugging-recipes) for recipes to debug your Node app in VSCode directly by setting up `.vscode\launch.json` configurations. [Here](https://github.com/Microsoft/vscode-recipes/tree/master/debugging-mocha-tests) is a recipe to debug your Mocha tests, allowing you to debug the open test file with F5.

You can debug from TypeScript directly using the `ts-node` [package](https://www.npmjs.com/package/ts-node), see [here](https://medium.com/@dupski/debug-typescript-in-vs-code-without-compiling-using-ts-node-9d1f4f9a94a).

* **What code conventions are we using?** - 

See [Code Quality](https://github.com/KainosSoftwareLtd/dft-street-manager-alpha/wiki/dft-street-manager-doc-0000-code-quality)

* **What ES6 is and what is new?** - TODO - Anne

* **Common pitfalls and lessons learnt so far?**

    * What are callbacks and promises?
    
      [Getting to know asynchronous JavaScript: Callbacks, Promises and Async/Await](https://medium.com/codebuddies/getting-to-know-asynchronous-javascript-callbacks-promises-and-async-await-17e0673281ee)

      [6 Reasons Why JavaScript’s Async/Await Blows Promises Away (Tutorial)](https://hackernoon.com/6-reasons-why-javascripts-async-await-blows-promises-away-tutorial-c7ec10518dd9)

* **Useful links for guides/tutorials**

[Useful links ](https://github.com/KainosSoftwareLtd/dft-street-manager-alpha/wiki/Useful-links-and-guides)

## Street Manager on-boarding

_TODO_

1. Accounts

2. Background

3. Technical documentation