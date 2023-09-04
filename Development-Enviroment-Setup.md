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


1. `MELON_POSTGRES_USERNAME`, this will be the username for postgreSQL connections.
2. `MELON_POSTGRES_PASSWORD`, this will be the password for the above user.
3. `MELON_MONGO_USERNAME`, username for mongodb.
4. `MELON_MONGO_PASSWORD`, password for mongodb.
5. `PGADMIN_EMAIL`, email for connection to pgadmin.
6. `PGADMIN_PASSWORD`, password for pgadmin.

> Instead of globally storing your environment variable, you may create a `.env` file in the project directory instead, with the following contents:
```
MELON_POSTGRES_USERNAME=your_username
MELON_POSTGRES_PASSWORD=your_password

MELON_MONGO_USERNAME=your_username
MELON_MONGO_PASSWORD=your_password

PGADMIN_EMAIL=something@outlook.com
PGADMIN_PASSWORD=your_password
```

# Run Application

Simply run `docker compose up --build` at the root folder.

> Or if you are using the `.env` file method to load environment variables, do:<br>
> `docker compose --env-file .env up --build`

## Potential Issues

### Port Conflicts

The following ports are taken respectively:
* 3000 by React Client
* 5000 by Node Client
* 5432 by PostgreSQL
* 27017 by MongoDB
* 8080 by PgAdmin4

Ensure that none of these ports are in use by your computer _(localhost)_.
 