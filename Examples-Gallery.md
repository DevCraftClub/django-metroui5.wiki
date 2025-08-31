# Examples Gallery

This gallery showcases various MetroUI5 components and usage patterns with real-world examples. Each example includes the code, output, and explanation.

## Table of Contents

- [Layout Examples](#layout-examples)
- [Component Examples](#component-examples)
- [Form Examples](#form-examples)
- [Navigation Examples](#navigation-examples)
- [Interactive Examples](#interactive-examples)
- [Real-World Applications](#real-world-applications)

## Layout Examples

### Basic Grid Layout

**Code:**

```html
{% load metroui5 %} {% metroui5_container %} {% metroui5_row %} {% metroui5_cell
12 %}
<h1>Full Width Header</h1>
{% endmetroui5_cell %} {% endmetroui5_row %} {% metroui5_row %} {% metroui5_cell
3 %}
<h3>Sidebar</h3>
<p>This is a 3-column sidebar.</p>
{% endmetroui5_cell %} {% metroui5_cell 9 %}
<h3>Main Content</h3>
<p>This is the main content area taking up 9 columns.</p>
{% endmetroui5_cell %} {% endmetroui5_row %} {% metroui5_row %} {% metroui5_cell
4 %}
<h4>Column 1</h4>
<p>Equal width columns.</p>
{% endmetroui5_cell %} {% metroui5_cell 4 %}
<h4>Column 2</h4>
<p>Equal width columns.</p>
{% endmetroui5_cell %} {% metroui5_cell 4 %}
<h4>Column 3</h4>
<p>Equal width columns.</p>
{% endmetroui5_cell %} {% endmetroui5_row %} {% endmetroui5_container %}
```

**Result:** A responsive grid layout with a full-width header, sidebar + main content, and three equal columns.

### Responsive Grid

**Code:**

```html
{% load metroui5 %} {% metroui5_container %} {% metroui5_row %} {% metroui5_cell
12 %}
<h2>Responsive Grid</h2>
{% endmetroui5_cell %} {% endmetroui5_row %} {% metroui5_row %} {% metroui5_cell
12 %}
<div class="visible-small">
	<p>This content is only visible on small screens.</p>
</div>

<div class="visible-medium">
	<p>This content is only visible on medium screens.</p>
</div>

<div class="visible-large">
	<p>This content is only visible on large screens.</p>
</div>
{% endmetroui5_cell %} {% endmetroui5_row %} {% endmetroui5_container %}
```

**Result:** Content that adapts to different screen sizes using MetroUI's responsive utilities.

## Component Examples

### Button Gallery

**Code:**

```html
{% load metroui5 %}

<h3>Button Variants</h3>

<!-- Basic Buttons -->
{% metroui5_button "Default Button" %} {% metroui5_button "Primary Button"
button_type="primary" %} {% metroui5_button "Secondary Button"
button_type="secondary" %} {% metroui5_button "Success Button"
button_type="success" %} {% metroui5_button "Danger Button" button_type="danger"
%} {% metroui5_button "Warning Button" button_type="warning" %} {%
metroui5_button "Info Button" button_type="info" %}

<h3>Button Sizes</h3>

{% metroui5_button "Small Button" size="sm" %} {% metroui5_button "Default
Button" %} {% metroui5_button "Large Button" size="lg" %}

<h3>Outline Buttons</h3>

{% metroui5_button "Primary Outline" button_type="primary" outline=True %} {%
metroui5_button "Secondary Outline" button_type="secondary" outline=True %} {%
metroui5_button "Success Outline" button_type="success" outline=True %}

<h3>Button with Icons</h3>

{% metroui5_button "Save" button_type="primary" icon="save" %} {%
metroui5_button "Delete" button_type="danger" icon="delete" %} {%
metroui5_button "Download" button_type="success" icon="download" %}
```

**Result:** A comprehensive collection of button styles, sizes, and variants.

### Alert Examples

**Code:**

```html
{% load metroui5 %} {% metroui5_alert "This is an info alert" alert_type="info"
%} {% metroui5_alert "This is a success alert" alert_type="success" %} {%
metroui5_alert "This is a warning alert" alert_type="warning" %} {%
metroui5_alert "This is a danger alert" alert_type="danger" %} {% metroui5_alert
"This is an error alert" alert_type="error" %}

<h3>Dismissible Alerts</h3>

{% metroui5_alert "This alert can be dismissed" alert_type="info"
dismissible=True %} {% metroui5_alert "Success alert with dismiss button"
alert_type="success" dismissible=True %}
```

**Result:** Various alert types with different styles and dismissible options.

### Card Gallery

**Code:**

```html
{% load metroui5 %} {% metroui5_row %} {% metroui5_cell 4 %} {% metroui5_card
"Simple Card" "This is a basic card with just content." %} {% endmetroui5_cell
%} {% metroui5_cell 4 %} {% metroui5_card "Card with Header" "Content here"
"Footer text" %} {% endmetroui5_cell %} {% metroui5_cell 4 %} {% metroui5_card
"Interactive Card" %}
<p>This card has custom content.</p>
{% metroui5_button "Action" button_type="primary" %} {% endmetroui5_card %} {%
endmetroui5_cell %} {% endmetroui5_row %}
```

**Result:** Different card layouts and content structures.

### Progress Indicators

**Code:**

```html
{% load metroui5 %}

<h3>Progress Bars</h3>

{% metroui5_progress 25 %} {% metroui5_progress 50 color="green" %} {%
metroui5_progress 75 color="orange" %} {% metroui5_progress 100 color="red" %}

<h3>Different Sizes</h3>

{% metroui5_progress 60 size="mini" %} {% metroui5_progress 60 size="small" %}
{% metroui5_progress 60 %} {% metroui5_progress 60 size="large" %}

<h3>Custom Values</h3>

{% metroui5_progress 7 max_value=10 color="blue" %} {% metroui5_progress 3
max_value=5 color="green" %}
```

**Result:** Progress bars with different values, colors, and sizes.

### Tile Gallery

**Code:**

```html
{% load metroui5 %} {% metroui5_row %} {% metroui5_cell 3 %} {% metroui5_tile
"Users" "1,234 active users" size="small" color="blue" icon="users" %} {%
endmetroui5_cell %} {% metroui5_cell 3 %} {% metroui5_tile "Revenue" "$45,678"
size="small" color="green" icon="dollar" %} {% endmetroui5_cell %} {%
metroui5_cell 3 %} {% metroui5_tile "Orders" "567 pending" size="small"
color="orange" icon="cart" %} {% endmetroui5_cell %} {% metroui5_cell 3 %} {%
metroui5_tile "Support" "23 tickets" size="small" color="red" icon="help" %} {%
endmetroui5_cell %} {% endmetroui5_row %} {% metroui5_row %} {% metroui5_cell 6
%} {% metroui5_tile "Analytics" "Detailed analytics dashboard" size="wide"
color="purple" icon="chart" %} {% endmetroui5_cell %} {% metroui5_cell 6 %} {%
metroui5_tile "Settings" "Application configuration" size="wide" color="gray"
icon="cog" %} {% endmetroui5_cell %} {% endmetroui5_row %}
```

**Result:** A dashboard-style layout with various tile sizes, colors, and icons.

## Form Examples

### Basic Form

**Code:**

```html
{% load metroui5 %}

<h3>Contact Form</h3>

{% metroui5_form contact_form %}
```

**Result:** A fully styled MetroUI form with proper validation and error handling.

### Horizontal Form Layout

**Code:**

```html
{% load metroui5 %}

<h3>Horizontal Form</h3>

{% metroui5_form user_form layout="horizontal" %}
```

**Result:** A form with labels on the left and fields on the right.

### Individual Form Fields

**Code:**

```html
{% load metroui5 %}

<form method="post">
	{% csrf_token %}

	<div class="form-group">{% metroui5_field form.username %}</div>

	<div class="form-group">{% metroui5_field form.email %}</div>

	<div class="form-group">{% metroui5_field form.password %}</div>

	{% metroui5_button "Submit" button_type="primary" type="submit" %}
</form>
```

**Result:** Custom form layout with individual field styling.

### Form with Errors

**Code:**

```html
{% load metroui5 %} {% if form.errors %} {% metroui5_form_errors form %} {%
endif %} {% metroui5_form form %}
```

**Result:** Form with styled error messages displayed above the form.

## Navigation Examples

### Basic Navigation

**Code:**

```html
{% load metroui5 %} {% metroui5_navigation navigation_items %}
```

**Python Context:**

```python
navigation_items = [
    {'text': 'Home', 'url': '/'},
    {'text': 'About', 'url': '/about/'},
    {'text': 'Services', 'url': '/services/'},
    {'text': 'Contact', 'url': '/contact/'},
]
```

**Result:** A horizontal navigation menu with proper styling.

### Sidebar Navigation

**Code:**

```html
{% load metroui5 %} {% metroui5_sidebar sidebar_items %}
```

**Python Context:**

```python
sidebar_items = [
    {'text': 'Dashboard', 'url': '/dashboard/'},
    {'text': 'Users', 'url': '/users/'},
    {'text': 'Settings', 'url': '/settings/'},
    {'text': 'Reports', 'url': '/reports/'},
]
```

**Result:** A vertical sidebar navigation menu.

### Breadcrumb Navigation

**Code:**

```html
{% load metroui5 %} {% metroui5_breadcrumb breadcrumb_items %}
```

**Python Context:**

```python
breadcrumb_items = [
    {'text': 'Home', 'url': '/'},
    {'text': 'Users', 'url': '/users/'},
    {'text': 'John Doe', 'url': '#'},
]
```

**Result:** A breadcrumb trail showing the current page location.

## Interactive Examples

### Accordion

**Code:**

```html
{% load metroui5 %} {% metroui5_accordion accordion_items %}
```

**Python Context:**

```python
accordion_items = [
    {'title': 'Section 1', 'content': 'Content for section 1'},
    {'title': 'Section 2', 'content': 'Content for section 2'},
    {'title': 'Section 3', 'content': 'Content for section 3'},
]
```

**Result:** An expandable accordion component.

### Tabs

**Code:**

```html
{% load metroui5 %} {% metroui5_tabs tabs_data %}
```

**Python Context:**

```python
tabs_data = [
    {'title': 'Overview', 'content': 'Overview content here'},
    {'title': 'Details', 'content': 'Detailed information here'},
    {'title': 'Settings', 'content': 'Settings configuration here'},
]
```

**Result:** A tabbed interface for organizing content.

### Modal Dialog

**Code:**

```html
{% load metroui5 %} {% metroui5_modal "Confirm Action" "Are you sure you want to
proceed with this action?" %}
```

**Result:** A modal dialog for user confirmation.

### Dropdown Menu

**Code:**

```html
{% load metroui5 %} {% metroui5_dropdown dropdown_items "Select Option" %}
```

**Python Context:**

```python
dropdown_items = [
    {'text': 'Option 1', 'url': '#'},
    {'text': 'Option 2', 'url': '#'},
    {'text': 'Option 3', 'url': '#'},
]
```

**Result:** A dropdown menu with various options.

## Real-World Applications

### Dashboard Layout

**Code:**

```html
{% load metroui5 %} {% metroui5_container %}
<!-- Header -->
{% metroui5_row %} {% metroui5_cell 12 %}
<h1>Admin Dashboard</h1>
{% endmetroui5_cell %} {% endmetroui5_row %}

<!-- Stats Tiles -->
{% metroui5_row %} {% metroui5_cell 3 %} {% metroui5_tile "Users" "1,234"
size="small" color="blue" icon="users" %} {% endmetroui5_cell %} {%
metroui5_cell 3 %} {% metroui5_tile "Revenue" "$45,678" size="small"
color="green" icon="dollar" %} {% endmetroui5_cell %} {% metroui5_cell 3 %} {%
metroui5_tile "Orders" "567" size="small" color="orange" icon="cart" %} {%
endmetroui5_cell %} {% metroui5_cell 3 %} {% metroui5_tile "Support" "23"
size="small" color="red" icon="help" %} {% endmetroui5_cell %} {%
endmetroui5_row %}

<!-- Main Content -->
{% metroui5_row %} {% metroui5_cell 8 %} {% metroui5_card "Recent Activity" %}
<div class="activity-list">
	<div class="activity-item">
		<span class="time">10:30 AM</span>
		<span class="action">New user registered</span>
	</div>
	<div class="activity-item">
		<span class="time">10:15 AM</span>
		<span class="action">Order #1234 completed</span>
	</div>
</div>
{% endmetroui5_card %} {% endmetroui5_cell %} {% metroui5_cell 4 %} {%
metroui5_card "Quick Actions" %} {% metroui5_button "Add User"
button_type="primary" %} {% metroui5_button "Create Order"
button_type="secondary" %} {% metroui5_button "View Reports"
button_type="success" %} {% endmetroui5_card %} {% endmetroui5_cell %} {%
endmetroui5_row %} {% endmetroui5_container %}
```

**Result:** A complete admin dashboard with stats, activity feed, and quick actions.

### User Profile Page

**Code:**

```html
{% load metroui5 %} {% metroui5_container %} {% metroui5_row %} {% metroui5_cell
3 %} {% metroui5_card "Profile Picture" %} {% metroui5_avatar
user.profile_picture size="large" %}
<h3>{{ user.get_full_name }}</h3>
<p>{{ user.email }}</p>
{% endmetroui5_card %} {% endmetroui5_cell %} {% metroui5_cell 9 %} {%
metroui5_tabs profile_tabs %} {% endmetroui5_cell %} {% endmetroui5_row %} {%
endmetroui5_container %}
```

**Python Context:**

```python
profile_tabs = [
    {'title': 'Personal Info', 'content': render_form(personal_form)},
    {'title': 'Security', 'content': render_form(security_form)},
    {'title': 'Preferences', 'content': render_form(preferences_form)},
]
```

**Result:** A user profile page with avatar, personal information, and tabbed settings.

### E-commerce Product List

**Code:**

```html
{% load metroui5 %} {% metroui5_container %}
<!-- Filters -->
{% metroui5_row %} {% metroui5_cell 12 %} {% metroui5_card "Filters" %}
<div class="filter-group">
	<label>Category:</label>
	{% metroui5_dropdown categories "All Categories" %}
</div>

<div class="filter-group">
	<label>Price Range:</label>
	{% metroui5_input "range" placeholder="Min price" %} {% metroui5_input "range"
	placeholder="Max price" %}
</div>

{% metroui5_button "Apply Filters" button_type="primary" %} {% endmetroui5_card
%} {% endmetroui5_cell %} {% endmetroui5_row %}

<!-- Products Grid -->
{% metroui5_row %} {% for product in products %} {% metroui5_cell 4 %} {%
metroui5_card product.name %}
<img src="{{ product.image.url }}" alt="{{ product.name }}" />
<p class="price">${{ product.price }}</p>
<p>{{ product.description|truncatewords:20 }}</p>

<div class="product-actions">
	{% metroui5_button "Add to Cart" button_type="primary" %} {% metroui5_button
	"View Details" button_type="secondary" %}
</div>
{% endmetroui5_card %} {% endmetroui5_cell %} {% endfor %} {% endmetroui5_row %}

<!-- Pagination -->
{% metroui5_row %} {% metroui5_cell 12 %} {% metroui5_pagination page_obj.number
page_obj.paginator.num_pages %} {% endmetroui5_cell %} {% endmetroui5_row %} {%
endmetroui5_container %}
```

**Result:** A complete e-commerce product listing page with filters, product grid, and pagination.

### Blog Post Layout

**Code:**

```html
{% load metroui5 %} {% metroui5_container %}
<!-- Article Header -->
{% metroui5_row %} {% metroui5_cell 12 %}
<h1>{{ post.title }}</h1>
<div class="post-meta">
	<span class="author">By {{ post.author }}</span>
	<span class="date">{{ post.published_date|date:"F j, Y" }}</span>
	<span class="category">{{ post.category }}</span>
</div>
{% endmetroui5_cell %} {% endmetroui5_row %}

<!-- Article Content -->
{% metroui5_row %} {% metroui5_cell 8 %}
<article class="post-content">{{ post.content|safe }}</article>

<!-- Tags -->
<div class="post-tags">
	{% for tag in post.tags.all %} {% metroui5_badge tag.name
	badge_type="secondary" %} {% endfor %}
</div>

<!-- Comments -->
{% metroui5_card "Comments" %} {% for comment in post.comments.all %}
<div class="comment">
	<strong>{{ comment.author }}</strong>
	<small>{{ comment.created_date|date:"M j, Y" }}</small>
	<p>{{ comment.content }}</p>
</div>
{% endfor %}

<!-- Comment Form -->
{% metroui5_form comment_form %} {% endmetroui5_card %} {% endmetroui5_cell %}
{% metroui5_cell 4 %}
<!-- Sidebar -->
{% metroui5_card "About Author" %} {% metroui5_avatar
post.author.profile_picture %}
<h4>{{ post.author.get_full_name }}</h4>
<p>{{ post.author.bio }}</p>
{% endmetroui5_card %} {% metroui5_card "Related Posts" %} {% for related_post
in related_posts %}
<div class="related-post">
	<h5>
		<a href="{{ related_post.get_absolute_url }}">{{ related_post.title }}</a>
	</h5>
	<small>{{ related_post.published_date|date:"M j, Y" }}</small>
</div>
{% endfor %} {% endmetroui5_card %} {% endmetroui5_cell %} {% endmetroui5_row %}
{% endmetroui5_container %}
```

**Result:** A complete blog post layout with article content, comments, author information, and related posts.

---

_These examples demonstrate the flexibility and power of Django MetroUI5. For more advanced usage patterns, check the [API Reference](API-Reference) and [Components Guide](Components-Guide)._
