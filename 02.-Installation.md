# Installation Guide

This guide will help you install and configure Django MetroUI5 in your Django project.

## Requirements

- Python 3.13+
- Django 5.2.5+
- pip (Python package installer)

## Installation Methods

### 1. From PyPI (Recommended)

```bash
pip install django-metroui5
```

### 2. From Source

```bash
# Clone the repository
git clone https://github.com/DevCraftClub/django-metroui5.git
cd django-metroui5

# Install in development mode
pip install -e .
```

### 3. From GitHub

```bash
pip install git+https://github.com/DevCraftClub/django-metroui5.git
```

## Django Configuration

### 1. Add to INSTALLED_APPS

```python
# settings.py
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',

    # Add MetroUI5
    'metroui5',

    # Your applications
    'myapp',
]
```

### 2. Configure MetroUI5 (Optional)

```python
# settings.py
METROUI5 = {
    'css_url': {
        'url': 'metroui5/css/metro.all.css',
        'integrity': None,
        'crossorigin': None,
    },
    'javascript_url': {
        'url': 'metroui5/js/metro.all.js',
        'integrity': None,
        'crossorigin': None,
    },
    'icons_css_url': {
        'url': 'metroui5/icons/icons.css',
        'integrity': None,
        'crossorigin': None,
    },
    'theme': 'default',
    'set_placeholder': True,
    'required_css_class': 'required',
    'error_css_class': 'error',
    'success_css_class': 'success',
}
```

### 3. Configure Static Files

```python
# settings.py
STATIC_URL = '/static/'
STATIC_ROOT = BASE_DIR / 'staticfiles'

STATICFILES_DIRS = [
    BASE_DIR / 'static',
]
```

## Template Configuration

### 1. Load MetroUI5 in your base template

```html
{% load metroui5 %}

<!DOCTYPE html>
<html lang="en">
	<head>
		<meta charset="UTF-8" />
		<meta name="viewport" content="width=device-width, initial-scale=1.0" />
		<title>{% block title %}My App{% endblock %}</title>

		<!-- MetroUI5 CSS -->
		{% metroui5_css %} {% metroui5_icons_css %}
	</head>
	<body>
		<div class="container">{% block content %}{% endblock %}</div>

		<!-- MetroUI5 JavaScript -->
		{% metroui5_javascript %}
	</body>
</html>
```

### 2. Extend MetroUI5 base template

```html
{% extends "metroui5/layout/base.html" %} {% block content %}
<h1>Welcome to MetroUI5!</h1>
<p>Your content goes here.</p>
{% endblock %}
```

## URL Configuration

### 1. Include MetroUI5 URLs (Optional)

```python
# urls.py
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('myapp.urls')),

    # MetroUI5 URLs (optional)
    path('metroui5/', include('metroui5.urls')),
]
```

## Verification

### 1. Check Installation

```bash
python manage.py check
```

### 2. Run Migrations

```bash
python manage.py migrate
```

### 3. Collect Static Files

```bash
python manage.py collectstatic
```

### 4. Test Installation

```bash
python manage.py runserver
```

Visit http://127.0.0.1:8000/ and check if MetroUI5 is working correctly.

## Troubleshooting

### Common Issues

1. **Static files not loading**

   - Run `python manage.py collectstatic`
   - Check `STATIC_URL` and `STATIC_ROOT` settings

2. **Template tags not working**

   - Ensure `metroui5` is in `INSTALLED_APPS`
   - Check template syntax

3. **CSS/JS not applied**
   - Verify MetroUI5 configuration in settings
   - Check browser console for errors

## Next Steps

- [Quick Start Tutorial](Quick-Start-(Englisch)) - Get started with your first MetroUI5 components
- [Template Tags Reference](Template-Tags-Reference) - Learn about available template tags
- [Components Guide](Components-Guide) - Explore MetroUI components

---

_For more help, visit our [GitHub Issues](https://github.com/DevCraftClub/django-metroui5/issues) page._
