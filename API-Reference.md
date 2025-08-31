# API Reference

This document provides a comprehensive reference for all the functions, classes, and utilities available in Django MetroUI5.

## Table of Contents

- [Core Functions](#core-functions)
- [Component Functions](#component-functions)
- [Form Functions](#form-functions)
- [Renderer Classes](#renderer-classes)
- [CSS Utilities](#css-utilities)
- [HTML Utilities](#html-utilities)
- [Template Tags](#template-tags)
- [Configuration](#configuration)

## Core Functions

### `get_metroui5_setting(name, default=None)`

Gets a MetroUI5 setting value.

**Parameters:**

- `name` (str): Setting name to retrieve
- `default`: Default value if setting not found

**Returns:**

- Setting value from Django settings, defaults, or provided default

**Example:**

```python
from metroui5.core import get_metroui5_setting

css_url = get_metroui5_setting('css_url')
theme = get_metroui5_setting('theme', 'default')
```

### `css_url()`

Returns the full URL to the MetroUI CSS file.

**Returns:**

- Dictionary with CSS file configuration

**Example:**

```python
from metroui5.core import css_url

css_config = css_url()
# Returns: {'url': 'metroui5/css/metro.all.css', 'integrity': None, 'crossorigin': None}
```

### `javascript_url()`

Returns the full URL to the MetroUI JavaScript file.

**Returns:**

- Dictionary with JavaScript file configuration

**Example:**

```python
from metroui5.core import javascript_url

js_config = javascript_url()
# Returns: {'url': 'metroui5/js/metro.all.js', 'integrity': None, 'crossorigin': None}
```

### `icons_css_url()`

Returns the full URL to the MetroUI icons CSS file.

**Returns:**

- Dictionary with icons CSS file configuration

**Example:**

```python
from metroui5.core import icons_css_url

icons_config = icons_css_url()
# Returns: {'url': 'metroui5/icons/icons.css', 'integrity': None, 'crossorigin': None}
```

### `theme_url()`

Returns the full URL to the MetroUI theme CSS file.

**Returns:**

- Dictionary with theme CSS file configuration

**Example:**

```python
from metroui5.core import theme_url

theme_config = theme_url()
# Returns: Theme configuration or None if not set
```

### `get_renderer(renderers, **kwargs)`

Gets renderer by name or uses default value.

**Parameters:**

- `renderers` (dict): Dictionary of available renderers
- `**kwargs`: Additional keyword arguments

**Returns:**

- Renderer class instance

**Example:**

```python
from metroui5.core import get_renderer

renderer = get_renderer(renderers, layout='horizontal')
```

### `get_formset_renderer(**kwargs)`

Gets renderer for formsets.

**Parameters:**

- `**kwargs`: Additional keyword arguments

**Returns:**

- Formset renderer instance

**Example:**

```python
from metroui5.core import get_formset_renderer

renderer = get_formset_renderer(layout='horizontal')
```

### `get_form_renderer(**kwargs)`

Gets renderer for forms.

**Parameters:**

- `**kwargs`: Additional keyword arguments

**Returns:**

- Form renderer instance

**Example:**

```python
from metroui5.core import get_form_renderer

renderer = get_form_renderer(layout='horizontal')
```

### `get_field_renderer(**kwargs)`

Gets renderer for form fields.

**Parameters:**

- `**kwargs`: Additional keyword arguments

**Returns:**

- Field renderer instance

**Example:**

```python
from metroui5.core import get_field_renderer

renderer = get_field_renderer(layout='horizontal')
```

## Component Functions

### `render_alert(content, alert_type="info", dismissible=False, **attrs)`

Renders MetroUI alert component.

**Parameters:**

- `content` (str): Alert content
- `alert_type` (str): Alert type (info, success, warning, danger, error)
- `dismissible` (bool): Whether alert can be dismissed
- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for alert component

**Example:**

```python
from metroui5.components import render_alert

alert_html = render_alert("Operation completed successfully!", "success", True)
```

### `render_button(content, button_type="default", size=None, outline=False, **attrs)`

Renders MetroUI button component.

**Parameters:**

- `content` (str): Button text
- `button_type` (str): Button type (default, primary, secondary, success, danger, warning, info)
- `size` (str): Button size (sm, lg)
- `outline` (bool): Outline style
- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for button component

**Example:**

```python
from metroui5.components import render_button

button_html = render_button("Save", "primary", "lg", True)
```

### `render_tile(title, content=None, size="medium", color="blue", icon=None, **attrs)`

Renders MetroUI tile component.

**Parameters:**

- `title` (str): Tile title
- `content` (str): Additional content
- `size` (str): Tile size (small, medium, large, wide, tall)
- `color` (str): Tile color
- `icon` (str): MetroUI icon
- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for tile component

**Example:**

```python
from metroui5.components import render_tile

tile_html = render_tile("Users", "1,234 active users", "large", "green", "users")
```

### `render_card(header=None, content=None, footer=None, **attrs)`

Renders MetroUI card component.

**Parameters:**

- `header` (str): Card header
- `content` (str): Card content
- `footer` (str): Card footer
- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for card component

**Example:**

```python
from metroui5.components import render_card

card_html = render_card("Card Title", "Card content here", "Card footer")
```

### `render_progress(value, max_value=100, color="blue", size="default", **attrs)`

Renders MetroUI progress bar component.

**Parameters:**

- `value` (int): Current value
- `max_value` (int): Maximum value
- `color` (str): Progress bar color
- `size` (str): Size (mini, small, large)
- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for progress bar component

**Example:**

```python
from metroui5.components import render_progress

progress_html = render_progress(75, 100, "green", "large")
```

### `render_accordion(items, **attrs)`

Renders MetroUI accordion component.

**Parameters:**

- `items` (list): List of dictionaries with 'title' and 'content' keys
- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for accordion component

**Example:**

```python
from metroui5.components import render_accordion

items = [
    {'title': 'Section 1', 'content': 'Content for section 1'},
    {'title': 'Section 2', 'content': 'Content for section 2'}
]
accordion_html = render_accordion(items)
```

### `render_calendar(**attrs)`

Renders MetroUI calendar component.

**Parameters:**

- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for calendar component

**Example:**

```python
from metroui5.components import render_calendar

calendar_html = render_calendar()
```

### `render_dialog(title, content, **attrs)`

Renders MetroUI dialog component.

**Parameters:**

- `title` (str): Dialog title
- `content` (str): Dialog content
- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for dialog component

**Example:**

```python
from metroui5.components import render_dialog

dialog_html = render_dialog("Confirm", "Are you sure you want to continue?")
```

### `render_dropdown(items, button_text="Dropdown", **attrs)`

Renders MetroUI dropdown component.

**Parameters:**

- `items` (list): List of dropdown items
- `button_text` (str): Button text
- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for dropdown component

**Example:**

```python
from metroui5.components import render_dropdown

items = [
    {'text': 'Option 1', 'url': '#'},
    {'text': 'Option 2', 'url': '#'}
]
dropdown_html = render_dropdown(items, "Select Option")
```

### `render_input(input_type="text", placeholder="", **attrs)`

Renders MetroUI input component.

**Parameters:**

- `input_type` (str): Input field type
- `placeholder` (str): Placeholder text
- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for input component

**Example:**

```python
from metroui5.components import render_input

input_html = render_input("email", "Enter your email")
```

### `render_list(items, list_type="ul", **attrs)`

Renders MetroUI list component.

**Parameters:**

- `items` (list): List of items
- `list_type` (str): List type (ul, ol)
- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for list component

**Example:**

```python
from metroui5.components import render_list

items = ['Item 1', 'Item 2', 'Item 3']
list_html = render_list(items, "ol")
```

### `render_menu(items, **attrs)`

Renders MetroUI menu component.

**Parameters:**

- `items` (list): List of menu items
- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for menu component

**Example:**

```python
from metroui5.components import render_menu

items = [
    {'text': 'Home', 'url': '/'},
    {'text': 'About', 'url': '/about'}
]
menu_html = render_menu(items)
```

### `render_navigation(items, **attrs)`

Renders MetroUI navigation component.

**Parameters:**

- `items` (list): List of navigation items
- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for navigation component

**Example:**

```python
from metroui5.components import render_navigation

items = [
    {'text': 'Home', 'url': '/'},
    {'text': 'About', 'url': '/about'}
]
nav_html = render_navigation(items)
```

### `render_panel(title=None, content=None, **attrs)`

Renders MetroUI panel component.

**Parameters:**

- `title` (str): Panel title
- `content` (str): Panel content
- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for panel component

**Example:**

```python
from metroui5.components import render_panel

panel_html = render_panel("Panel Title", "Panel content here")
```

### `render_sidebar(items, **attrs)`

Renders MetroUI sidebar component.

**Parameters:**

- `items` (list): List of sidebar items
- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for sidebar component

**Example:**

```python
from metroui5.components import render_sidebar

items = [
    {'text': 'Dashboard', 'url': '/dashboard'},
    {'text': 'Settings', 'url': '/settings'}
]
sidebar_html = render_sidebar(items)
```

### `render_table(headers, rows, **attrs)`

Renders MetroUI table component.

**Parameters:**

- `headers` (list): List of table headers
- `rows` (list): List of rows (each row is a list of cells)
- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for table component

**Example:**

```python
from metroui5.components import render_table

headers = ['Name', 'Email', 'Role']
rows = [
    ['John Doe', 'john@example.com', 'Admin'],
    ['Jane Smith', 'jane@example.com', 'User']
]
table_html = render_table(headers, rows)
```

### `render_tabs(tabs, **attrs)`

Renders MetroUI tabs component.

**Parameters:**

- `tabs` (list): List of dictionaries with 'title' and 'content' keys
- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for tabs component

**Example:**

```python
from metroui5.components import render_tabs

tabs = [
    {'title': 'Tab 1', 'content': 'Content for tab 1'},
    {'title': 'Tab 2', 'content': 'Content for tab 2'}
]
tabs_html = render_tabs(tabs)
```

### `render_toolbar(items, **attrs)`

Renders MetroUI toolbar component.

**Parameters:**

- `items` (list): List of toolbar items
- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for toolbar component

**Example:**

```python
from metroui5.components import render_toolbar

items = [
    {'type': 'button', 'text': 'Save', 'button_attrs': {'button_type': 'primary'}},
    {'text': 'Cancel', 'url': '#'}
]
toolbar_html = render_toolbar(items)
```

### `render_modal(title, content, **attrs)`

Renders MetroUI modal component.

**Parameters:**

- `title` (str): Modal title
- `content` (str): Modal content
- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for modal component

**Example:**

```python
from metroui5.components import render_modal

modal_html = render_modal("Confirm Action", "Are you sure?")
```

### `render_breadcrumb(items, **attrs)`

Renders MetroUI breadcrumb component.

**Parameters:**

- `items` (list): List of breadcrumb items
- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for breadcrumb component

**Example:**

```python
from metroui5.components import render_breadcrumb

items = [
    {'text': 'Home', 'url': '/'},
    {'text': 'Users', 'url': '/users'},
    {'text': 'John Doe', 'url': '#'}
]
breadcrumb_html = render_breadcrumb(items)
```

### `render_pagination(current_page, total_pages, **attrs)`

Renders MetroUI pagination component.

**Parameters:**

- `current_page` (int): Current page
- `total_pages` (int): Total number of pages
- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for pagination component

**Example:**

```python
from metroui5.components import render_pagination

pagination_html = render_pagination(3, 10)
```

### `render_badge(content, badge_type="default", **attrs)`

Renders MetroUI badge component.

**Parameters:**

- `content` (str): Badge content
- `badge_type` (str): Badge type (default, primary, secondary, success, danger, warning, info)
- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for badge component

**Example:**

```python
from metroui5.components import render_badge

badge_html = render_badge("New", "success")
```

### `render_avatar(image_url, size="medium", **attrs)`

Renders MetroUI avatar component.

**Parameters:**

- `image_url` (str): Image URL
- `size` (str): Avatar size (mini, small, medium, large)
- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for avatar component

**Example:**

```python
from metroui5.components import render_avatar

avatar_html = render_avatar("/static/images/user.jpg", "large")
```

### `render_rating(value, max_value=5, **attrs)`

Renders MetroUI rating component.

**Parameters:**

- `value` (int): Current rating
- `max_value` (int): Maximum rating
- `**attrs`: Additional HTML attributes

**Returns:**

- HTML string for rating component

**Example:**

```python
from metroui5.components import render_rating

rating_html = render_rating(4, 5)
```

## Form Functions

### `render_formset(formset, **kwargs)`

Renders formset in MetroUI markup.

**Parameters:**

- `formset`: Django formset instance
- `**kwargs`: Additional keyword arguments

**Returns:**

- HTML string for formset

**Example:**

```python
from metroui5.forms import render_formset

formset_html = render_formset(formset, layout='horizontal')
```

### `render_formset_errors(formset, **kwargs)`

Renders formset errors in MetroUI markup.

**Parameters:**

- `formset`: Django formset instance
- `**kwargs`: Additional keyword arguments

**Returns:**

- HTML string for formset errors

**Example:**

```python
from metroui5.forms import render_formset_errors

errors_html = render_formset_errors(formset)
```

### `render_form(form, **kwargs)`

Renders form in MetroUI markup.

**Parameters:**

- `form`: Django form instance
- `**kwargs`: Additional keyword arguments

**Returns:**

- HTML string for form

**Example:**

```python
from metroui5.forms import render_form

form_html = render_form(form, layout='horizontal')
```

### `render_form_errors(form, *, type="all", **kwargs)`

Renders form errors in MetroUI markup.

**Parameters:**

- `form`: Django form instance
- `type` (str): Error type to render (all, non_field)
- `**kwargs`: Additional keyword arguments

**Returns:**

- HTML string for form errors

**Example:**

```python
from metroui5.forms import render_form_errors

errors_html = render_form_errors(form, type="non_field")
```

### `render_field(field, **kwargs)`

Renders form field in MetroUI markup.

**Parameters:**

- `field`: Django form field instance
- `**kwargs`: Additional keyword arguments

**Returns:**

- HTML string for form field

**Example:**

```python
from metroui5.forms import render_field

field_html = render_field(form['username'], layout='horizontal')
```

### `render_label(content, *, label_for=None, label_class="form-label", label_title="")`

Renders label with content.

**Parameters:**

- `content` (str): Label content
- `label_for` (str): ID of the form element this label is for
- `label_class` (str): CSS class for the label
- `label_title` (str): Title attribute for the label

**Returns:**

- HTML string for label

**Example:**

```python
from metroui5.forms import render_label

label_html = render_label("Username", label_for="id_username")
```

## Renderer Classes

### `BaseRenderer`

Base class for all MetroUI renderers.

**Attributes:**

- `form_or_field`: Form or field instance
- `kwargs`: Additional keyword arguments
- `layout`: Layout type (horizontal, vertical)
- `size`: Size setting
- `horizontal_label_class`: CSS class for horizontal labels
- `horizontal_field_class`: CSS class for horizontal fields
- `horizontal_field_offset_class`: CSS class for horizontal field offsets
- `wrapper_class`: CSS class for field wrapper
- `inline_wrapper_class`: CSS class for inline wrapper
- `set_placeholder`: Whether to set placeholder
- `required_css_class`: CSS class for required fields
- `error_css_class`: CSS class for error fields
- `success_css_class`: CSS class for success fields

**Methods:**

- `get_widget_attrs(widget)`: Gets widget attributes with MetroUI classes
- `get_field_classes(field)`: Gets CSS classes for form field
- `render_errors(errors)`: Renders field errors
- `render_help_text(help_text)`: Renders help text for field

### `FieldRenderer`

Renderer for individual form fields.

**Inherits from:** `BaseRenderer`

**Methods:**

- `render()`: Renders form field in MetroUI markup
- `render_label()`: Renders field label
- `render_widget()`: Renders field widget

### `FormRenderer`

Renderer for forms.

**Inherits from:** `BaseRenderer`

**Methods:**

- `render()`: Renders form in MetroUI markup
- `render_non_field_errors()`: Renders form errors (not related to fields)
- `render_hidden_fields()`: Renders hidden form fields
- `render_visible_fields()`: Renders visible form fields
- `render_errors(type="all")`: Renders form errors

### `FormsetRenderer`

Renderer for formsets.

**Inherits from:** `BaseRenderer`

**Methods:**

- `render()`: Renders formset in MetroUI markup
- `render_formset_errors()`: Renders formset errors
- `render_management_form()`: Renders formset management form
- `render_errors()`: Renders formset errors

## CSS Utilities

### `_css_class_list(classes)`

Converts CSS classes to a list.

**Parameters:**

- `classes`: CSS classes as string, list, or tuple

**Returns:**

- List of CSS classes

**Example:**

```python
from metroui5.css import _css_class_list

classes = _css_class_list("btn btn-primary btn-lg")
# Returns: ['btn', 'btn-primary', 'btn-lg']
```

### `merge_css_classes(*args)`

Merges CSS classes, removing duplicates and empty values.

**Parameters:**

- `*args`: CSS classes as strings, lists, or tuples

**Returns:**

- String with merged CSS classes

**Example:**

```python
from metroui5.css import merge_css_classes

merged = merge_css_classes("btn", "btn-primary", ["btn-lg", "btn-block"])
# Returns: "btn btn-primary btn-lg btn-block"
```

### `add_css_class(classes, new_class)`

Adds a new CSS class to existing ones.

**Parameters:**

- `classes`: Existing CSS classes
- `new_class`: New CSS class to add

**Returns:**

- String with updated CSS classes

**Example:**

```python
from metroui5.css import add_css_class

updated = add_css_class("btn btn-primary", "btn-lg")
# Returns: "btn btn-primary btn-lg"
```

### `remove_css_class(classes, class_to_remove)`

Removes CSS class from existing ones.

**Parameters:**

- `classes`: Existing CSS classes
- `class_to_remove`: CSS class to remove

**Returns:**

- String with updated CSS classes

**Example:**

```python
from metroui5.css import remove_css_class

updated = remove_css_class("btn btn-primary btn-lg", "btn-lg")
# Returns: "btn btn-primary"
```

## HTML Utilities

### `render_tag(tag, attrs=None, content=None, close=True)`

Renders HTML tag with attributes and content.

**Parameters:**

- `tag` (str): HTML tag name
- `attrs` (dict): Dictionary of attributes
- `content`: Tag content
- `close` (bool): Whether to close the tag

**Returns:**

- HTML string

**Example:**

```python
from metroui5.html import render_tag

div_html = render_tag("div", {"class": "container"}, "Hello World")
# Returns: '<div class="container">Hello World</div>'
```

### `render_link_tag(url, **attrs)`

Renders link tag for CSS file.

**Parameters:**

- `url` (str): CSS file URL
- `**attrs`: Additional attributes

**Returns:**

- HTML string for link tag

**Example:**

```python
from metroui5.html import render_link_tag

link_html = render_link_tag("/static/css/style.css")
# Returns: '<link rel="stylesheet" href="/static/css/style.css" type="text/css" />'
```

### `render_script_tag(url, **attrs)`

Renders script tag for JavaScript file.

**Parameters:**

- `url` (str): JavaScript file URL
- `**attrs`: Additional attributes

**Returns:**

- HTML string for script tag

**Example:**

```python
from metroui5.html import render_script_tag

script_html = render_script_tag("/static/js/app.js")
# Returns: '<script src="/static/js/app.js" type="text/javascript"></script>'
```

## Template Tags

### Core Template Tags

- `{% metroui5_setting value %}`: Returns MetroUI5 setting value
- `{% metroui5_css_url %}`: Returns URL for MetroUI CSS file
- `{% metroui5_javascript_url %}`: Returns URL for MetroUI JavaScript file
- `{% metroui5_icons_css_url %}`: Returns URL for MetroUI icons CSS file
- `{% metroui5_css %}`: Includes MetroUI CSS file
- `{% metroui5_javascript %}`: Includes MetroUI JavaScript file
- `{% metroui5_icons_css %}`: Includes MetroUI icons CSS file

### Form Template Tags

- `{% metroui5_form form %}`: Renders form with MetroUI styling
- `{% metroui5_field field %}`: Renders form field with MetroUI styling
- `{% metroui5_form_errors form %}`: Renders form errors in MetroUI style
- `{% metroui5_formset formset %}`: Renders formset with MetroUI styling

### Component Template Tags

- `{% metroui5_button content %}`: Renders MetroUI button
- `{% metroui5_tile title %}`: Renders MetroUI tile
- `{% metroui5_card %}`: Renders MetroUI card
- `{% metroui5_progress value %}`: Renders MetroUI progress bar
- `{% metroui5_alert content %}`: Renders MetroUI alert
- `{% metroui5_messages %}`: Renders Django messages in MetroUI style

### Advanced Component Template Tags

- `{% metroui5_accordion items %}`: Renders MetroUI accordion
- `{% metroui5_calendar %}`: Renders MetroUI calendar
- `{% metroui5_dialog title content %}`: Renders MetroUI dialog
- `{% metroui5_dropdown items %}`: Renders MetroUI dropdown
- `{% metroui5_input input_type placeholder %}`: Renders MetroUI input
- `{% metroui5_list items %}`: Renders MetroUI list
- `{% metroui5_menu items %}`: Renders MetroUI menu
- `{% metroui5_navigation items %}`: Renders MetroUI navigation
- `{% metroui5_panel title content %}`: Renders MetroUI panel
- `{% metroui5_sidebar items %}`: Renders MetroUI sidebar
- `{% metroui5_table headers rows %}`: Renders MetroUI table
- `{% metroui5_tabs tabs %}`: Renders MetroUI tabs
- `{% metroui5_toolbar items %}`: Renders MetroUI toolbar
- `{% metroui5_modal title content %}`: Renders MetroUI modal
- `{% metroui5_breadcrumb items %}`: Renders MetroUI breadcrumb
- `{% metroui5_pagination current_page total_pages %}`: Renders MetroUI pagination
- `{% metroui5_badge content %}`: Renders MetroUI badge
- `{% metroui5_avatar image_url %}`: Renders MetroUI avatar
- `{% metroui5_rating value %}`: Renders MetroUI rating

### Utility Template Tags

- `{% metroui5_classes *args %}`: Combines CSS classes
- `{% metroui5_icon icon_name %}`: Renders MetroUI icon
- `{% metroui5_grid columns %}`: Renders MetroUI grid container
- `{% metroui5_row %}`: Renders MetroUI row
- `{% metroui5_cell size %}`: Renders MetroUI cell
- `{% metroui5_container %}`: Renders MetroUI container
- `{% metroui5_fluid_container %}`: Renders MetroUI fluid container
- `{% metroui5_app_bar %}`: Renders MetroUI app bar
- `{% metroui5_notify message %}`: Renders MetroUI notify
- `{% metroui5_hint text %}`: Renders MetroUI hint
- `{% metroui5_loading %}`: Renders MetroUI loading indicator
- `{% metroui5_spinner %}`: Renders MetroUI spinner
- `{% metroui5_stepper steps %}`: Renders MetroUI stepper
- `{% metroui5_tree items %}`: Renders MetroUI tree
- `{% metroui5_wizard steps %}`: Renders MetroUI wizard

### Filter

- `{{ message|metroui5_message_alert_type }}`: Returns alert type for Django message

## Configuration

### Django Settings

Configure MetroUI5 in your Django settings:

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
    'javascript_in_head': False,
    'wrapper_class': 'mb-3',
    'inline_wrapper_class': '',
    'horizontal_label_class': 'col-sm-2',
    'horizontal_field_class': 'col-sm-10',
    'horizontal_field_offset_class': 'offset-sm-2',
    'set_placeholder': True,
    'checkbox_layout': None,
    'checkbox_style': None,
    'required_css_class': 'required',
    'error_css_class': 'error',
    'success_css_class': 'success',
    'server_side_validation': True,
    'formset_renderers': {
        'default': 'metroui5.renderers.FormsetRenderer'
    },
    'form_renderers': {
        'default': 'metroui5.renderers.FormRenderer'
    },
    'field_renderers': {
        'default': 'metroui5.renderers.FieldRenderer'
    },
    'hyphenate_attribute_prefixes': ['data'],
    'tile_size_options': ['small', 'medium', 'large', 'wide', 'tall'],
    'tile_color_options': ['blue', 'green', 'red', 'yellow', 'orange', 'purple', 'pink', 'brown', 'gray'],
}
```

### Available Options

- **`css_url`**: CSS file configuration
- **`javascript_url`**: JavaScript file configuration
- **`icons_css_url`**: Icons CSS file configuration
- **`theme`**: Theme name
- **`javascript_in_head`**: Whether to include JavaScript in head
- **`wrapper_class`**: CSS class for field wrapper
- **`horizontal_label_class`**: CSS class for horizontal labels
- **`horizontal_field_class`**: CSS class for horizontal fields
- **`set_placeholder`**: Whether to set placeholder automatically
- **`required_css_class`**: CSS class for required fields
- **`error_css_class`**: CSS class for error fields
- **`success_css_class`**: CSS class for success fields
- **`server_side_validation`**: Whether to enable server-side validation
- **`formset_renderers`**: Available formset renderers
- **`form_renderers`**: Available form renderers
- **`field_renderers`**: Available field renderers
- **`tile_size_options`**: Available tile sizes
- **`tile_color_options`**: Available tile colors

---

_For more examples and advanced usage, see the [Components Guide](Components-Guide) and [Template Tags Reference](Template-Tags-Reference)._
