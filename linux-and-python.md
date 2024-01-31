## Install Python 
Update the package list
```shell
sudo apt-get update
```
Install Python 3
```shell
sudo apt-get install python3
```
or install a specific Python version, e.g., Python 3.11
```shell
sudo apt-get install python3.11
```

## Install the python3-venv package
```shell
sudo apt-get install python3-venv
```

## Verify the installations 
```shell
python3.11 --version
```

## Create a symbolic link to change the command name
```shell
sudo ln -s /usr/bin/<python3.11> /usr/local/bin/python
```
> Note: Changing the default Python command can lead to compatibility issues with some scripts or programs that rely on specific Python versions. Use this with caution and ensure that your system and applications are compatible with the desired Python version.

## Install pip
```shell
sudo apt-get install python3-pip
```
Verify the installation

```shell
pip3 --version
```
List installed packages on Debian
```shell
dpkg --list
```
