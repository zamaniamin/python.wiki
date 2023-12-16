## Ubuntu

check linux version:

```shell
lsb_release -a
```

Update System Packages Index:

```shell
sudo apt update && sudo apt upgrade -y
```

## Python

Here's a step-by-step guide to creating a virtual environment using `venv`, the standard Python virtual environment module:

1. Install python3-venv (if not already installed)
```shell
sudo apt update
```

```shell
sudo apt install python3-venv
```

2. Create a Virtual Environment
Choose or create a directory for your project, navigate to it in the terminal, and then create a virtual environment:

```shell
python3 -m venv .venv
```

3. Activate the Virtual Environment
Activate the virtual environment using the following command:

```shell
source .venv/bin/activate
```

## PostgreSQL 

Install PostgreSQL on Ubuntu:

```shell
sudo apt install postgresql postgresql-contrib -y
```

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

To check if PostgreSQL is running in WSL, you can use the following commands (Verify Installation):

```shell
sudo service postgresql status
```

Access the PostgreSQL Command Line:
```shell
sudo -i -u postgres
```
or:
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
