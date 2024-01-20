# Windows Installation (Updated 01-19-2024)

## Installation Requirements
- [Node.JS](https://nodejs.org/en/download/) (LTS Version Recommended) 
- [Git](https://git-scm.com/downloads)
- [VSCode](https://code.visualstudio.com/download) (Recommended)
  - Note: We highly recommend using VSCode for your IDE because of the extension integration.
- [MySQL](https://dev.mysql.com/downloads/installer/) (Community Server Recommended)
  - Note: You will need to create a MySQL account with a username and password. You will need this information later.

## Configuration 
The configuration steps for VSCode and Git are the same as the [Frontend Windows Installation Guide](https://github.com/BroncoDirectMe/Frontend/wiki/Windows-Installation#configuration).

## Project Installation
The project installation steps are the same as the [Frontend Windows Installation Guide](https://github.com/BroncoDirectMe/Frontend/wiki/Windows-Installation#project-installation).

## Project Dependency Installation
NOTE: You must be in the Backend project directory to install the dependencies.
The project dependency installation steps are the same as the [Frontend Windows Installation Guide](https://github.com/BroncoDirectMe/Frontend/wiki/Windows-Installation#project-dependency-installation).

## Testing the Project
1. In VSCode's integrated terminal, run `npm run api` to start the API server.
2. By default, the API server will run on port 3000. The URL to test the API server is `http://localhost:3000/`.
3. When testing backend endpoints, use programs like [Postman (requires account creation)](https://www.postman.com/downloads/), [RapidAPI](https://marketplace.visualstudio.com/items?itemName=RapidAPI.vscode-rapidapi-client), or [Hoppscotch](https://hoppscotch.io) to test the endpoints. 
- When inputting data into the body of the request, make sure to use the `raw` option and select `JSON` from the dropdown menu.
