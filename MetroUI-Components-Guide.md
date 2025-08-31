# MetroUI Components Guide

Complete guide to all available MetroUI components and their usage in Django MetroUI5.

## Basic Components

### Buttons

MetroUI provides a comprehensive button system with multiple styles, sizes, and states.

#### Button Types

```html
<!-- Primary button -->
{% metroui5_button "Primary" button_type="primary" %}

<!-- Secondary button -->
{% metroui5_button "Secondary" button_type="secondary" %}

<!-- Success button -->
{% metroui5_button "Success" button_type="success" %}

<!-- Warning button -->
{% metroui5_button "Warning" button_type="warning" %}

<!-- Danger button -->
{% metroui5_button "Danger" button_type="danger" %}

<!-- Info button -->
{% metroui5_button "Info" button_type="info" %}
```

#### Button Sizes

```html
<!-- Small button -->
{% metroui5_button "Small" size="sm" %}

<!-- Default button -->
{% metroui5_button "Default" %}

<!-- Large button -->
{% metroui5_button "Large" size="lg" %}
```

#### Button Styles

```html
<!-- Outline button -->
{% metroui5_button "Outline" outline=True %}

<!-- Rounded button -->
{% metroui5_button "Rounded" rounded=True %}

<!-- Disabled button -->
{% metroui5_button "Disabled" disabled=True %}
```

#### Button with Icons

```html
<!-- Icon on the left -->
{% metroui5_button "Save" button_type="primary" icon="save" icon_position="left"
%}

<!-- Icon on the right -->
{% metroui5_button "Next" button_type="success" icon="arrow-right"
icon_position="right" %}

<!-- Icon only -->
{% metroui5_button "" button_type="info" icon="home" %}
```

### Tiles

Tiles are versatile components for displaying content in a grid layout.

#### Basic Tiles

```html
<!-- Simple tile -->
{% metroui5_tile "Title" %}
<p>Content goes here</p>
{% endmetroui5_tile %}

<!-- Tile with icon -->
{% metroui5_tile "Settings" icon="cog" %}
<p>Configure your application</p>
{% endmetroui5_tile %}
```

#### Tile Sizes

```html
<!-- Small tile -->
{% metroui5_tile "Small" size="small" %}

<!-- Medium tile -->
{% metroui5_tile "Medium" size="medium" %}

<!-- Large tile -->
{% metroui5_tile "Large" size="large" %}

<!-- Wide tile -->
{% metroui5_tile "Wide" size="wide" %}
```

#### Tile Colors

```html
<!-- Blue tile -->
{% metroui5_tile "Blue" color="blue" %}

<!-- Green tile -->
{% metroui5_tile "Green" color="green" %}

<!-- Red tile -->
{% metroui5_tile "Red" color="red" %}

<!-- Custom color -->
{% metroui5_tile "Custom" color="#ff6b6b" %}
```

#### Advanced Tiles

```html
<!-- Tile with badge -->
{% metroui5_tile "New Feature" badge="NEW" badge_color="red" %}

<!-- Tile with image -->
{% metroui5_tile "Profile" image="https://example.com/avatar.jpg" %}

<!-- Interactive tile -->
{% metroui5_tile "Click Me" data_role="hint" data_hint="Click to open" %}
```

### Cards

Cards provide a flexible container for displaying content with headers, content, and actions.

#### Basic Card

```html
{% metroui5_card %}
<div class="card-content">
	<p>Simple card content</p>
</div>
{% endmetroui5_card %}
```

#### Card with Header

```html
{% metroui5_card title="Card Title" %}
<div class="card-content">
	<p>Card content with header</p>
</div>
{% endmetroui5_card %}
```

#### Card with Actions

```html
{% metroui5_card title="User Profile" subtitle="User information">
<div class="card-content">
	<p>User details go here</p>
</div>
<div class="card-actions">
	{% metroui5_button "Edit" button_type="primary" %} {% metroui5_button "Delete"
	button_type="danger" %}
</div>
{% endmetroui5_card %}
```

#### Card with Image

```html
{% metroui5_card title="Product" image="https://example.com/product.jpg"
image_alt="Product image">
<div class="card-content">
	<p>Product description</p>
	<p class="price">$99.99</p>
</div>
<div class="card-actions">
	{% metroui5_button "Add to Cart" button_type="success" %}
</div>
{% endmetroui5_card %}
```

### Alerts

Alerts provide feedback to users about their actions or system status.

#### Alert Types

```html
<!-- Info alert -->
{% metroui5_alert "This is an informational message" alert_type="info" %}

<!-- Success alert -->
{% metroui5_alert "Operation completed successfully!" alert_type="success" %}

<!-- Warning alert -->
{% metroui5_alert "Please review your input" alert_type="warning" %}

<!-- Danger alert -->
{% metroui5_alert "An error occurred" alert_type="danger" %}
```

#### Dismissible Alerts

```html
{% metroui5_alert "This alert can be dismissed" alert_type="info"
dismissible=True %}
```

#### Alerts with Icons

```html
{% metroui5_alert "Success message" alert_type="success" icon="check" %} {%
metroui5_alert "Warning message" alert_type="warning" icon="warning" %}
```

### Progress Bars

Progress bars show the completion status of a process or operation.

#### Basic Progress

```html
<!-- Simple progress -->
{% metroui5_progress 50 %}

<!-- Progress with color -->
{% metroui5_progress 75 color="green" %}

<!-- Progress with size -->
{% metroui5_progress 25 color="red" size="large" %}
```

#### Advanced Progress

```html
<!-- Striped progress -->
{% metroui5_progress 60 color="blue" striped=True %}

<!-- Animated progress -->
{% metroui5_progress 80 color="green" striped=True animated=True %}

<!-- Custom progress -->
{% metroui5_progress 45 color="#ff6b6b" size="lg" %}
```

## Layout Components

### Container

Containers provide a responsive wrapper for your content.

```html
<!-- Default container -->
{% metroui5_container %}
<p>Content with max-width and centered</p>
{% endmetroui5_container %}

<!-- Fluid container -->
{% metroui5_container fluid=True %}
<p>Full-width content</p>
{% endmetroui5_container %}
```

### Grid System

MetroUI provides a powerful 12-column grid system for responsive layouts.

#### Rows and Cells

```html
<!-- Basic row -->
{% metroui5_row %}
<div class="cell-md-6">Left column</div>
<div class="cell-md-6">Right column</div>
{% endmetroui5_row %}

<!-- Responsive grid -->
{% metroui5_row %}
<div class="cell-12 cell-md-6 cell-lg-4">Column 1</div>
<div class="cell-12 cell-md-6 cell-lg-4">Column 2</div>
<div class="cell-12 cell-md-12 cell-lg-4">Column 3</div>
{% endmetroui5_row %}
```

#### Grid Helpers

```html
<!-- Offset columns -->
<div class="cell-md-6 cell-md-offset-3">Centered column</div>

<!-- Hidden/visible utilities -->
<div class="cell-12 hidden-md">Hidden on medium screens</div>
<div class="cell-12 visible-md">Visible only on medium screens</div>
```

## Navigation Components

### Navigation Menu

```html
{% metroui5_navigation navigation_items %}
```

**Navigation items structure:**

```python
navigation_items = [
    {
        'text': 'Home',
        'url': '/',
        'icon': 'home',
        'active': True,
        'children': [
            {'text': 'Dashboard', 'url': '/dashboard/'},
            {'text': 'Profile', 'url': '/profile/'}
        ]
    },
    {
        'text': 'About',
        'url': '/about/',
        'icon': 'info'
    }
]
```

### Breadcrumbs

```html
{% metroui5_breadcrumb breadcrumb_items %}
```

**Breadcrumb items structure:**

```python
breadcrumb_items = [
    {'text': 'Home', 'url': '/'},
    {'text': 'Products', 'url': '/products/'},
    {'text': 'Category', 'url': '/products/category/'},
    {'text': 'Current Page', 'url': None}
]
```

### App Bar

```html
<nav class="app-bar">
	<div class="app-bar-container">
		<div class="app-bar-start">
			<a href="/" class="app-bar-item">Logo</a>
		</div>
		<div class="app-bar-end">
			<a href="/profile" class="app-bar-item">Profile</a>
			<a href="/settings" class="app-bar-item">Settings</a>
		</div>
	</div>
</nav>
```

## Data Display Components

### Tables

```html
{% metroui5_table headers table_data %}
```

**Table data structure:**

```python
headers = ['Name', 'Email', 'Status']
table_data = [
    ['John Doe', 'john@example.com', 'Active'],
    ['Jane Smith', 'jane@example.com', 'Inactive']
]
```

#### Table Options

```html
<!-- Striped table -->
{% metroui5_table headers table_data striped=True %}

<!-- Hover effects -->
{% metroui5_table headers table_data hover=True %}

<!-- Bordered table -->
{% metroui5_table headers table_data bordered=True %}
```

### Lists

```html
{% metroui5_list list_items %}
```

**List items structure:**

```python
list_items = [
    {'text': 'Item 1', 'icon': 'check', 'url': '/item1/'},
    {'text': 'Item 2', 'icon': 'star', 'url': '/item2/'},
    {'text': 'Item 3', 'icon': 'heart', 'url': '/item3/'}
]
```

## Interactive Components

### Modals

```html
<!-- Modal trigger -->
{% metroui5_button "Open Modal" button_type="primary" data_role="hint"
data_hint="Click to open" %}

<!-- Modal -->
<div class="dialog" data-role="dialog" id="example-modal">
	<div class="dialog-title">Modal Title</div>
	<div class="dialog-content">
		<p>Modal content goes here</p>
	</div>
	<div class="dialog-actions">
		{% metroui5_button "Close" button_type="secondary" data_role="dialog-close"
		%} {% metroui5_button "Save" button_type="primary" %}
	</div>
</div>
```

### Tabs

```html
{% metroui5_tabs tabs_data %}
```

**Tabs data structure:**

```python
tabs_data = [
    {
        'title': 'Tab 1',
        'content': '<p>Content for tab 1</p>',
        'active': True
    },
    {
        'title': 'Tab 2',
        'content': '<p>Content for tab 2</p>'
    }
]
```

### Accordion

```html
{% metroui5_accordion accordion_items %}
```

**Accordion items structure:**

```python
accordion_items = [
    {
        'title': 'Section 1',
        'content': '<p>Content for section 1</p>',
        'expanded': True
    },
    {
        'title': 'Section 2',
        'content': '<p>Content for section 2</p>'
    }
]
```

## Form Components

### Form Fields

```html
<!-- Basic field -->
{% metroui5_field form.username %}

<!-- Field with size -->
{% metroui5_field form.email size="lg" %}

<!-- Field with placeholder -->
{% metroui5_field form.message placeholder="Enter your message" %}

<!-- Field with addon -->
{% metroui5_field form.price addon="$" addon_position="left" %}
```

### Form Layouts

```html
<!-- Horizontal form -->
{% metroui5_form form layout="horizontal" %}
<div class="row">
	<div class="cell-md-3">
		<label>{{ form.username.label }}</label>
	</div>
	<div class="cell-md-9">{% metroui5_field form.username %}</div>
</div>
{% endmetroui5_form %}

<!-- Inline form -->
{% metroui5_form form layout="inline" %} {% metroui5_field form.search %} {%
metroui5_button "Search" button_type="primary" %} {% endmetroui5_form %}
```

## Utility Components

### Icons

```html
<!-- Basic icon -->
{% metroui5_icon "home" %}

<!-- Icon with size -->
{% metroui5_icon "user" size="2x" %}

<!-- Icon with color -->
{% metroui5_icon "star" color="gold" %}

<!-- Icon with fixed width -->
{% metroui5_icon "envelope" fixed_width=True %}
```

### Badges

```html
<!-- Basic badge -->
{% metroui5_badge "New" %}

<!-- Badge with color -->
{% metroui5_badge "5" color="red" %}

<!-- Badge with size -->
{% metroui5_badge "VIP" color="gold" size="large" %}

<!-- Outline badge -->
{% metroui5_badge "Beta" outline=True %}
```

### Avatars

```html
<!-- Text avatar -->
{% metroui5_avatar "JD" %}

<!-- Image avatar -->
{% metroui5_avatar "https://example.com/avatar.jpg" image=True %}

<!-- Avatar with size and color -->
{% metroui5_avatar "Admin" size="large" color="blue" %}

<!-- Square avatar -->
{% metroui5_avatar "User" shape="square" %}
```

## Advanced Usage

### Custom Styling

```html
<!-- Custom CSS classes -->
{% metroui5_button "Custom" button_type="primary" class="my-custom-button" %}

<!-- Inline styles -->
{% metroui5_tile "Custom" style="background: linear-gradient(45deg, #ff6b6b,
#4ecdc4)" %}
<p>Custom styled tile</p>
{% endmetroui5_tile %}
```

### Dynamic Content

```html
<!-- Dynamic button text -->
{% metroui5_button user.get_full_name button_type="primary" %}

<!-- Conditional rendering -->
{% if user.is_staff %} {% metroui5_button "Admin Panel" button_type="danger" %}
{% endif %}

<!-- Loop through items -->
{% for item in items %} {% metroui5_tile item.title size="medium"
color=item.color %} {{ item.description }} {% endmetroui5_tile %} {% endfor %}
```

### JavaScript Integration

```html
<!-- Button with click handler -->
{% metroui5_button "Click Me" button_type="info" onclick="handleClick()" %}

<!-- Modal with custom behavior -->
<div class="dialog" data-role="dialog" id="custom-modal">
	<!-- Modal content -->
</div>

<script>
	document.addEventListener("DOMContentLoaded", function () {
		// Custom modal behavior
		const modal = document.getElementById("custom-modal");
		// ... custom logic
	});
</script>
```

## Best Practices

### Accessibility

1. **Use semantic HTML**

   ```html
   <!-- Good -->
   {% metroui5_button "Submit" button_type="primary" type="submit" %}

   <!-- Avoid -->
   <div class="button primary">Submit</div>
   ```

2. **Provide alt text for images**

   ```html
   {% metroui5_avatar "https://example.com/avatar.jpg" image=True alt="User
   avatar" %}
   ```

3. **Use ARIA labels when needed**
   ```html
   {% metroui5_button "Close" button_type="secondary" aria_label="Close dialog"
   %}
   ```

### Performance

1. **Lazy load heavy components**
2. **Use appropriate sizes**
3. **Minimize DOM manipulation**

### Responsive Design

1. **Use grid system effectively**
2. **Test on multiple devices**
3. **Consider mobile-first approach**

---

_For more examples and advanced usage, see the [Examples Guide](examples.md)._
