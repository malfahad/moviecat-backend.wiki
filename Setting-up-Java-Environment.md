**# Creating the env file**

An env file needs to be created for storing secret credentials.

`sudo nano ~/.credentials.env`

In the file, add:

`export MOVIECAT_DATABASE_USER=the_moviecat_db_user`

`export MOVIECAT_DATABASE_PASSWORD=the_moviecat_db_password`

`export MOVIECAT_DATABASE_HOST=the_moviecat_db_ip_address`

`export MOVIECAT_DATABASE_PORT=the_moviecat_db_port`

Save the file.

Run:

`source ~/.credentials.env`

This will export the contents as environment variables for the terminal session.

[Alternatively, store these directly into the OS provided environment variables to be persistent across system restarts]


**# Configuration file:**

The configuration file has been isolated from the application.
Changes can now be made to it independent of the source code.
We no longer need to build code every time the configuration changes.

**NOTE:** The configuration file **MUST** sit in the same location as the jar file.

**NOTE**: The file name **MUST** be dbConfig.yml

The default configurations are pushed to the repo.