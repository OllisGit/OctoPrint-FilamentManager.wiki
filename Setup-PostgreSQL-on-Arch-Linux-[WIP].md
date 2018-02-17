## Setup PostgreSQL

### Installation

Install the `postgresql` package:
```
$ sudo pacman -Sy postgresql
```

Create a new database cluster:
```
$ sudo -u postgres -i initdb --locale $LANG -E UTF8 -D /var/lib/postgres/data
```

Start and enable `postgresql.service`:
```
$ sudo systemctl start postgresql.service
$ sudo systemctl enable postgresql.service
```

### Create new user and database
Switch to the `postgres` user:
```
$ sudo -u postgres -i
```

Create user `octoprint`:
```
[postgres]$ createuser --interactive -P

Enter name of role to add: octoprint
Enter password for new role:
Enter it again:
Shall the new role be a superuser? (y/n) n
Shall the new role be allowed to create databases? (y/n) n
Shall the new role be allowed to create more new roles? (y/n) n
```

Create database `octoprint_filamentmanager`:
```
[postgres]$ createdb -O octoprint octoprint_filamentmanager
```

### Configure PostgreSQL for local network
Per default PostgreSQL only accepts connections from `localhost`. To make the database server available in your network you have to modify two config files.

In the `/var/lib/postgres/data/postgresql.conf` change the `listen_addresses` to
```
listen_addresses = '*'
```

Then append the following line to `/var/lib/postgres/data/pg_hba.conf`
```
host octoprint_filamentmanager octoprint 192.168.178.1/24 md5
```
Adapt the IP address to your network.

The final step is to tell PostgreSQL to reread its configuration files:
```
$ sudo systemctl reload postgresql.service
```

## Configure FilamentManager

TODO
