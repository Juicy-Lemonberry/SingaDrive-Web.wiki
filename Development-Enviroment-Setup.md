**NOTE:** These were the steps taken to setup a development environment on Debian 12 Operating System, hence it might be different for MacOS or Windows, and modifications might be needed...

# Prerequisites

1. **Install [Docker](https://www.docker.com/).**

Docker is used to create a container _(virtual machine)_ to test the application.<br>This ensures that the application's functionality remains the same, even on different Computers or Operating Systems.

> `Docker version 24.0.5`, but any newer version should work as well.

2. **Install [NodeJS](https://nodejs.org/en). _(It is recommended to install the LTS version.)_**

React will come with Node by default.

3. **Install [PostgreSQL](https://www.postgresql.org/).**

> `v18.16.1`, but any newer version should work as well.

# Run Application

1. **First create a Docker network: `docker network create melon-network`.**

> You don't need to do this again if the network already exists.

2. **Run the react application, open a terminal in the project's directory: `./melon-client/update-docker-client.sh`/**

If you are on Windows, it does not support shell script by default. You can consider using `Git Bash`.

> Alternatively, you can convert that shell script to a bash script instead, you may upload that file via a pull request too.

3. **Run the Node Server, in the same terminal: `./melon-server/update-docker-server.sh`.**

Again, Windows does not support shell script by default.

4. **Done! You can visit your website at [http://localhost:3000/](http://localhost:3000/).**

> Run either of the shell script again to have code changes reflect on your web application.<br>Though something will be done about that, see [#6](https://github.com/Juicy-Lemonberry/Melon-Brain/issues/6)

# Setup Databases

**TODO**
 