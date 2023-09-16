**NOTE:** These were the steps taken to setup a development environment on Debian 12 Operating System, hence it might be different for MacOS or Windows, and modifications might be needed...

# Prerequisites

1. **Install [Docker](https://www.docker.com/).**

Docker is used to create a container _(virtual machine)_ to test the application.<br>This ensures that the application's functionality remains the same, even on different Computers or Operating Systems.

> `Docker version 24.0.5`, but any newer version should work as well.

2. **Install [NodeJS](https://nodejs.org/en). _(It is recommended to install the LTS version.)_**

React will come with Node by default.

> `v18.16.1`, but any newer version should work as well.

## Setting Environment Variables

Set some environment variable for database connections:

Create a `.env` file in the project directory, with the following contents:
```
SINGADRIVE_POSTGRES_USERNAME=SampleMan
SINGADRIVE_POSTGRES_PASSWORD=SamplePass
```

> Then 2 variables is for PostgreSQL connections.<br>See [Database Repo Wiki](https://github.com/Juicy-Lemonberry/SingaDrive-Database/wiki/Development-Enviroment-Setup) for setting up the database servers.
## Install Dependencies

Open a terminal in the root directory:

```
cd singadrive-web-client
npm install

cd ..

cd singadrive-web-server
npm install
```

# Run Application

Simply run `docker compose --env-file .env up --build` at the root folder.

> Visit http://localhost:3000/ for the web application.

### For Windows Users

Due to [issues with NextJS Hot Module Reload](https://stackoverflow.com/questions/72843649/next-js-hot-reload-doesnt-work-inside-docker-project-with-wsl2-windows) not working with Docker, there is an alternative compose file `docker-compose-windows.yml`.<br>This will run all the containers except for Client-side, hence you would need to run it manually.

Step-by-step to run Application _(with hot module reload)_ on windows:
1. Open a terminal at the root folder.
2. `docker-compose -f docker-compose-windows.yml --env-file .env up --build`
3. Open a new terminal at the root folder.
4. `cd melon-client`
5. `npm run dev`

## Potential Issues

### Port Conflicts

The following ports are taken respectively:
* 3000 by React Client
* 5000 by Node Server

Ensure that none of these ports are in use by your computer _(localhost)_.

## Database

See [SingaDrive Database](https://github.com/Juicy-Lemonberry/SingaDrive-Database) repo to see how to setup the database.