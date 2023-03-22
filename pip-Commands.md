If a package is registered in the PyPI (the Python Package Index), you can specify its name and install the latest version.

### Install package
```
pip install <package_name>
```
Multiple packages can be installed at the same time.
```
pip install <package-name1> <package-name2> <package-name3> ...
```
You can also use `==` to specify a version, such as `1.0.0`
```
pip install <package-name> == <version>
```
### Install from local or GitHub
If the latest or bug-fixed version is not yet registered in PyPI, you can install it from your local directory or GitHub repository.
If you want to install it from local, specify the path of the directory that contains `setup.py`
```
pip install path/to/dir
```
You can also install it by specifying a `.zip` or `.whl` file with a compressed directory containing `setup.py`
```
pip install path/to/zipfile.zip
```
You can also install it from the Git repository.
```
pip install git+<repository-url>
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
### Create a requirements file
`freeze ` is useful to create _requirements.txt_
```
pip freeze > requirements.txt
```
### Details of installed package
```
pip show <package-name>
```



$ pip freeze > requirements.txt
$ pip install -r requirements.txt
$ pip list --outdated
$ pip install -r requirements.txt --upgrade