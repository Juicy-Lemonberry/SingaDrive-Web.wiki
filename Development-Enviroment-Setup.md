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
MELON_POSTGRES_USERNAME=your_username
MELON_POSTGRES_PASSWORD=your_password

MELON_MONGO_USERNAME=your_username
MELON_MONGO_PASSWORD=your_password

PGADMIN_EMAIL=something@outlook.com
PGADMIN_PASSWORD=your_password
```

> Then first 2 variables is for PostgreSQL connections.<br>The middle is for mongodb.<br>The final pair is for PgAdmin4 _(Used to view your PostgreSQL database)_.

## Install Dependencies

Open a terminal in the root directory:

```
cd melon-client
npm install

cd ..

cd melon-server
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
* 5000 by Node Client
* 5432 by PostgreSQL
* 27017 by MongoDB
* 8080 by PgAdmin4

Ensure that none of these ports are in use by your computer _(localhost)_.
 
# Using PgAdmin

PgAdmin can be used to inspect the PostgreSQL database,

1. Ensure that the project is running.
2. Go to [http://localhost:8080/](http://localhost:8080/).
3. Login with the email and password set from `PGADMIN_EMAIL` and `PGADMIN_PASSWORD`. _(The environment variables)_

> Now you are logged in to PgAdmin4, we will need to connect to the PostgreSQL server:

4. On the top bar, click `Object` -> `Register` -> `Server`, then a new menu should pop-up.
5. `Name` can be anything that helps you identify the server.
6. Navigate to `Connection` tab,
7. `Host Name/Address` is the name of your Docker Container.

> By default it should be `melon-brain-postgres-1`.<br>But if you get an error related to _'server not found'_, it might be different.

8. `Username` and `Password` is the `MELON_POSTGRES_USERNAME` and `MELON_POSTGRES_PASSWORD` set in your environment variable respectively.
9. Done, the server should be displayed in your PgAdmin4, and you can browse through the database. _(The database name is `melon_brain_db`)_