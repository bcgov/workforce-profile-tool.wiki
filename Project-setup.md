# Project setup

## 0. Prerequisites

* Git ([installation instructions](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git))
* Node  ([installation instructions](https://nodejs.org/en/download/))
* Yarn ([installation instructions](https://yarnpkg.com/getting-started/install))
    * Note: NPM (included with a Node installation) can also be used, but the instructions below assume the usage of Yarn.
* A GitHub account with access to this repo and, ideally, an SSH connection set up on your local machine
    * See [GitHub's documentation on setting up an SSH connection](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh).
    * You can also use HTTPS to clone, pull, and push, but you will have to always supply your GitHub username and password.
    * The instructions below assume you have set up an SSH connection.

## 1. Code download

From the command line, in the directory into which you would like to download the project code, run `git clone git@github.com:bcgov/workforce-profile-tool.git`.

## 2. Installation of dependencies

Change into the project directory (by default, `workforce-profile-tool`), and run `yarn install`. This will install all the project dependencies.

## 3. Running a dev environment

From the project directory, run `yarn start` to run a development environment. The project should open automatically in your browser; if it does not, navigate to `localhost:3000` in a browser.

## 4. Editing the main project code

The project is a [React](https://reactjs.org) app, bootstrapped with [Create React App](https://create-react-app.dev), so the instructions there might be helpful. Nearly every component is a functional component using hooks.

The project uses [Typescript](https://www.typescriptlang.org) and a set of standard [ESLint](https://eslint.org) definitions, including [prettier](https://prettier.io), to enforce code style and catch errors. If you edit the code using [Visual Studio Code](https://code.visualstudio.com) (recommended), the included settings file in `/.vscode` should help enforce these definitions whenever you save a file.

Most of the important components are in the `/src/` directory. No data files are included locally, as they are loaded directly from the [BC Data Catalogue](https://catalogue.data.gov.bc.ca/dataset?download_audience=Public).




