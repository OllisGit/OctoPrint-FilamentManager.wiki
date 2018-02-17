## Setup PostgreSQL

### Installation

Install the `postgressql` package:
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
Create user `octoprint`:
```
$ sudo -u postgres -i createuser --interactive -P

Enter name of role to add: octoprint
Enter password for new role:
Enter it again:
Shall the new role be a superuser? (y/n) n
Shall the new role be allowed to create databases? (y/n) n
Shall the new role be allowed to create more new roles? (y/n) n
```

Create database `octoprint_filamentmanager`:
```
sudo -u postgres -i createdb -O octoprint octoprint_filamentmanager
```

### Configure PostgreSQL for local network

Configure FilamentManager
-------------------------