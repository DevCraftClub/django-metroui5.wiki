# CSS and JavaScript Configuration

Django MetroUI5 provides extensive configuration options for customizing CSS and JavaScript files. You can use local static files, external CDN links, or a combination of both.

## Table of Contents

- [Basic Configuration](#basic-configuration)
- [Local Static Files](#local-static-files)
- [External CDN Links](#external-cdn-links)
- [Custom CSS/JS Files](#custom-cssjs-files)
- [Theme Configuration](#theme-configuration)
- [Advanced Options](#advanced-options)
- [Template Tags](#template-tags)
- [Examples](#examples)

## Basic Configuration

Configure MetroUI5 CSS and JavaScript files in your Django settings:

```python
# settings.py

METROUI5 = {
    'css_url': {
        'url': 'metroui5/css/metro.all.css',
        'integrity': None,
        'crossorigin': None,
        'type': 'text/css',
        'media': 'all',
    },
    'javascript_url': {
        'url': 'metroui5/js/metro.all.js',
        'integrity': None,
        'crossorigin': None,
        'type': 'text/javascript',
        'defer': False,
        'async': False,
    },
    'icons_css_url': {
        'url': 'metroui5/icons/icons.css',
        'integrity': None,
        'crossorigin': None,
        'type': 'text/css',
        'media': 'all',
    },
}
```

## Local Static Files

### Using Local Static Files

You can specify local static files relative to your static directory:

```python
# settings.py

METROUI5 = {
    'css_url': {
        'url': 'css/custom-metro.css',  # Will be served from /static/css/custom-metro.css
    },
    'javascript_url': {
        'url': 'js/custom-metro.js',    # Will be served from /static/js/custom-metro.js
    },
}
```

### Absolute Paths

You can also use absolute paths:

```python
# settings.py

METROUI5 = {
    'css_url': {
        'url': '/static/css/custom-metro.css',
    },
    'javascript_url': {
        'url': '/static/js/custom-metro.js',
    },
}
```

### Custom Static File Structure

Organize your custom MetroUI files in your project:

```
your_project/
├── static/
│   ├── css/
│   │   ├── metro-custom.css
│   │   └── metro-overrides.css
│   └── js/
│       ├── metro-custom.js
│       └── metro-plugins.js
```

Then configure in settings:

```python
# settings.py

METROUI5 = {
    'css_url': {
        'url': 'css/metro-custom.css',
    },
    'javascript_url': {
        'url': 'js/metro-custom.js',
    },
}
```

## External CDN Links

### Using CDN Links

You can use external CDN links for MetroUI files:

```python
# settings.py

METROUI5 = {
    'css_url': {
        'url': 'https://cdn.jsdelivr.net/npm/metro-ui@5.1.17/css/metro.all.css',
        'integrity': 'sha384-...',  # Optional: for security
        'crossorigin': 'anonymous',
    },
    'javascript_url': {
        'url': 'https://cdn.jsdelivr.net/npm/metro-ui@5.1.17/js/metro.all.js',
        'integrity': 'sha384-...',  # Optional: for security
        'crossorigin': 'anonymous',
    },
}
```

### CDN Mode

Enable CDN mode for automatic CDN usage:

```python
# settings.py

METROUI5 = {
    'cdn_mode': True,
    'css_url': {
        'url': 'https://cdn.jsdelivr.net/npm/metro-ui@5.1.17/css/metro.all.css',
    },
    'javascript_url': {
        'url': 'https://cdn.jsdelivr.net/npm/metro-ui@5.1.17/js/metro.all.js',
    },
}
```

### Popular CDN Providers

#### jsDelivr

```python
METROUI5 = {
    'css_url': {
        'url': 'https://cdn.jsdelivr.net/npm/metro-ui@5.1.17/css/metro.all.css',
    },
    'javascript_url': {
        'url': 'https://cdn.jsdelivr.net/npm/metro-ui@5.1.17/js/metro.all.js',
    },
}
```

#### unpkg

```python
METROUI5 = {
    'css_url': {
        'url': 'https://unpkg.com/metro-ui@5.1.17/css/metro.all.css',
    },
    'javascript_url': {
        'url': 'https://unpkg.com/metro-ui@5.1.17/js/metro.all.js',
    },
}
```

#### cdnjs

```python
METROUI5 = {
    'css_url': {
        'url': 'https://cdnjs.cloudflare.com/ajax/libs/metro-ui/5.1.17/css/metro.all.css',
    },
    'javascript_url': {
        'url': 'https://cdnjs.cloudflare.com/ajax/libs/metro-ui/5.1.17/js/metro.all.js',
    },
}
```

## Custom CSS/JS Files

### Adding Custom CSS Files

Include additional CSS files beyond the main MetroUI CSS:

```python
# settings.py

METROUI5 = {
    'custom_css_files': [
        'css/custom-styles.css',
        'css/theme-overrides.css',
        'css/print-styles.css',
    ],
}
```

### Adding Custom JavaScript Files

Include additional JavaScript files:

```python
# settings.py

METROUI5 = {
    'custom_javascript_files': [
        'js/custom-functions.js',
        'js/plugins.js',
        'js/analytics.js',
    ],
}
```

### Mixed Local and CDN Files

You can mix local and CDN files:

```python
# settings.py

METROUI5 = {
    'css_url': {
        'url': 'https://cdn.jsdelivr.net/npm/metro-ui@5.1.17/css/metro.all.css',
        'crossorigin': 'anonymous',
    },
    'custom_css_files': [
        'css/local-overrides.css',  # Local file
        'https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500&display=swap',  # External
    ],
    'javascript_url': {
        'url': 'https://cdn.jsdelivr.net/npm/metro-ui@5.1.17/js/metro.all.js',
        'crossorigin': 'anonymous',
    },
    'custom_javascript_files': [
        'js/local-scripts.js',  # Local file
    ],
}
```

## Theme Configuration

### Using Built-in Themes

MetroUI5 supports multiple themes:

```python
# settings.py

METROUI5 = {
    'theme': 'dark',  # Will load /static/metroui5/themes/dark.css
}
```

### Custom Theme Files

Create your own theme files:

```python
# settings.py

METROUI5 = {
    'theme': 'corporate',  # Will load /static/metroui5/themes/corporate.css
}
```

### Theme File Structure

```
your_project/
├── static/
│   └── metroui5/
│       └── themes/
│           ├── dark.css
│           ├── corporate.css
│           └── minimal.css
```

## Advanced Options

### Version Control and Cache Busting

Add version numbers for cache busting:

```python
# settings.py

METROUI5 = {
    'version': '1.0.0',  # Adds ?v=1.0.0 to URLs
    'css_url': {
        'url': 'css/metro-custom.css',
    },
}
```

### Minified vs Development Files

Choose between minified and development files:

```python
# settings.py

METROUI5 = {
    'minified': True,  # Use minified files in production
    'css_url': {
        'url': 'css/metro.all.min.css' if getattr(settings, 'DEBUG', False) else 'css/metro.all.css',
    },
}
```

### Integrity and Security

Use integrity checks for external files:

```python
# settings.py

METROUI5 = {
    'css_url': {
        'url': 'https://cdn.jsdelivr.net/npm/metro-ui@5.1.17/css/metro.all.css',
        'integrity': 'sha384-abc123...',
        'crossorigin': 'anonymous',
    },
}
```

### Media Queries

Specify media queries for CSS files:

```python
# settings.py

METROUI5 = {
    'css_url': {
        'url': 'css/metro.all.css',
        'media': 'screen',
    },
    'custom_css_files': [
        {
            'url': 'css/print.css',
            'media': 'print',
        },
        {
            'url': 'css/mobile.css',
            'media': 'screen and (max-width: 768px)',
        },
    ],
}
```

### JavaScript Loading Options

Control JavaScript loading behavior:

```python
# settings.py

METROUI5 = {
    'javascript_url': {
        'url': 'js/metro.all.js',
        'defer': True,    # Defer loading
        'async': False,   # Don't load asynchronously
    },
    'javascript_in_head': False,  # Load in body (default)
}
```

## Template Tags

### Basic CSS/JS Inclusion

```html
{% load metroui5 %}

<!-- Include core MetroUI CSS -->
{% metroui5_css %}

<!-- Include core MetroUI JavaScript -->
{% metroui5_javascript %}

<!-- Include icons CSS -->
{% metroui5_icons_css %}
```

### Custom Files

```html
{% load metroui5 %}

<!-- Include custom CSS files -->
{% metroui5_custom_css %}

<!-- Include custom JavaScript files -->
{% metroui5_custom_javascript %}
```

### All-in-One Tags

```html
{% load metroui5 %}

<!-- Include all CSS (core + theme + custom) -->
{% metroui5_all_css %}

<!-- Include all JavaScript (core + custom) -->
{% metroui5_all_javascript %}
```

### Utility Tags

```html
{% load metroui5 %}

<!-- Check if CDN mode is enabled -->
{% if metroui5_cdn_mode %}
<p>Using CDN files</p>
{% endif %}

<!-- Get file version for cache busting -->
<script>
	var version = "{% metroui5_file_version %}";
</script>
```

## Examples

### Complete Configuration Example

```python
# settings.py

METROUI5 = {
    # Core MetroUI files
    'css_url': {
        'url': 'https://cdn.jsdelivr.net/npm/metro-ui@5.1.17/css/metro.all.css',
        'integrity': 'sha384-abc123...',
        'crossorigin': 'anonymous',
        'type': 'text/css',
        'media': 'all',
    },
    'javascript_url': {
        'url': 'https://cdn.jsdelivr.net/npm/metro-ui@5.1.17/js/metro.all.js',
        'integrity': 'sha384-def456...',
        'crossorigin': 'anonymous',
        'type': 'text/javascript',
        'defer': False,
        'async': False,
    },
    'icons_css_url': {
        'url': 'https://cdn.jsdelivr.net/npm/metro-ui@5.1.17/icons/icons.css',
        'crossorigin': 'anonymous',
    },

    # Theme
    'theme': 'corporate',

    # Custom files
    'custom_css_files': [
        'css/custom-styles.css',
        'css/print.css',
        {
            'url': 'https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500&display=swap',
            'crossorigin': 'anonymous',
        },
    ],
    'custom_javascript_files': [
        'js/custom-functions.js',
        'js/analytics.js',
        {
            'url': 'https://cdn.jsdelivr.net/npm/chart.js@3.7.0/dist/chart.min.js',
            'crossorigin': 'anonymous',
        },
    ],

    # Advanced options
    'cdn_mode': True,
    'minified': True,
    'version': '1.0.0',
    'javascript_in_head': False,
}
```

### Template Usage Example

```html
{% load metroui5 %}
<!DOCTYPE html>
<html lang="en">
	<head>
		<meta charset="UTF-8" />
		<meta name="viewport" content="width=device-width, initial-scale=1.0" />
		<title>My MetroUI5 App</title>

		<!-- Include all CSS files -->
		{% metroui5_all_css %}

		<!-- Additional head content -->
		<meta name="description" content="My MetroUI5 Application" />
	</head>
	<body>
		<!-- Your content here -->
		<div class="container">
			<h1>Welcome to MetroUI5</h1>
			<p>This app uses custom CSS and JavaScript configuration.</p>
		</div>

		<!-- Include all JavaScript files -->
		{% metroui5_all_javascript %}

		<!-- Custom inline scripts -->
		<script>
			console.log("MetroUI5 loaded successfully!");
		</script>
	</body>
</html>
```

### Environment-Specific Configuration

```python
# settings/base.py

METROUI5 = {
    'css_url': {
        'url': 'metroui5/css/metro.all.css',
    },
    'javascript_url': {
        'url': 'metroui5/js/metro.all.js',
    },
}

# settings/development.py
from .base import *

METROUI5.update({
    'custom_css_files': [
        'css/dev-overrides.css',
        'css/debug.css',
    ],
    'custom_javascript_files': [
        'js/dev-tools.js',
    ],
    'minified': False,
})

# settings/production.py
from .base import *

METROUI5.update({
    'css_url': {
        'url': 'https://cdn.jsdelivr.net/npm/metro-ui@5.1.17/css/metro.all.min.css',
        'crossorigin': 'anonymous',
    },
    'javascript_url': {
        'url': 'https://cdn.jsdelivr.net/npm/metro-ui@5.1.17/js/metro.all.min.js',
        'crossorigin': 'anonymous',
    },
    'minified': True,
    'version': '1.0.0',
})
```

## Best Practices

### 1. Use CDN for Production

- Use CDN links in production for better performance
- Include integrity checks for security
- Set appropriate crossorigin attributes

### 2. Local Files for Development

- Use local files during development for easier debugging
- Keep development and production configurations separate

### 3. Optimize Loading

- Use `defer` for non-critical JavaScript
- Consider `async` for analytics and tracking scripts
- Group related CSS/JS files together

### 4. Version Control

- Use version numbers for cache busting
- Update versions when files change
- Consider using build hashes for automatic versioning

### 5. Security

- Always use HTTPS for external resources
- Include integrity checks for external files
- Set appropriate CORS policies

---

_For more information about MetroUI5 configuration, see the [API Reference](API-Reference) and [Troubleshooting Guide](Troubleshooting-Guide)._
