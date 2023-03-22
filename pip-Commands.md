### Install package
```
pip install <package_name>
```
### Uninstall package
```
pip uninstall
```
### List of installed packages
```
pip list
```
`freeze` does not output _pip_ itself and packages for package management such as _setuptools_ and _wheel_.
```
pip freeze
```
`freeze ` is useful to create _requirements.txt_
```
pip freeze > requirements.txt
```
### Details of installed package
```
pip show <package-name>
```
### create a requirements file

## Install packages with pip

$ pip freeze > requirements.txt
$ pip install -r requirements.txt
$ pip list --outdated
$ pip install -r requirements.txt --upgrade