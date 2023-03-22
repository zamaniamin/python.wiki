### Add app to settings.py
```python
INSTALLED_APPS = [
    # Django Packages
    ...

    # External Packages
    ...

    # Local apps
    'app_name',
]
```
### App templates folder
create a directori in `app_name/templates/app_name`

### Project templates directory:

create directory `project_name/templates` and in settings.py for template config. do this:
Project templates settings.py: 
```python
    TEMPLATES = [
        { …
                'DIRS': [BASE_DIR / 'templates', ],
        … }

# Create Static folder: 
project_name\static\

# Static folder (settings.py): 
STATIC_URL = '/static/'
STATICFILES_DIRS = [ BASE_DIR / 'static' ] 
STATIC_ROOT = 'static_root'

# To use PostgresSQL
# pip install psycopg2
# settings.py
DATABASE = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'blog',
        'USER': 'admin',
        'PASSWORD': '123456',
        'HOST': 'localhost',
        'PORT': '5432'

```