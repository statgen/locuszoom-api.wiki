## Accessing the DB

### Using psql (or other postgres CLI tools)

In most cases, you should use `sudo` to execute database changes as the `postgres` user: 

```
sudo -u postgres psql -d api_internal_dev
```

Do **NOT** set a password for the `postgres` user on the machine itself (by using `passwd` or otherwise.) This enables the account to be logged into remotely via ssh. 

There is also an `admin` account on the Postgres server itself that can be logged into with a password. This can make it easier to use pgAdmin3 or other tools. If you need this access, message @welchr on Slack. 

If you executed the command above, you're connected using the psql client to the development database. You can then list tables like so (or use `\?` to list commands): 

```
\dt rest.*
```

You can also execute SQL queries from within psql. 

All of the tables relevant to the API are stored under the `rest` schema. User `portaldev_user` has read access to any of these tables, and this is the user that should be used when performing queries against the database (this is set in the API code under `portaldev/conf/application_dev.conf` for development server, and `portaldev/conf/application.conf` for the production server. 

### Using pgAdmin3

If you want to run pgAdmin3 on your local machine, and connect to the database, you'll need to forward a port from your local machine to the port of the Postgres server on the database machine. For example: 

```
# 7100 is a random port that autossh uses to monitor that the connection is still alive 
# You can use any port instead of 7100, just make sure it's not already in use. 
# 5432 is the default Postgres server port
autossh -M 7100 -f -N -L 5432:localhost:5432 welchr@portaldev.sph.umich.edu
```

## Recreating the DB

If you haven't already created your own clone of the repository: 

```
cd ~ # or wherever you want to put it 
git clone https://github.com/statgen/T2DPortal.git
git pull origin master
```

Now run the necessary PSQL scripts. Here's an example of updating the stored procedures in the development database: 

```
sudo -u postgres psql -d api_internal_dev -f db/create_sp.sql
```

## Original data storage

Original files used to load data into DB should be stored at `portaldev.sph.umich.edu:/home/portaldev/portal_rawdata`.
