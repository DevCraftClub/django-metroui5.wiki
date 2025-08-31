# MetroUI5 Examples Guide

Practical examples and real-world usage patterns for MetroUI5 components.

## Layout Examples

### Basic Grid Layout

```html
{% load metroui5 %}

<div class="container">
	<div class="row">
		<div class="cell-md-6">
			<h3>Left Column</h3>
			<p>This is the left column content.</p>
		</div>
		<div class="cell-md-6">
			<h3>Right Column</h3>
			<p>This is the right column content.</p>
		</div>
	</div>
</div>
```

### Responsive Grid Layout

```html
<div class="container">
	<div class="row">
		<div class="cell-12 cell-md-6 cell-lg-4">
			<h4>Column 1</h4>
			<p>Full width on mobile, half on tablet, third on desktop.</p>
		</div>
		<div class="cell-12 cell-md-6 cell-lg-4">
			<h4>Column 2</h4>
			<p>Full width on mobile, half on tablet, third on desktop.</p>
		</div>
		<div class="cell-12 cell-md-12 cell-lg-4">
			<h4>Column 3</h4>
			<p>Full width on mobile, full on tablet, third on desktop.</p>
		</div>
	</div>
</div>
```

## Component Examples

### Button Gallery

```html
<!-- Primary buttons -->
{% metroui5_button "Primary" button_type="primary" %} {% metroui5_button
"Success" button_type="success" %} {% metroui5_button "Warning"
button_type="warning" %} {% metroui5_button "Danger" button_type="danger" %}

<!-- Outline buttons -->
{% metroui5_button "Outline Primary" button_type="primary" outline=True %} {%
metroui5_button "Outline Success" button_type="success" outline=True %}

<!-- Button sizes -->
{% metroui5_button "Small" size="sm" %} {% metroui5_button "Default" %} {%
metroui5_button "Large" size="lg" %}

<!-- Buttons with icons -->
{% metroui5_button "Save" button_type="primary" icon="save" %} {%
metroui5_button "Download" button_type="success" icon="download"
icon_position="right" %}
```

### Alert Examples

```html
<!-- Info alert -->
{% metroui5_alert "Welcome to our application! This is an informational
message." alert_type="info" %}

<!-- Success alert -->
{% metroui5_alert "Your changes have been saved successfully!"
alert_type="success" dismissible=True %}

<!-- Warning alert -->
{% metroui5_alert "Please review your input before submitting."
alert_type="warning" icon="warning" %}

<!-- Error alert -->
{% metroui5_alert "An error occurred while processing your request. Please try
again." alert_type="danger" dismissible=True %}
```

### Card Gallery

```html
<!-- Basic card -->
{% metroui5_card %}
<div class="card-content">
	<h4>Simple Card</h4>
	<p>This is a basic card with content.</p>
</div>
{% endmetroui5_card %}

<!-- Card with header -->
{% metroui5_card title="User Profile" subtitle="Personal Information">
<div class="card-content">
	<p><strong>Name:</strong> John Doe</p>
	<p><strong>Email:</strong> john@example.com</p>
	<p><strong>Role:</strong> Administrator</p>
</div>
<div class="card-actions">
	{% metroui5_button "Edit" button_type="primary" size="sm" %} {%
	metroui5_button "Delete" button_type="danger" size="sm" %}
</div>
{% endmetroui5_card %}

<!-- Card with image -->
{% metroui5_card title="Product" image="https://example.com/product.jpg"
image_alt="Product image">
<div class="card-content">
	<h5>Premium Widget</h5>
	<p class="price">$99.99</p>
	<p>High-quality widget with amazing features.</p>
</div>
<div class="card-actions">
	{% metroui5_button "Add to Cart" button_type="success" %} {% metroui5_button
	"View Details" button_type="secondary" outline=True %}
</div>
{% endmetroui5_card %}
```

### Progress Indicators

```html
<!-- Basic progress -->
{% metroui5_progress 25 %}

<!-- Progress with color -->
{% metroui5_progress 50 color="blue" %}

<!-- Animated progress -->
{% metroui5_progress 75 color="green" striped=True animated=True %}

<!-- Large progress -->
{% metroui5_progress 90 color="orange" size="large" %}
```

### Tile Gallery

```html
<!-- Basic tiles -->
{% metroui5_tile "Dashboard" %}
<p>View your dashboard overview</p>
{% endmetroui5_tile %} {% metroui5_tile "Settings" icon="cog" %}
<p>Configure your application</p>
{% endmetroui5_tile %}

<!-- Colored tiles -->
{% metroui5_tile "Success" color="green" %}
<p>Operation completed</p>
{% endmetroui5_tile %} {% metroui5_tile "Warning" color="orange" %}
<p>Action required</p>
{% endmetroui5_tile %}

<!-- Interactive tiles -->
{% metroui5_tile "Click Me" data_role="hint" data_hint="Click to open settings"
%}
<p>Interactive tile with hint</p>
{% endmetroui5_tile %}
```

## Form Examples

### Basic Form

```html
<form method="post">
	{% csrf_token %}

	<div class="form-group">
		<label for="username">Username</label>
		{% metroui5_field form.username placeholder="Enter your username" %}
	</div>

	<div class="form-group">
		<label for="email">Email</label>
		{% metroui5_field form.email placeholder="Enter your email" %}
	</div>

	<div class="form-group">
		<label for="message">Message</label>
		{% metroui5_field form.message placeholder="Enter your message" %}
	</div>

	<div class="form-actions">
		{% metroui5_button "Submit" button_type="primary" type="submit" %} {%
		metroui5_button "Cancel" button_type="secondary" type="button" %}
	</div>
</form>
```

### Horizontal Form

```html
{% metroui5_form form layout="horizontal" %}
<div class="row">
	<div class="cell-md-3">
		<label>{{ form.username.label }}</label>
	</div>
	<div class="cell-md-9">{% metroui5_field form.username %}</div>
</div>

<div class="row">
	<div class="cell-md-3">
		<label>{{ form.email.label }}</label>
	</div>
	<div class="cell-md-9">{% metroui5_field form.email %}</div>
</div>

<div class="row">
	<div class="cell-md-3">
		<label>{{ form.password.label }}</label>
	</div>
	<div class="cell-md-9">{% metroui5_field form.password %}</div>
</div>

<div class="row">
	<div class="cell-md-9 cell-md-offset-3">
		{% metroui5_button "Register" button_type="primary" type="submit" %} {%
		metroui5_button "Cancel" button_type="secondary" type="button" %}
	</div>
</div>
{% endmetroui5_form %}
```

### Individual Fields

```html
<!-- Text input -->
{% metroui5_field form.name placeholder="Enter your full name" %}

<!-- Email input -->
{% metroui5_field form.email placeholder="Enter your email address" %}

<!-- Password input -->
{% metroui5_field form.password placeholder="Enter your password" %}

<!-- Textarea -->
{% metroui5_field form.description placeholder="Describe your project" %}

<!-- Select -->
{% metroui5_field form.category %}

<!-- Checkbox -->
{% metroui5_field form.agree_to_terms %}

<!-- Radio buttons -->
{% metroui5_field form.notification_preference %}
```

### Form with Errors

```html
{% if form.errors %} {% metroui5_form_errors form %} {% endif %}

<form method="post">
	{% csrf_token %}

	<div class="form-group">
		<label for="username">Username</label>
		{% metroui5_field form.username %} {% if form.username.errors %}
		<div class="error-message">
			{% for error in form.username.errors %}
			<p>{{ error }}</p>
			{% endfor %}
		</div>
		{% endif %}
	</div>

	<div class="form-group">
		<label for="email">Email</label>
		{% metroui5_field form.email %} {% if form.email.errors %}
		<div class="error-message">
			{% for error in form.email.errors %}
			<p>{{ error }}</p>
			{% endfor %}
		</div>
		{% endif %}
	</div>

	<div class="form-actions">
		{% metroui5_button "Submit" button_type="primary" type="submit" %}
	</div>
</form>
```

## Navigation Examples

### Basic Navigation

```html
<nav class="app-bar">
	<div class="app-bar-container">
		<div class="app-bar-start">
			<a href="/" class="app-bar-item">Logo</a>
		</div>
		<div class="app-bar-end">
			<a href="/dashboard" class="app-bar-item">Dashboard</a>
			<a href="/profile" class="app-bar-item">Profile</a>
			<a href="/settings" class="app-bar-item">Settings</a>
			<a href="/logout" class="app-bar-item">Logout</a>
		</div>
	</div>
</nav>
```

### Sidebar Navigation

```html
<div class="sidebar">
	<div class="sidebar-header">
		<h3>Menu</h3>
	</div>

	<ul class="sidebar-menu">
		<li class="sidebar-menu-item">
			<a href="/dashboard" class="sidebar-menu-link">
				<span class="sidebar-menu-icon">📊</span>
				Dashboard
			</a>
		</li>
		<li class="sidebar-menu-item">
			<a href="/users" class="sidebar-menu-link">
				<span class="sidebar-menu-icon">👥</span>
				Users
			</a>
		</li>
		<li class="sidebar-menu-item">
			<a href="/reports" class="sidebar-menu-link">
				<span class="sidebar-menu-icon">📈</span>
				Reports
			</a>
		</li>
	</ul>
</div>
```

### Breadcrumb Navigation

```html
{% metroui5_breadcrumb breadcrumb_items %}
```

**Python context:**

```python
breadcrumb_items = [
    {'text': 'Home', 'url': '/'},
    {'text': 'Products', 'url': '/products/'},
    {'text': 'Electronics', 'url': '/products/electronics/'},
    {'text': 'Smartphones', 'url': None}
]
```

## Interactive Examples

### Accordion

```html
{% metroui5_accordion accordion_items %}
```

**Python context:**

```python
accordion_items = [
    {
        'title': 'Getting Started',
        'content': '''
            <h4>Welcome to MetroUI5</h4>
            <p>This guide will help you get started with MetroUI5 components.</p>
            <ul>
                <li>Install the package</li>
                <li>Configure settings</li>
                <li>Use components</li>
            </ul>
        ''',
        'expanded': True
    },
    {
        'title': 'Components',
        'content': '''
            <h4>Available Components</h4>
            <p>MetroUI5 provides many components:</p>
            <ul>
                <li>Buttons and forms</li>
                <li>Cards and tiles</li>
                <li>Navigation elements</li>
            </ul>
        '''
    },
    {
        'title': 'Customization',
        'content': '''
            <h4>Customizing MetroUI5</h4>
            <p>Learn how to customize the look and feel.</p>
        '''
    }
]
```

### Tabs

```html
{% metroui5_tabs tabs_data %}
```

**Python context:**

```python
tabs_data = [
    {
        'title': 'Overview',
        'content': '''
            <h3>Project Overview</h3>
            <p>This is the main project overview tab.</p>
            <div class="stats-grid">
                <div class="stat-item">
                    <h4>Total Users</h4>
                    <p class="stat-number">1,234</p>
                </div>
                <div class="stat-item">
                    <h4>Active Projects</h4>
                    <p class="stat-number">56</p>
                </div>
            </div>
        ''',
        'active': True
    },
    {
        'title': 'Details',
        'content': '''
            <h3>Project Details</h3>
            <p>Detailed information about the project.</p>
            <table class="table">
                <tr><td>Start Date:</td><td>January 1, 2024</td></tr>
                <tr><td>Status:</td><td>Active</td></tr>
                <tr><td>Budget:</td><td>$50,000</td></tr>
            </table>
        '''
    },
    {
        'title': 'Settings',
        'content': '''
            <h3>Project Settings</h3>
            <p>Configure project settings and preferences.</p>
            <form>
                <div class="form-group">
                    <label>Project Name</label>
                    <input type="text" class="form-control" value="My Project">
                </div>
                <div class="form-group">
                    <label>Description</label>
                    <textarea class="form-control">Project description</textarea>
                </div>
            </form>
        '''
    }
]
```

### Modal Dialog

```html
<!-- Modal trigger -->
{% metroui5_button "Open Settings" button_type="primary" data_role="hint"
data_hint="Click to open settings modal" %}

<!-- Modal -->
<div class="dialog" data-role="dialog" id="settings-modal">
	<div class="dialog-title">Settings</div>
	<div class="dialog-content">
		<form>
			<div class="form-group">
				<label>Theme</label>
				<select class="form-control">
					<option>Light</option>
					<option>Dark</option>
					<option>Auto</option>
				</select>
			</div>
			<div class="form-group">
				<label>Language</label>
				<select class="form-control">
					<option>English</option>
					<option>Spanish</option>
					<option>French</option>
				</select>
			</div>
		</form>
	</div>
	<div class="dialog-actions">
		{% metroui5_button "Cancel" button_type="secondary" data_role="dialog-close"
		%} {% metroui5_button "Save" button_type="primary" %}
	</div>
</div>
```

### Dropdown Menu

```html
<div class="dropdown" data-role="dropdown">
	<button class="button dropdown-toggle">
		Actions <span class="dropdown-arrow"></span>
	</button>
	<ul class="dropdown-menu">
		<li><a href="#" class="dropdown-item">Edit</a></li>
		<li><a href="#" class="dropdown-item">Duplicate</a></li>
		<li class="dropdown-divider"></li>
		<li><a href="#" class="dropdown-item text-danger">Delete</a></li>
	</ul>
</div>
```

## Real-World Applications

### Dashboard Layout

```html
{% load metroui5 %}

<div class="container-fluid">
	<!-- Header -->
	<div class="row">
		<div class="cell-12">
			<h1>Dashboard</h1>
			<p>Welcome back, {{ user.get_full_name }}</p>
		</div>
	</div>

	<!-- Stats Cards -->
	<div class="row">
		<div class="cell-md-3">
			{% metroui5_card title="Total Users" subtitle="Active users">
			<div class="card-content">
				<h2 class="stat-number">{{ total_users }}</h2>
				<p class="stat-change positive">+12% from last month</p>
			</div>
			{% endmetroui5_card %}
		</div>

		<div class="cell-md-3">
			{% metroui5_card title="Revenue" subtitle="This month">
			<div class="card-content">
				<h2 class="stat-number">${{ revenue|floatformat:0 }}</h2>
				<p class="stat-change positive">+8% from last month</p>
			</div>
			{% endmetroui5_card %}
		</div>

		<div class="cell-md-3">
			{% metroui5_card title="Orders" subtitle="Pending">
			<div class="card-content">
				<h2 class="stat-number">{{ pending_orders }}</h2>
				<p class="stat-change negative">-3% from last month</p>
			</div>
			{% endmetroui5_card %}
		</div>

		<div class="cell-md-3">
			{% metroui5_card title="Conversion" subtitle="Rate">
			<div class="card-content">
				<h2 class="stat-number">{{ conversion_rate }}%</h2>
				<p class="stat-change positive">+2% from last month</p>
			</div>
			{% endmetroui5_card %}
		</div>
	</div>

	<!-- Charts and Tables -->
	<div class="row">
		<div class="cell-md-8">
			{% metroui5_card title="Sales Chart">
			<div class="card-content">
				<canvas id="salesChart" width="400" height="200"></canvas>
			</div>
			{% endmetroui5_card %}
		</div>

		<div class="cell-md-4">
			{% metroui5_card title="Recent Orders">
			<div class="card-content">
				<div class="order-list">
					{% for order in recent_orders %}
					<div class="order-item">
						<div class="order-info">
							<strong>#{{ order.id }}</strong>
							<span class="order-amount">${{ order.amount }}</span>
						</div>
						<div class="order-status">
							{% metroui5_badge order.status color=order.status_color %}
						</div>
					</div>
					{% endfor %}
				</div>
			</div>
			{% endmetroui5_card %}
		</div>
	</div>
</div>
```

### User Profile Page

```html
<div class="container">
	<div class="row">
		<!-- Profile Info -->
		<div class="cell-md-4">
			{% metroui5_card title="Profile Information">
			<div class="card-content text-center">
				{% metroui5_avatar user.avatar_url image=True size="large" %}
				<h3>{{ user.get_full_name }}</h3>
				<p class="text-muted">{{ user.email }}</p>
				<p class="text-muted">Member since {{ user.date_joined|date:"F Y" }}</p>

				<div class="profile-actions">
					{% metroui5_button "Edit Profile" button_type="primary" size="sm" %}
					{% metroui5_button "Change Password" button_type="secondary" size="sm"
					outline=True %}
				</div>
			</div>
			{% endmetroui5_card %}
		</div>

		<!-- Profile Details -->
		<div class="cell-md-8">
			{% metroui5_card title="Personal Details">
			<div class="card-content">
				<form method="post">
					{% csrf_token %}

					<div class="row">
						<div class="cell-md-6">
							<div class="form-group">
								<label>First Name</label>
								{% metroui5_field form.first_name %}
							</div>
						</div>
						<div class="cell-md-6">
							<div class="form-group">
								<label>Last Name</label>
								{% metroui5_field form.last_name %}
							</div>
						</div>
					</div>

					<div class="form-group">
						<label>Bio</label>
						{% metroui5_field form.bio placeholder="Tell us about yourself" %}
					</div>

					<div class="row">
						<div class="cell-md-6">
							<div class="form-group">
								<label>Phone</label>
								{% metroui5_field form.phone %}
							</div>
						</div>
						<div class="cell-md-6">
							<div class="form-group">
								<label>Location</label>
								{% metroui5_field form.location %}
							</div>
						</div>
					</div>

					<div class="form-actions">
						{% metroui5_button "Save Changes" button_type="primary"
						type="submit" %} {% metroui5_button "Cancel" button_type="secondary"
						type="button" %}
					</div>
				</form>
			</div>
			{% endmetroui5_card %}
		</div>
	</div>
</div>
```

### E-commerce Product List

```html
<div class="container">
	<!-- Filters -->
	<div class="row">
		<div class="cell-12">
			<div class="filters-panel">
				<div class="filter-group">
					<label>Category:</label>
					<select class="form-control">
						<option>All Categories</option>
						<option>Electronics</option>
						<option>Clothing</option>
						<option>Books</option>
					</select>
				</div>

				<div class="filter-group">
					<label>Price Range:</label>
					<select class="form-control">
						<option>All Prices</option>
						<option>$0 - $50</option>
						<option>$51 - $100</option>
						<option>$101+</option>
					</select>
				</div>

				<div class="filter-group">
					{% metroui5_button "Apply Filters" button_type="primary" size="sm" %}
					{% metroui5_button "Clear" button_type="secondary" size="sm"
					outline=True %}
				</div>
			</div>
		</div>
	</div>

	<!-- Products Grid -->
	<div class="row">
		{% for product in products %}
		<div class="cell-md-4 cell-lg-3">
			{% metroui5_card title=product.name image=product.image_url
			image_alt=product.name %}
			<div class="card-content">
				<p class="product-description">
					{{ product.description|truncatewords:20 }}
				</p>
				<div class="product-meta">
					<span class="product-rating">
						{% for i in "12345" %} {% if forloop.counter <= product.rating %} ⭐
						{% else %} ☆ {% endif %} {% endfor %} ({{ product.review_count }})
					</span>
				</div>
				<p class="product-price">${{ product.price }}</p>
			</div>
			<div class="card-actions">
				{% metroui5_button "Add to Cart" button_type="success" size="sm" %} {%
				metroui5_button "View Details" button_type="secondary" size="sm"
				outline=True %}
			</div>
			{% endmetroui5_card %}
		</div>
		{% endfor %}
	</div>

	<!-- Pagination -->
	<div class="row">
		<div class="cell-12 text-center">
			<div class="pagination">
				{% if products.has_previous %}
				<a
					href="?page={{ products.previous_page_number }}"
					class="pagination-item"
					>Previous</a
				>
				{% endif %} {% for num in products.paginator.page_range %} {% if
				products.number == num %}
				<span class="pagination-item active">{{ num }}</span>
				{% else %}
				<a href="?page={{ num }}" class="pagination-item">{{ num }}</a>
				{% endif %} {% endfor %} {% if products.has_next %}
				<a href="?page={{ products.next_page_number }}" class="pagination-item"
					>Next</a
				>
				{% endif %}
			</div>
		</div>
	</div>
</div>
```

### Blog Post Layout

```html
<div class="container">
	<div class="row">
		<!-- Main Content -->
		<div class="cell-md-8">
			<!-- Article Header -->
			<article class="blog-post">
				<header class="post-header">
					<h1 class="post-title">{{ post.title }}</h1>
					<div class="post-meta">
						<span class="post-author">By {{ post.author.get_full_name }}</span>
						<span class="post-date"
							>{{ post.published_date|date:"F j, Y" }}</span
						>
						<span class="post-category">{{ post.category.name }}</span>
					</div>
				</header>

				<!-- Featured Image -->
				{% if post.featured_image %}
				<div class="post-image">
					<img
						src="{{ post.featured_image.url }}"
						alt="{{ post.title }}"
						class="img-fluid"
					/>
				</div>
				{% endif %}

				<!-- Post Content -->
				<div class="post-content">{{ post.content|safe }}</div>

				<!-- Post Tags -->
				{% if post.tags.all %}
				<div class="post-tags">
					<strong>Tags:</strong>
					{% for tag in post.tags.all %} {% metroui5_badge tag.name
					color="secondary" %} {% endfor %}
				</div>
				{% endif %}

				<!-- Share Buttons -->
				<div class="post-share">
					<h4>Share this post:</h4>
					{% metroui5_button "Facebook" button_type="primary" size="sm" %} {%
					metroui5_button "Twitter" button_type="info" size="sm" %} {%
					metroui5_button "LinkedIn" button_type="secondary" size="sm" %}
				</div>
			</article>

			<!-- Comments Section -->
			<section class="comments-section">
				<h3>Comments ({{ post.comments.count }})</h3>

				{% for comment in post.comments.all %}
				<div class="comment">
					<div class="comment-header">
						<strong>{{ comment.author_name }}</strong>
						<span class="comment-date"
							>{{ comment.created_date|date:"M j, Y" }}</span
						>
					</div>
					<div class="comment-content">{{ comment.content }}</div>
				</div>
				{% endfor %}

				<!-- Comment Form -->
				<div class="comment-form">
					<h4>Leave a Comment</h4>
					<form method="post">
						{% csrf_token %}
						<div class="form-group">
							<label>Name</label>
							{% metroui5_field comment_form.author_name %}
						</div>
						<div class="form-group">
							<label>Email</label>
							{% metroui5_field comment_form.author_email %}
						</div>
						<div class="form-group">
							<label>Comment</label>
							{% metroui5_field comment_form.content %}
						</div>
						{% metroui5_button "Post Comment" button_type="primary"
						type="submit" %}
					</form>
				</div>
			</section>
		</div>

		<!-- Sidebar -->
		<div class="cell-md-4">
			<!-- Author Info -->
			{% metroui5_card title="About the Author">
			<div class="card-content">
				{% metroui5_avatar post.author.avatar_url image=True %}
				<h4>{{ post.author.get_full_name }}</h4>
				<p>{{ post.author.bio|truncatewords:30 }}</p>
				{% metroui5_button "View Profile" button_type="secondary" size="sm"
				outline=True %}
			</div>
			{% endmetroui5_card %}

			<!-- Related Posts -->
			{% metroui5_card title="Related Posts">
			<div class="card-content">
				{% for related_post in related_posts %}
				<div class="related-post">
					<h5>
						<a href="{{ related_post.get_absolute_url }}"
							>{{ related_post.title }}</a
						>
					</h5>
					<p class="text-muted">
						{{ related_post.published_date|date:"M j, Y" }}
					</p>
				</div>
				{% endfor %}
			</div>
			{% endmetroui5_card %}

			<!-- Newsletter Signup -->
			{% metroui5_card title="Stay Updated">
			<div class="card-content">
				<p>Subscribe to our newsletter for the latest posts and updates.</p>
				<form>
					<div class="form-group">
						{% metroui5_field newsletter_form.email placeholder="Enter your
						email" %}
					</div>
					{% metroui5_button "Subscribe" button_type="success" size="sm" %}
				</form>
			</div>
			{% endmetroui5_card %}
		</div>
	</div>
</div>
```

---

_These examples demonstrate real-world usage patterns and best practices for MetroUI5 components. Use them as a starting point and customize them to fit your specific needs._
