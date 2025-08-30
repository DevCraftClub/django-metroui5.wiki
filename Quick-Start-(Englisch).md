# Quick Start Tutorial

Get started with Django MetroUI5 in minutes! This guide will walk you through creating your first MetroUI5-powered Django application.

## Prerequisites

- Django project already set up
- MetroUI5 installed and configured

If you haven't installed MetroUI5 yet, see the [Installation Guide](Installation-Guide).

## Step 1: Basic Template Setup

### Create your base template

```html
<!-- templates/base.html -->
{% load metroui5 %}

<!DOCTYPE html>
<html lang="en">
	<head>
		<meta charset="UTF-8" />
		<meta name="viewport" content="width=device-width, initial-scale=1.0" />
		<title>{% block title %}My MetroUI5 App{% endblock %}</title>

		<!-- MetroUI5 CSS -->
		{% metroui5_css %} {% metroui5_icons_css %}
	</head>
	<body>
		<!-- Navigation -->
		<nav class="app-bar">
			<div class="app-bar-container">
				<div class="app-bar-start">
					<a href="/" class="app-bar-item">My App</a>
				</div>
				<div class="app-bar-end">
					<a href="/about" class="app-bar-item">About</a>
					<a href="/contact" class="app-bar-item">Contact</a>
				</div>
			</div>
		</nav>

		<!-- Main Content -->
		<div class="container">{% block content %}{% endblock %}</div>

		<!-- MetroUI5 JavaScript -->
		{% metroui5_javascript %}
	</body>
</html>
```

## Step 2: Create Your First Page

### Create a simple view

```python
# views.py
from django.shortcuts import render

def home(request):
    return render(request, 'home.html')

def about(request):
    return render(request, 'about.html')
```

### Create the home template

```html
<!-- templates/home.html -->
{% extends 'base.html' %} {% block title %}Home - My MetroUI5 App{% endblock %}
{% block content %}
<div class="row">
	<div class="cell-12">
		<h1>Welcome to MetroUI5!</h1>
		<p>This is your first MetroUI5-powered Django application.</p>
	</div>
</div>

<div class="row">
	<div class="cell-md-4">
		{% metroui5_tile "Features" size="medium" color="blue" icon="star" %}
		<p>Beautiful MetroUI components</p>
		{% endmetroui5_tile %}
	</div>

	<div class="cell-md-4">
		{% metroui5_tile "Easy to Use" size="medium" color="green" icon="check" %}
		<p>Simple template tags</p>
		{% endmetroui5_tile %}
	</div>

	<div class="cell-md-4">
		{% metroui5_tile "Responsive" size="medium" color="orange" icon="mobile" %}
		<p>Works on all devices</p>
		{% endmetroui5_tile %}
	</div>
</div>

<div class="row">
	<div class="cell-12">
		{% metroui5_button "Get Started" button_type="primary" size="lg" %} {%
		metroui5_button "Learn More" button_type="secondary" outline=True %}
	</div>
</div>
{% endblock %}
```

## Step 3: Add Forms

### Create a form

```python
# forms.py
from django import forms

class ContactForm(forms.Form):
    name = forms.CharField(max_length=100, label='Name')
    email = forms.EmailField(label='Email')
    message = forms.CharField(widget=forms.Textarea, label='Message')
```

### Create a contact page

```html
<!-- templates/contact.html -->
{% extends 'base.html' %} {% load metroui5 %} {% block title %}Contact - My
MetroUI5 App{% endblock %} {% block content %}
<div class="row">
	<div class="cell-md-8">
		<h2>Contact Us</h2>
		<p>Send us a message and we'll get back to you.</p>

		{% metroui5_form form %}
		<div class="row">
			<div class="cell-md-6">{% metroui5_field form.name %}</div>
			<div class="cell-md-6">{% metroui5_field form.email %}</div>
		</div>
		<div class="row">
			<div class="cell-12">{% metroui5_field form.message %}</div>
		</div>
		<div class="row">
			<div class="cell-12">
				{% metroui5_button "Send Message" button_type="primary" %}
			</div>
		</div>
		{% endmetroui5_form %}
	</div>

	<div class="cell-md-4">
		<h3>Contact Information</h3>
		<p><strong>Email:</strong> info@myapp.com</p>
		<p><strong>Phone:</strong> +1 (555) 123-4567</p>
		<p><strong>Address:</strong> 123 Main St, City, Country</p>
	</div>
</div>
{% endblock %}
```

## Step 4: Add URL Patterns

```python
# urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
    path('about/', views.about, name='about'),
    path('contact/', views.contact, name='contact'),
]
```

## Step 5: Add Messages

### Update your view

```python
# views.py
from django.shortcuts import render, redirect
from django.contrib import messages
from .forms import ContactForm

def contact(request):
    if request.method == 'POST':
        form = ContactForm(request.POST)
        if form.is_valid():
            # Process the form data
            messages.success(request, 'Your message has been sent successfully!')
            return redirect('contact')
    else:
        form = ContactForm()

    return render(request, 'contact.html', {'form': form})
```

### Display messages in your template

```html
<!-- Add this to your base.html or any template -->
{% metroui5_messages %}
```

## Step 6: Add Interactive Components

### Add a modal

```html
<!-- templates/home.html -->
{% block content %}
<!-- Previous content... -->

<!-- Modal Trigger -->
{% metroui5_button "Open Modal" button_type="info" data_role="hint"
data_hint="Click to open modal" %}

<!-- Modal -->
<div class="dialog" data-role="dialog" id="welcome-modal">
	<div class="dialog-title">Welcome!</div>
	<div class="dialog-content">
		<p>Welcome to your new MetroUI5 application!</p>
		<p>This modal demonstrates the interactive capabilities of MetroUI5.</p>
	</div>
	<div class="dialog-actions">
		{% metroui5_button "Close" button_type="secondary" data_role="dialog-close"
		%}
	</div>
</div>

<!-- JavaScript to open modal -->
<script>
	document.addEventListener("DOMContentLoaded", function () {
		const modal = document.getElementById("welcome-modal");
		const trigger = document.querySelector('[data-role="hint"]');

		trigger.addEventListener("click", function () {
			Metro.dialog.open(modal);
		});
	});
</script>
{% endblock %}
```

## Step 7: Add Navigation

### Create a navigation component

```html
<!-- templates/includes/navigation.html -->
<nav class="navigation">
	<ul class="navigation-menu">
		<li class="navigation-item">
			<a href="{% url 'home' %}" class="navigation-link">
				<span class="mif-home"></span>
				<span class="navigation-text">Home</span>
			</a>
		</li>
		<li class="navigation-item">
			<a href="{% url 'about' %}" class="navigation-link">
				<span class="mif-info"></span>
				<span class="navigation-text">About</span>
			</a>
		</li>
		<li class="navigation-item">
			<a href="{% url 'contact' %}" class="navigation-link">
				<span class="mif-mail"></span>
				<span class="navigation-text">Contact</span>
			</a>
		</li>
	</ul>
</nav>
```

### Include it in your base template

```html
<!-- templates/base.html -->
<body>
	<!-- Navigation -->
	{% include 'includes/navigation.html' %}

	<!-- Main Content -->
	<div class="container">{% block content %}{% endblock %}</div>

	<!-- MetroUI5 JavaScript -->
	{% metroui5_javascript %}
</body>
```

## Step 8: Test Your Application

### Run the development server

```bash
python manage.py runserver
```

### Visit your application

- **Home page**: http://127.0.0.1:8000/
- **About page**: http://127.0.0.1:8000/about/
- **Contact page**: http://127.0.0.1:8000/contact/

## What You've Built

✅ **Responsive navigation** with MetroUI styling  
✅ **Beautiful tiles** showcasing your content  
✅ **Styled forms** with automatic MetroUI classes  
✅ **Interactive modals** and components  
✅ **Message system** for user feedback  
✅ **Mobile-friendly** design

## Next Steps

- [Template Tags Reference](Template-Tags-Reference) - Learn all available template tags
- [Components Guide](Components-Guide) - Explore more MetroUI components
- [Forms Guide](Forms-Guide) - Advanced form customization
- [Configuration Guide](Configuration-Guide) - Customize MetroUI5 settings

## Troubleshooting

### Common Issues

1. **Template tags not working**

   - Ensure `{% load metroui5 %}` is at the top of your template
   - Check that `metroui5` is in `INSTALLED_APPS`

2. **CSS not loading**

   - Run `python manage.py collectstatic`
   - Check browser console for 404 errors

3. **JavaScript not working**
   - Ensure `{% metroui5_javascript %}` is included
   - Check that MetroUI JS files are loading

---

**Navigation**: [Home](Home) | [Installation](Installation-Guide) | [Components](Components-Guide) | [Template Tags](Template-Tags-Reference)

**For Russian documentation, visit our [dedicated website](https://your-private-website.com)**

---

_Congratulations! You've successfully created your first MetroUI5-powered Django application!_
