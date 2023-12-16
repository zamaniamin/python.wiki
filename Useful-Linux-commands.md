## Ubuntu

check linux version:

```shell
lsb_release -a
```

## PostgreSQL 

Start the PostgreSQL service manually using the following command:

```shell
sudo service postgresql start
```

To stop the service:

```shell
sudo service postgresql stop
```

To restart the service:

```shell
sudo service postgresql restart
```

Access the PostgreSQL Command Line:

```shell
sudo -u postgres psql
```

You can exit the PostgreSQL command line by typing:

```shell
\q
```

If you want to perform administrative tasks, you can switch to the "postgres" user and then enter the PostgreSQL command line:


```shell
sudo -u postgres psql
```