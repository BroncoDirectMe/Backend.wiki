# Windows Installation (Updated 01-19-2024)

## Installation Requirements
- [Node.JS](https://nodejs.org/en/download/) (LTS Version Recommended) 
- [Git](https://git-scm.com/downloads)
- [VSCode](https://code.visualstudio.com/download) (Recommended)
  - Note: We highly recommend using VSCode for your IDE because of the extension integration.
- [MySQL](https://dev.mysql.com/downloads/installer/)

## Configuration 
The configuration steps for VSCode and Git are the same as the [Frontend Windows Installation Guide](https://github.com/BroncoDirectMe/Frontend/wiki/Windows-Installation#configuration).

### MySQL Configuration
![image](https://github.com/BroncoDirectMe/Backend/assets/34526187/aa043c2a-bac9-4fc7-aefe-27aea52d355b) <br>
1. Install [MySQL](https://dev.mysql.com/downloads/installer/) and choose the larger installation (mysql-installer-community).
- Note: You DO NOT HAVE TO MAKE AN ORACLE ACCOUNT. Just click `No thanks, just start my download`

![image](https://github.com/BroncoDirectMe/Backend/assets/34526187/327184a5-9e83-43e8-bc37-ee48d9125d48) <br>
2. Select the "Full" option.

![image](https://github.com/BroncoDirectMe/Backend/assets/34526187/371cafa1-8bc6-4fc8-932e-8384608dd8c7) <br>
3. If needed, opt to install C++.

![image](https://github.com/BroncoDirectMe/Backend/assets/34526187/e9441798-37b5-4c4e-84d1-ef13da1fddfe) <br>
4. All of these packages should appear in the installation window if you configured the installer correctly.

![image](https://github.com/BroncoDirectMe/Backend/assets/34526187/2ecea159-ab89-4807-bf3a-0b0fd8f43ce9) <br>
5. After clicking next for configuring the MySQL server, PLEASE REMEMBER TO SAVE YOUR ROOT PASSWORD WHEN INPUTTING IT. IT'S STUPID HARD TO CHANGE IT.

![image](https://github.com/BroncoDirectMe/Backend/assets/34526187/586267f9-e9c5-4c08-8c30-204881a250a6) <br>
6. Create a new user with the `Add user` button. WRITE DOWN THE USERNAME AND PASSWORD

![image](https://github.com/BroncoDirectMe/Backend/assets/34526187/7ddc04b1-2416-4145-b21d-2af78aa1807c) <br>
7. Continue clicking next until you reach Finish. No setup is needed for `MySQL Router` or `Samples and Examples`. You should see this when you're complete.

## Project Installation
The project installation steps are the same as the [Frontend Windows Installation Guide](https://github.com/BroncoDirectMe/Frontend/wiki/Windows-Installation#project-installation).

### MySQL File Configuration

<img width="234" alt="image" src="https://github.com/BroncoDirectMe/Backend/assets/34526187/707cd53e-0a39-4e22-ac02-4ab393f836ae"> <br>
1. In the project window, create a new file and call it `.env`

<img width="236" alt="image" src="https://github.com/BroncoDirectMe/Backend/assets/34526187/df85eca4-b306-410f-bb3b-a47084656b33"> <br>
2. Using the `.env-template` file, copy and paste its contents into the `.env file`

<img width="298" alt="image" src="https://github.com/BroncoDirectMe/Backend/assets/34526187/e77cd421-47a1-4b45-9fd5-9c90f715a495"> <br>
3. Enter in your user credentials (not root) created during the [MySQL Configuration](https://github.com/BroncoDirectMe/Backend/wiki/Windows-Installation#mysql-configuration) section.
- Note: the user credentials are unique for everyone because this is a local instance. Copying the user credentials of the screenshot will not work.

<img width="364" alt="image" src="https://github.com/BroncoDirectMe/Backend/assets/34526187/511ce4d0-8882-408c-a80d-6ebb9c9e2227"> <br>
4. If correctly done, running the project will result in a message of "MySQL Server successfully starting". 

## Project Dependency Installation
NOTE: You must be in the Backend project directory to install the dependencies.
The project dependency installation steps are the same as the [Frontend Windows Installation Guide](https://github.com/BroncoDirectMe/Frontend/wiki/Windows-Installation#project-dependency-installation).

## Testing the Project
1. In VSCode's integrated terminal, run `npm run api` to start the API server.
2. By default, the API server will run on port 3000. The URL to test the API server is `http://localhost:3000/`.
3. When testing backend endpoints, use programs like [Postman (requires account creation)](https://www.postman.com/downloads/), [RapidAPI](https://marketplace.visualstudio.com/items?itemName=RapidAPI.vscode-rapidapi-client), or [Hoppscotch](https://hoppscotch.io) to test the endpoints. 
- When inputting data into the body of the request, make sure to use the `raw` option and select `JSON` from the dropdown menu.
