## Table of content
* [High level](#high-level)
* [Prepare remote Postgres](#prepare-postgres)
* [Prepare remote Mongo](#prepare-mongo)

# Setup Katello with remote databases
<a id="high-level"></a>
## High level
There are two ways to deplay Katello/Foreman/Satellite with remote databases:

1. Fresh install
    * prepare Postgres server with databases for Foreman a Candlepin and dedicated users owning them
    * prepare Mongo DB with user owning the pulp_database
    * prepare box where the Katello will be installed and make sure the databases are accessible from the box
    * run foreman-installer with right parameters pointing to the databases

2. Move of exiting DB to remote instances
    * prepare Postgres server with databases for Foreman a Candlepin and dedicated users owning them
    * prepare Mongo DB with user owning the pulp_databse
    * make sure the databases are accessible from the box where Katello is installed
    * shut down the services except the dbs you want to move (mongod, postgresql)
    * dump the DBs
    * restore the DBs on remote servers
    * run foreman-installer with right parameters pointing to the databases. It re-configures the databases and start all the services with new DB locations

<a id="prepare-postgres"></a>
## Prepare remote Postgres
GOAL: To use remote Postgres database with Katello we have to:
* be able to access the databases from katello box
* the database user we use to connect to the database needs to own the database, i.e. it can create, alter and delete the tables, indexes and constraints. Note it is not required to be able to create the database itself.

### Install postgress
Warning: This is just minimal testing setup which is not suitable for production.

Assume our postgres server has hostname `postgres.example.com`.

```
  yum -y localinstall https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
  yum install postgresql-server postgresql-contrib
  postgresql-setup initdb
  systemctl start postgresql
  systemctl enable postgresql
```

Now we need to make postgre listen to inbound connections. 

Edit `/var/lib/pgsql/data/postgresql.conf`. Uncomment `listen_address` and modify its value to look like: 
```
  listen_address = "*"
```

The next step we need to take is to add a proper client authentication for remote client to our postgres server. To achieve the same, edit `/var/lib/pgsql/data/pg_hba.conf`.
Append the following line at the end of the file
```
  host          all          all          <katello.example.com ip>/24              md5
```

Now restart the postgres service for changes to take effect
```
  systemctl restart postgresql
```

### Create the databases
Switch the user role to postgres and start postgres client
```
  su - postgres -c psql
```

Once inside the client, we need to create two databases and dedicated roles, one for foreman and one for candlepin
```
  CREATE USER "foreman" WITH PASSWORD '<FOREMAN_PASSWORD>';
  CREATE USER "candlepin" WITH PASSWORD '<CANDLEPIN_PASSWORD>';
  CREATE DATABASE foreman OWNER foreman;
  CREATE DATABASE candlepin OWNER candlepin;
```

### Test it works
From `katello.example.com` test the DB is accessible:
```
PGPASSWORD='<FOREMAN_PASSWORD>' psql -h postgres.example.com  -p 5432 -U foreman -d foreman -c "SELECT 1 as ping"
```
```
PGPASSWORD='<CANDLEPIN_PASSWORD>' psql -h postgres.example.com  -p 5432 -U candlepin -d candlepin -c "SELECT 1 as ping"
```
If there are no errors we are done with database preparation. 

<a id="prepare-mongo"></a>
## Prepare remote Mongo
GOAL: To use remote Mongo database with Katello we have to:
* be able to access the databases from katello box
* the database user we use to connect to the database needs to own the database

### Install Mongo DB
Warning: This is just minimal testing setup which is not suitable for production.

Assume our Mongo server has hostname `mongo.example.com`.
Install and enable Mongo server
``` 
  yum -y localinstall https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
  yum install -y mongodb mongodb-server
  systemctl start mongod
  systemctl enable mongod
```

### Create Pulp user and database 
```
  mongo admin -u admin -p admin --eval "db.getSiblingDB('pulp_database').addUser('pulp', '<PULP_PASSWORD>')"
```

### Test it works
From `katello.example.com` test the mongo DB is accessible:
```
  mongo --host mongo.example.com -u pulp -p <PULP_PASSWORD> --port 27017 --eval 'ping:1' pulp_database
```
If there are no errors we are done with database preparation. 


## Fresh install in detail

## Moving existing Katello in details 