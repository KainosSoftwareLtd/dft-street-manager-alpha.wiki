# Environment setup
Macs are highly recommended for developers, as the tooling for Gov Digital services projects is much easier to use (**nix based terminal commands etc.). However it is possible is develop on a Windows machine using Docker containers to maintain consistency with others.

- [Installing [Git](https://git-scm.com/)](#installing-githttpsgit-scmcom)
- [Installing [NodeJS](https://nodejs.org/en/)](#installing-nodejshttpsnodejsorgen)
- [Installing [Docker](https://www.docker.com/what-docker)](#installing-dockerhttpswwwdockercomwhat-docker)
- [(Optional) Installing [OhMyZsh](https://github.com/robbyrussell/oh-my-zsh) for Mac terminal](#optional-installing-ohmyzshhttpsgithubcomrobbyrusselloh-my-zsh-for-mac-terminal)
- [(Optional) Installing VSCode for IDE](#optional-installing-vscode-for-ide)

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

**User settings (`Code -> Preferences -> Settings`):**

```
{
    "editor.tabSize": 2,
    "files.trimTrailingWhitespace": true
    ...
}
```

### FAQs

* **How do I run and test a Node application?** - TODO

* **How do I install packages?** - TODO - Heather

* **How do I debug?** - TODO Steven (VSCode IDE and Browser)

* **What code conventions are we using?** - See [Code Quality](https://github.com/KainosSoftwareLtd/dft-street-manager-alpha/wiki/dft-street-manager-doc-0000-code-quality)

* **What ES6 is and what is new?** - TODO - Anne

* **Common pitfalls and lessons learnt so far?**

    * What are callbacks and promises? - TODO - Anne

* **Useful links for guides/tutorials**

[Useful links ](https://github.com/KainosSoftwareLtd/dft-street-manager-alpha/wiki/Useful-links-and-guides)

## Street Manager on-boarding

_TODO_

1. Accounts

2. Background

3. Technical documentation