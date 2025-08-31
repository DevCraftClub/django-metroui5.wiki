# Troubleshooting Guide

This guide helps you resolve common issues when using Django MetroUI5. If you encounter a problem not covered here, please check the [GitHub Issues](https://github.com/DevCraftClub/django-metroui5/issues) page or create a new issue.

## Table of Contents

- [Installation Issues](#installation-issues)
- [Configuration Problems](#configuration-problems)
- [Template Issues](#template-issues)
- [Form Rendering Problems](#form-rendering-problems)
- [Static Files Issues](#static-files-issues)
- [JavaScript Errors](#javascript-errors)
- [CSS Styling Problems](#css-styling-problems)
- [Performance Issues](#performance-issues)
- [Common Error Messages](#common-error-messages)
- [Getting Help](#getting-help)

## Installation Issues

### Package Not Found

**Problem:** `pip install django-metroui5` fails with "Package not found"

**Solutions:**

1. **Check package name**: Ensure you're using the correct package name: `django-metroui5`
2. **Update pip**: `pip install --upgrade pip`
3. **Install from source**:
   ```bash
   git clone https://github.com/DevCraftClub/django-metroui5.git
   cd django-metroui5
   pip install -e .
   ```

### Version Compatibility

**Problem:** Installation fails due to version conflicts

**Solutions:**

1. **Check Django version**: Django MetroUI5 requires Django 5.2.5+
2. **Check Python version**: Requires Python 3.13+
3. **Create virtual environment**:
   ```bash
   python3.13 -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install django-metroui5
   ```

### Import Errors

**Problem:** `ModuleNotFoundError: No module named 'metroui5'`

**Solutions:**

1. **Check INSTALLED_APPS**: Ensure `'metroui5'` is in your `INSTALLED_APPS`
2. **Verify installation**: `pip list | grep django-metroui5`
3. **Restart Django**: Restart your Django development server

## Configuration Problems

### Settings Not Recognized

**Problem:** MetroUI5 settings are ignored

**Solutions:**

1. **Check settings location**: Ensure `METROUI5` is in the correct `settings.py`
2. **Verify syntax**: Check for proper Python dictionary syntax
3. **Clear cache**: Restart Django server and clear browser cache

### CSS/JS Not Loading

**Problem:** MetroUI styles and scripts not appearing

**Solutions:**

1. **Check template tags**: Ensure you've included the required template tags:
   ```html
   {% load metroui5 %} {% metroui5_css %} {% metroui5_javascript %}
   ```
2. **Verify static files**: Check that static files are properly configured
3. **Check settings**: Verify `METROUI5` configuration in settings

### Theme Not Applied

**Problem:** Custom theme not working

**Solutions:**

1. **Check theme setting**: Verify `'theme': 'your-theme'` in `METROUI5`
2. **Theme file exists**: Ensure theme CSS file exists in static directory
3. **Clear cache**: Clear browser cache and restart server

## Template Issues

### Template Tags Not Working

**Problem:** `{% metroui5_button %}` produces no output

**Solutions:**

1. **Load template tags**: Ensure `{% load metroui5 %}` is at the top of your template
2. **Check syntax**: Verify template tag syntax and parameters
3. **Template inheritance**: Ensure template extends properly

### Template Inheritance Problems

**Problem:** MetroUI5 styles not inherited in child templates

**Solutions:**

1. **Base template**: Ensure base template includes MetroUI5 CSS/JS
2. **Block tags**: Use proper Django template block tags
3. **Template structure**: Check template hierarchy

### Missing Components

**Problem:** Some MetroUI components don't render

**Solutions:**

1. **Check imports**: Verify all required components are imported
2. **Template context**: Ensure required data is passed to template
3. **Component availability**: Check if component is available in your MetroUI5 version

## Form Rendering Problems

### Forms Not Styled

**Problem:** Django forms appear without MetroUI styling

**Solutions:**

1. **Use template tags**: Use `{% metroui5_form form %}` instead of `{{ form.as_p }}`
2. **Check renderers**: Verify renderer configuration in settings
3. **Form fields**: Use `{% metroui5_field field %}` for individual fields

### Form Errors Not Displaying

**Problem:** Form validation errors don't show MetroUI styling

**Solutions:**

1. **Error rendering**: Use `{% metroui5_form_errors form %}` for errors
2. **Error CSS classes**: Check `error_css_class` setting
3. **Field errors**: Ensure individual field errors are rendered

### Form Layout Issues

**Problem:** Horizontal layout not working properly

**Solutions:**

1. **Layout parameter**: Pass `layout='horizontal'` to form renderer
2. **CSS classes**: Verify `horizontal_label_class` and `horizontal_field_class` settings
3. **Grid system**: Ensure proper CSS grid classes are applied

## Static Files Issues

### CSS/JS Files Not Found

**Problem:** 404 errors for MetroUI5 static files

**Solutions:**

1. **Static files configuration**: Check `STATIC_URL` and `STATIC_ROOT` in settings
2. **Collect static**: Run `python manage.py collectstatic`
3. **Development server**: Ensure `DEBUG=True` for development
4. **File paths**: Verify static files are in correct directories

### Static Files in Production

**Problem:** Static files not served in production

**Solutions:**

1. **Web server configuration**: Configure nginx/Apache to serve static files
2. **Collect static**: Run `python manage.py collectstatic --noinput`
3. **CDN**: Consider using a CDN for static files
4. **Whitenoise**: Use Django Whitenoise for static file serving

### File Permissions

**Problem:** Permission denied errors for static files

**Solutions:**

1. **File ownership**: Ensure web server has read access to static files
2. **Directory permissions**: Check directory permissions (755 for directories, 644 for files)
3. **SELinux**: If using SELinux, check context and permissions

## JavaScript Errors

### MetroUI Not Initializing

**Problem:** MetroUI JavaScript components not working

**Solutions:**

1. **Script loading**: Ensure `{% metroui5_javascript %}` is included
2. **Script order**: Place JavaScript tags before closing `</body>` tag
3. **jQuery dependency**: Check if MetroUI requires jQuery
4. **Console errors**: Check browser console for JavaScript errors

### Component Initialization

**Problem:** Specific MetroUI components not working

**Solutions:**

1. **Data attributes**: Ensure proper `data-role` attributes are set
2. **Component availability**: Verify component is available in MetroUI version
3. **Initialization timing**: Ensure DOM is ready before initialization
4. **Conflicts**: Check for JavaScript conflicts with other libraries

### AJAX Issues

**Problem:** MetroUI components not working with AJAX-loaded content

**Solutions:**

1. **Re-initialization**: Re-initialize MetroUI components after AJAX
2. **Event delegation**: Use event delegation for dynamic content
3. **Component refresh**: Call MetroUI refresh methods after content updates

## CSS Styling Problems

### Styles Not Applied

**Problem:** MetroUI CSS styles not affecting elements

**Solutions:**

1. **CSS loading**: Verify `{% metroui5_css %}` is included
2. **CSS specificity**: Check for CSS specificity conflicts
3. **Custom CSS**: Ensure custom CSS doesn't override MetroUI styles
4. **Browser cache**: Clear browser cache

### Responsive Issues

**Problem:** MetroUI components not responsive

**Solutions:**

1. **Viewport meta**: Ensure proper viewport meta tag
2. **CSS media queries**: Check MetroUI responsive CSS
3. **Grid system**: Use MetroUI grid classes properly
4. **Testing**: Test on various screen sizes

### Theme Customization

**Problem:** Custom theme not working as expected

**Solutions:**

1. **CSS variables**: Use MetroUI CSS custom properties
2. **Theme inheritance**: Extend base MetroUI theme
3. **CSS specificity**: Ensure custom CSS has proper specificity
4. **File structure**: Follow MetroUI theme structure

## Performance Issues

### Slow Page Loading

**Problem:** Pages load slowly with MetroUI5

**Solutions:**

1. **Minified files**: Use minified CSS/JS files
2. **CDN**: Use CDN for MetroUI files
3. **Lazy loading**: Implement lazy loading for components
4. **Bundle optimization**: Optimize CSS/JS bundles

### Large Bundle Size

**Problem:** MetroUI5 adds significant size to pages

**Solutions:**

1. **Selective loading**: Load only required components
2. **Tree shaking**: Remove unused CSS/JS
3. **Compression**: Enable gzip/brotli compression
4. **Critical CSS**: Inline critical CSS

### Memory Issues

**Problem:** High memory usage with MetroUI5

**Solutions:**

1. **Component cleanup**: Properly destroy unused components
2. **Event listeners**: Remove event listeners when components are destroyed
3. **Memory leaks**: Check for JavaScript memory leaks
4. **Resource monitoring**: Monitor browser memory usage

## Common Error Messages

### "metroui5 is not a valid tag library"

**Cause:** Template tags not properly loaded or installed

**Solution:**

```html
{% load metroui5 %}
```

### "No module named 'metroui5'"

**Cause:** Package not installed or not in INSTALLED_APPS

**Solution:**

```bash
pip install django-metroui5
```

And add to `INSTALLED_APPS`:

```python
INSTALLED_APPS = [
    # ... other apps
    'metroui5',
]
```

### "Static files not found"

**Cause:** Static files not collected or misconfigured

**Solution:**

```bash
python manage.py collectstatic
```

### "Template does not exist"

**Cause:** MetroUI5 templates not found

**Solution:**
Check that `metroui5` is in `INSTALLED_APPS` and templates are properly configured.

### "CSS class not found"

**Cause:** MetroUI CSS not loaded or class name incorrect

**Solution:**
Ensure `{% metroui5_css %}` is included and check class names in MetroUI documentation.

## Getting Help

### Before Asking for Help

1. **Check this guide**: Review relevant sections
2. **Search issues**: Check [GitHub Issues](https://github.com/DevCraftClub/django-metroui5/issues)
3. **Read documentation**: Review [Installation Guide](Installation-Guide) and [API Reference](API-Reference)
4. **Test minimal case**: Create minimal reproduction case

### Creating a Good Issue Report

When creating an issue, include:

1. **Environment details**:

   - Django version
   - Python version
   - MetroUI5 version
   - Operating system

2. **Error details**:

   - Full error message
   - Stack trace
   - Browser console errors

3. **Reproduction steps**:

   - Step-by-step instructions
   - Minimal code example
   - Expected vs actual behavior

4. **Additional context**:
   - Relevant code snippets
   - Configuration files
   - Screenshots if applicable

### Community Resources

- **GitHub Issues**: [Report bugs and request features](https://github.com/DevCraftClub/django-metroui5/issues)
- **Documentation**: [Complete API reference and guides](https://github.com/DevCraftClub/django-metroui5/wiki)
- **Examples**: [Working examples and demos](https://github.com/DevCraftClub/django-metroui5/tree/main/example)


---

_If you found this troubleshooting guide helpful, please consider contributing to the project or sharing your solutions with the community._
