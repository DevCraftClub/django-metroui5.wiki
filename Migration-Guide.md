# Migration Guide

This guide helps you migrate from other UI frameworks to Django MetroUI5. Whether you're coming from Bootstrap, Foundation, or another framework, this guide provides step-by-step instructions for a smooth transition.

## Table of Contents

- [Migration Overview](#migration-overview)
- [From Bootstrap](#from-bootstrap)
- [From Foundation](#from-foundation)
- [From Material-UI](#from-material-ui)
- [From Tailwind CSS](#from-tailwind-css)
- [From Custom CSS](#from-custom-css)
- [Migration Checklist](#migration-checklist)
- [Common Migration Patterns](#common-migration-patterns)
- [Testing Your Migration](#testing-your-migration)
- [Performance Considerations](#performance-considerations)

## Migration Overview

### Why Migrate to MetroUI5?

- **Modern Design**: MetroUI v5 offers a contemporary, flat design aesthetic
- **Django Integration**: Native Django integration with template tags and form renderers
- **Performance**: Optimized CSS and JavaScript for better performance
- **Accessibility**: Built-in accessibility features and ARIA support
- **Responsive**: Mobile-first responsive design approach
- **Customization**: Extensive theming and customization options

### Migration Strategy

1. **Assessment**: Evaluate current framework usage
2. **Planning**: Plan migration order and dependencies
3. **Implementation**: Migrate components systematically
4. **Testing**: Test functionality and appearance
5. **Optimization**: Optimize performance and user experience

## From Bootstrap

### Installation and Setup

**Before (Bootstrap):**

```python
# settings.py
INSTALLED_APPS = [
    'django_bootstrap5',
    # ... other apps
]
```

**After (MetroUI5):**

```python
# settings.py
INSTALLED_APPS = [
    'metroui5',
    # ... other apps
]

METROUI5 = {
    'css_url': {
        'url': 'metroui5/css/metro.all.css',
    },
    'javascript_url': {
        'url': 'metroui5/js/metro.all.js',
    },
}
```

### Template Changes

**Before (Bootstrap):**

```html
{% load django_bootstrap5 %}
<!DOCTYPE html>
<html>
	<head>
		{% bootstrap_css %} {% bootstrap_javascript %}
	</head>
	<body>
		<div class="container">
			<div class="row">
				<div class="col-md-6">
					<div class="card">
						<div class="card-header">Header</div>
						<div class="card-body">Content</div>
					</div>
				</div>
			</div>
		</div>
	</body>
</html>
```

**After (MetroUI5):**

```html
{% load metroui5 %}
<!DOCTYPE html>
<html>
	<head>
		{% metroui5_css %} {% metroui5_javascript %}
	</head>
	<body>
		<div class="container">
			<div class="row">
				<div class="cell-6">{% metroui5_card "Header" "Content" %}</div>
			</div>
		</div>
	</body>
</html>
```

### Component Mapping

| Bootstrap             | MetroUI5                    | Notes                       |
| --------------------- | --------------------------- | --------------------------- |
| `container`           | `container`                 | Same class name             |
| `row`                 | `row`                       | Same class name             |
| `col-md-6`            | `cell-6`                    | MetroUI uses `cell-` prefix |
| `btn btn-primary`     | `button primary`            | MetroUI button classes      |
| `alert alert-success` | `alert alert-success`       | Same structure              |
| `card`                | `{% metroui5_card %}`       | Use template tag            |
| `form-control`        | `input`                     | MetroUI input class         |
| `navbar`              | `{% metroui5_navigation %}` | Use template tag            |

### Form Migration

**Before (Bootstrap):**

```html
{% bootstrap_form form %}
```

**After (MetroUI5):**

```html
{% metroui5_form form %}
```

**Before (Bootstrap):**

```html
{% bootstrap_field field %}
```

**After (MetroUI5):**

```html
{% metroui5_field field %}
```

### Button Migration

**Before (Bootstrap):**

```html
<button class="btn btn-primary btn-lg">Large Button</button>
<button class="btn btn-outline-secondary">Outline Button</button>
```

**After (MetroUI5):**

```html
{% metroui5_button "Large Button" button_type="primary" size="lg" %} {%
metroui5_button "Outline Button" button_type="secondary" outline=True %}
```

### Grid System Migration

**Before (Bootstrap):**

```html
<div class="container">
	<div class="row">
		<div class="col-md-4 col-lg-3">Column 1</div>
		<div class="col-md-8 col-lg-9">Column 2</div>
	</div>
</div>
```

**After (MetroUI5):**

```html
{% metroui5_container %} {% metroui5_row %} {% metroui5_cell 4 %}Column 1{%
endmetroui5_cell %} {% metroui5_cell 8 %}Column 2{% endmetroui5_cell %} {%
endmetroui5_row %} {% endmetroui5_container %}
```

## From Foundation

### Installation and Setup

**Before (Foundation):**

```python
# settings.py
INSTALLED_APPS = [
    'foundation',
    # ... other apps
]
```

**After (MetroUI5):**

```python
# settings.py
INSTALLED_APPS = [
    'metroui5',
    # ... other apps
]
```

### Component Mapping

| Foundation       | MetroUI5                  | Notes                     |
| ---------------- | ------------------------- | ------------------------- |
| `grid-container` | `container`               | MetroUI container class   |
| `grid-x`         | `row`                     | MetroUI row class         |
| `cell small-6`   | `cell-6`                  | MetroUI cell classes      |
| `button primary` | `button primary`          | Same button classes       |
| `callout`        | `{% metroui5_alert %}`    | Use alert template tag    |
| `reveal`         | `{% metroui5_modal %}`    | Use modal template tag    |
| `dropdown`       | `{% metroui5_dropdown %}` | Use dropdown template tag |

### Form Migration

**Before (Foundation):**

```html
<form>
	<div class="grid-container">
		<div class="grid-x grid-padding-x">
			<div class="cell medium-6">
				<label>Name</label>
				<input type="text" class="form-control" />
			</div>
		</div>
	</div>
</form>
```

**After (MetroUI5):**

```html
{% metroui5_form form layout="horizontal" %}
```

## From Material-UI

### Component Mapping

| Material-UI      | MetroUI5                  | Notes                     |
| ---------------- | ------------------------- | ------------------------- |
| `Button`         | `{% metroui5_button %}`   | Use button template tag   |
| `Card`           | `{% metroui5_card %}`     | Use card template tag     |
| `TextField`      | `{% metroui5_input %}`    | Use input template tag    |
| `Dialog`         | `{% metroui5_modal %}`    | Use modal template tag    |
| `Snackbar`       | `{% metroui5_notify %}`   | Use notify template tag   |
| `LinearProgress` | `{% metroui5_progress %}` | Use progress template tag |

### Theme Migration

**Before (Material-UI):**

```javascript
const theme = createTheme({
	palette: {
		primary: {
			main: "#1976d2",
		},
		secondary: {
			main: "#dc004e",
		},
	},
});
```

**After (MetroUI5):**

```python
# settings.py
METROUI5 = {
    'theme': 'custom',
    # Custom CSS variables for theming
}
```

```css
/* Custom CSS */
:root {
	--primary-color: #1976d2;
	--secondary-color: #dc004e;
}
```

## From Tailwind CSS

### Utility Class Migration

| Tailwind CSS  | MetroUI5                  | Notes                        |
| ------------- | ------------------------- | ---------------------------- |
| `container`   | `container`               | Same class name              |
| `grid`        | `{% metroui5_grid %}`     | Use grid template tag        |
| `flex`        | MetroUI flexbox utilities | MetroUI has built-in flexbox |
| `p-4`         | MetroUI spacing classes   | Use MetroUI spacing system   |
| `text-center` | `text-center`             | Same utility class           |
| `bg-blue-500` | MetroUI color classes     | Use MetroUI color system     |

### Component Migration

**Before (Tailwind CSS):**

```html
<div class="max-w-sm rounded overflow-hidden shadow-lg">
	<div class="px-6 py-4">
		<div class="font-bold text-xl mb-2">Card Title</div>
		<p class="text-gray-700 text-base">Card content</p>
	</div>
</div>
```

**After (MetroUI5):**

```html
{% metroui5_card "Card Title" "Card content" %}
```

## From Custom CSS

### CSS Class Migration

**Before (Custom CSS):**

```css
.custom-button {
	background-color: #007bff;
	color: white;
	padding: 10px 20px;
	border-radius: 5px;
	border: none;
}

.custom-card {
	border: 1px solid #ddd;
	border-radius: 8px;
	padding: 20px;
	margin: 10px;
	box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}
```

**After (MetroUI5):**

```html
<!-- Use MetroUI button classes -->
{% metroui5_button "Button Text" button_type="primary" %}

<!-- Use MetroUI card template tag -->
{% metroui5_card "Card Title" "Card content" %}
```

### Layout Migration

**Before (Custom CSS):**

```css
.page-layout {
	max-width: 1200px;
	margin: 0 auto;
	padding: 0 15px;
}

.sidebar {
	width: 250px;
	float: left;
}

.main-content {
	margin-left: 250px;
	padding: 20px;
}
```

**After (MetroUI5):**

```html
{% metroui5_container %} {% metroui5_row %} {% metroui5_cell 3 %} {%
metroui5_sidebar sidebar_items %} {% endmetroui5_cell %} {% metroui5_cell 9 %}
<div class="main-content">
	<!-- Main content here -->
</div>
{% endmetroui5_cell %} {% endmetroui5_row %} {% endmetroui5_container %}
```

## Migration Checklist

### Pre-Migration

- [ ] **Audit current usage**: Document all framework-specific classes and components
- [ ] **Identify dependencies**: List components that depend on current framework
- [ ] **Plan migration order**: Determine which components to migrate first
- [ ] **Set up MetroUI5**: Install and configure MetroUI5 in your project
- [ ] **Create test environment**: Set up separate environment for testing migration

### During Migration

- [ ] **Migrate templates**: Update Django templates to use MetroUI5
- [ ] **Update forms**: Replace form rendering with MetroUI5 template tags
- [ ] **Migrate components**: Convert framework-specific components to MetroUI5
- [ ] **Update CSS**: Replace framework CSS classes with MetroUI5 equivalents
- [ ] **Test functionality**: Ensure all components work as expected

### Post-Migration

- [ ] **Remove old framework**: Uninstall previous UI framework
- [ ] **Clean up CSS**: Remove unused CSS classes and styles
- [ ] **Optimize performance**: Optimize MetroUI5 usage for better performance
- [ ] **Update documentation**: Update project documentation to reflect MetroUI5 usage
- [ ] **Train team**: Ensure team members understand MetroUI5 usage

## Common Migration Patterns

### 1. Container and Grid Migration

**Pattern**: Replace framework grid system with MetroUI5 grid

```html
<!-- Before (any framework) -->
<div class="container">
	<div class="row">
		<div class="col-md-6">Left Column</div>
		<div class="col-md-6">Right Column</div>
	</div>
</div>

<!-- After (MetroUI5) -->
{% metroui5_container %} {% metroui5_row %} {% metroui5_cell 6 %}Left Column{%
endmetroui5_cell %} {% metroui5_cell 6 %}Right Column{% endmetroui5_cell %} {%
endmetroui5_row %} {% endmetroui5_container %}
```

### 2. Form Migration

**Pattern**: Replace framework form rendering with MetroUI5

```html
<!-- Before (any framework) -->
<form>{{ form.as_p }}</form>

<!-- After (MetroUI5) -->
{% metroui5_form form %}
```

### 3. Component Migration

**Pattern**: Replace framework components with MetroUI5 template tags

```html
<!-- Before (any framework) -->
<div class="alert alert-success">Success message</div>
<button class="btn btn-primary">Primary Button</button>

<!-- After (MetroUI5) -->
{% metroui5_alert "Success message" alert_type="success" %} {% metroui5_button
"Primary Button" button_type="primary" %}
```

### 4. Navigation Migration

**Pattern**: Replace framework navigation with MetroUI5

```html
<!-- Before (any framework) -->
<nav class="navbar">
	<ul class="nav-menu">
		<li><a href="/">Home</a></li>
		<li><a href="/about">About</a></li>
	</ul>
</nav>

<!-- After (MetroUI5) -->
{% metroui5_navigation navigation_items %}
```

## Testing Your Migration

### Functional Testing

1. **Component functionality**: Test all migrated components
2. **Form submission**: Verify forms work correctly
3. **Navigation**: Test navigation and routing
4. **Responsiveness**: Test on various screen sizes
5. **Accessibility**: Verify accessibility features work

### Visual Testing

1. **Layout consistency**: Ensure layouts match design requirements
2. **Component appearance**: Verify components look correct
3. **Theme consistency**: Check theme application
4. **Cross-browser**: Test in different browsers
5. **Mobile testing**: Test on mobile devices

### Performance Testing

1. **Page load time**: Measure page load performance
2. **Bundle size**: Check CSS/JS bundle sizes
3. **Memory usage**: Monitor browser memory usage
4. **Rendering performance**: Test component rendering speed

## Performance Considerations

### CSS Optimization

- **Remove unused CSS**: Clean up unused framework CSS
- **Minify CSS**: Use minified MetroUI5 CSS files
- **Critical CSS**: Inline critical CSS for above-the-fold content

### JavaScript Optimization

- **Lazy loading**: Load MetroUI5 JavaScript asynchronously
- **Component initialization**: Initialize only required components
- **Event delegation**: Use event delegation for dynamic content

### Asset Optimization

- **CDN usage**: Consider using CDN for MetroUI5 files
- **Compression**: Enable gzip/brotli compression
- **Caching**: Implement proper caching strategies

### Bundle Optimization

- **Tree shaking**: Remove unused MetroUI5 components
- **Code splitting**: Split code into smaller chunks
- **Dynamic imports**: Use dynamic imports for non-critical components

---

_For additional help with migration, check the [Troubleshooting Guide](Troubleshooting-Guide) or create an issue on GitHub._
