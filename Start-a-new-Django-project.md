### Create project folder
````
mkdir ..project_name..
````
````
cd project_name
````
### Create Python virtual venv 
````
python3 -m venv venv
````
### Activate virtual env
windows 
````
venv/scripts/activate
````
linux - mac
````
venv/bin/activate
````

### If you want to deactivate virtual env
```` 
deactivate 
````

### Install Django (~= same as 4.1.*)
````
pip install django
````
````
pip install django~=4.1
````

### New Django project (from project_name folder)
````
django-admin startproject config .
````
### Create new app (from project_name folder)
````
python manage.py startapp ..app_name..
````