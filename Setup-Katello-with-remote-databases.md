## Table of content
* [High level](#high-level)
* [Prepare remote Postgres](#prepare-postgres)
* [Prepare remote Mongo](#prepare-mongo)
* [Fresh install in detail](#fresh-install)
* [Moving existing Katello in details](#move-databases)
* [Full list of options](#full-list)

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

<a id="fresh-install"></a>
## Fresh install in detail
### Install katello package
We assume the box where the Katello server will be installed has hostname `katello.example.com`.

Follow the [documentation](https://theforeman.org/plugins/katello/3.5/installation/index.html) to install the `katello` package and do not run the `foreman-installer` yet.

For Centos the steps could look like this
```
  yum -y localinstall https://fedorapeople.org/groups/katello/releases/yum/3.5/katello/el7/x86_64/katello-repos-latest.rpm
  yum -y localinstall https://yum.theforeman.org/releases/1.16/el7/x86_64/foreman-release.rpm
  yum -y localinstall https://yum.puppetlabs.com/puppetlabs-release-pc1-el-7.noarch.rpm
  yum -y localinstall https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
  yum -y install foreman-release-scl python-django
  yum -y update
  yum -y install katello
```

### Prepare remote databases
Follow the instructions in [Prepare remote Mongo](#prepare-mongo) and [Prepare remote Postgres](#prepare-postgres) to make the remote database servers ready for installation.

### Run the installer
To install and configure Katello we just need to run 
```
  foreman-installer --scenario katello \
    --foreman-db-host postgres.example.com \ 
    --foreman-db-password <FOREMAN_PASSWORD> \
    --foreman-db-database foreman \
    --katello-candlepin-db-host postgres.example.com \
    --katello-candlepin-db-name candlepin \
    --katello-candlepin-db-password <CANDLEPN_PASSWORD> \
    --katello-candlepin-manage-db false \
    --katello-pulp-db-username pulp \ 
    --katello-pulp-db-password <PULP_PASSWORD> \ 
    --katello-pulp-db-seeds “<mongo.example.com ip>:27017” \
    --katello-pulp-db-name pulp_database
```

Note: for more related options and tips on SSL configuration see [Full list of options](#full-list)

<a id="move-databases"></a>
## Moving existing Katello in details 

<a id="full-list"></a>
## Full list of remote database related options in the installer



