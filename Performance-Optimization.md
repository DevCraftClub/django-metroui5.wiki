# Performance Optimization

This guide covers various techniques to optimize the performance of Django MetroUI5 applications, from CSS/JS optimization to advanced caching strategies.

## Table of Contents

- [CSS Optimization](#css-optimization)
- [JavaScript Optimization](#javascript-optimization)
- [Asset Optimization](#asset-optimization)
- [Caching Strategies](#caching-strategies)
- [Lazy Loading](#lazy-loading)
- [Bundle Optimization](#bundle-optimization)
- [CDN Optimization](#cdn-optimization)
- [Monitoring and Metrics](#monitoring-and-metrics)
- [Best Practices](#best-practices)

## CSS Optimization

### Critical CSS Inlining

Inline critical CSS for above-the-fold content to improve First Contentful Paint (FCP):

```python
# settings.py

METROUI5 = {
    'critical_css': True,
    'critical_css_file': 'css/critical.css',
}
```

```html
<!-- In your base template -->
<style>
	{% include 'metroui5/critical.css' %}
</style>
```

### CSS Minification

Use minified CSS files in production:

```python
# settings.py

METROUI5 = {
    'minified': True,
    'css_url': {
        'url': 'metroui5/css/metro.all.min.css',
    },
}
```

### CSS Purging

Remove unused CSS classes:

```python
# settings.py

METROUI5 = {
    'purge_css': True,
    'purge_css_safelist': [
        'alert', 'btn', 'card', 'container', 'row', 'cell'
    ],
}
```

### CSS Loading Strategies

```python
# settings.py

METROUI5 = {
    'css_url': {
        'url': 'metroui5/css/metro.all.css',
        'media': 'print',  # Load asynchronously
        'onload': "this.media='all'",  # Switch to all media after load
    },
}
```

## JavaScript Optimization

### Deferred Loading

Defer non-critical JavaScript:

```python
# settings.py

METROUI5 = {
    'javascript_url': {
        'url': 'metroui5/js/metro.all.js',
        'defer': True,
    },
    'custom_javascript_files': [
        {
            'url': 'js/analytics.js',
            'async': True,  # Load analytics asynchronously
        },
    ],
}
```

### JavaScript Bundling

Bundle multiple JavaScript files:

```python
# settings.py

METROUI5 = {
    'bundle_js': True,
    'js_bundle_name': 'metro-bundle.js',
    'custom_javascript_files': [
        'js/utils.js',
        'js/components.js',
        'js/plugins.js',
    ],
}
```

### Code Splitting

Split JavaScript by functionality:

```python
# settings.py

METROUI5 = {
    'js_chunks': {
        'core': ['metroui5/js/metro.core.js'],
        'components': ['metroui5/js/metro.components.js'],
        'forms': ['metroui5/js/metro.forms.js'],
        'utils': ['metroui5/js/metro.utils.js'],
    },
}
```

## Asset Optimization

### Image Optimization

Optimize images used in MetroUI components:

```python
# settings.py

METROUI5 = {
    'image_optimization': {
        'webp': True,
        'responsive_images': True,
        'lazy_loading': True,
    },
}
```

### Font Optimization

Optimize web fonts:

```python
# settings.py

METROUI5 = {
    'font_optimization': {
        'display': 'swap',
        'preload': True,
        'subset': True,
    },
    'custom_css_files': [
        {
            'url': 'https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500&display=swap',
            'media': 'print',
            'onload': "this.media='all'",
        },
    ],
}
```

### Icon Optimization

Use optimized icon systems:

```python
# settings.py

METROUI5 = {
    'icon_system': 'svg',  # Use SVG icons instead of icon fonts
    'icons_css_url': {
        'url': 'metroui5/icons/icons.svg',  # SVG sprite
    },
}
```

## Caching Strategies

### Browser Caching

Set appropriate cache headers:

```python
# settings.py

METROUI5 = {
    'cache_headers': {
        'css': 'public, max-age=31536000',  # 1 year for CSS
        'js': 'public, max-age=31536000',   # 1 year for JS
        'icons': 'public, max-age=31536000', # 1 year for icons
    },
}
```

### Version-based Caching

Use version numbers for cache busting:

```python
# settings.py

METROUI5 = {
    'version': '1.0.0',
    'auto_version': True,  # Automatically generate version from file hash
}
```

### Service Worker Caching

Implement service worker for offline support:

```python
# settings.py

METROUI5 = {
    'service_worker': True,
    'sw_cache_name': 'metro-ui-v1',
    'sw_cache_strategy': 'cache-first',
}
```

## Lazy Loading

### Component Lazy Loading

Lazy load non-critical components:

```python
# settings.py

METROUI5 = {
    'lazy_loading': {
        'components': ['calendar', 'tree', 'wizard'],
        'threshold': 0.1,  # Load when 10% visible
    },
}
```

### Image Lazy Loading

```python
# settings.py

METROUI5 = {
    'lazy_loading': {
        'images': True,
        'threshold': 0.1,
        'placeholder': 'data:image/svg+xml;base64,...',
    },
}
```

### Intersection Observer

Use Intersection Observer for efficient lazy loading:

```javascript
// In your custom JavaScript
const observer = new IntersectionObserver(
	(entries) => {
		entries.forEach((entry) => {
			if (entry.isIntersecting) {
				// Load component when visible
				loadMetroComponent(entry.target);
			}
		});
	},
	{
		threshold: 0.1,
	}
);
```

## Bundle Optimization

### Tree Shaking

Remove unused code:

```python
# settings.py

METROUI5 = {
    'tree_shaking': True,
    'used_components': [
        'button', 'card', 'form', 'grid', 'navigation'
    ],
}
```

### Dynamic Imports

Load components on demand:

```javascript
// In your custom JavaScript
async function loadMetroComponent(componentName) {
	const module = await import(`./components/${componentName}.js`);
	return module.default;
}

// Usage
const Calendar = await loadMetroComponent("calendar");
```

### Bundle Analysis

Analyze bundle size:

```python
# settings.py

METROUI5 = {
    'bundle_analysis': True,
    'analyze_bundle': True,
}
```

## CDN Optimization

### Multi-CDN Strategy

Use multiple CDN providers for redundancy:

```python
# settings.py

METROUI5 = {
    'cdn_strategy': 'multi',
    'cdn_providers': [
        'https://cdn.jsdelivr.net',
        'https://unpkg.com',
        'https://cdnjs.cloudflare.com',
    ],
    'cdn_fallback': True,
}
```

### CDN Performance Monitoring

Monitor CDN performance:

```python
# settings.py

METROUI5 = {
    'cdn_monitoring': True,
    'cdn_metrics': ['response_time', 'availability', 'bandwidth'],
}
```

### Edge Caching

Optimize edge caching:

```python
# settings.py

METROUI5 = {
    'edge_caching': True,
    'cache_control': 'public, max-age=31536000, immutable',
}
```

## Monitoring and Metrics

### Performance Metrics

Track key performance indicators:

```python
# settings.py

METROUI5 = {
    'performance_monitoring': True,
    'metrics': [
        'FCP', 'LCP', 'CLS', 'FID', 'TTFB'
    ],
}
```

### Bundle Size Monitoring

Monitor bundle sizes:

```python
# settings.py

METROUI5 = {
    'bundle_monitoring': True,
    'size_thresholds': {
        'css': '100KB',
        'js': '200KB',
        'total': '300KB',
    },
}
```

### Real User Monitoring (RUM)

Collect real user performance data:

```javascript
// In your custom JavaScript
if ("performance" in window) {
	const observer = new PerformanceObserver((list) => {
		list.getEntries().forEach((entry) => {
			// Send metrics to analytics
			sendMetric(entry.name, entry.duration);
		});
	});

	observer.observe({ entryTypes: ["measure", "navigation"] });
}
```

## Best Practices

### 1. Critical Path Optimization

- **Inline critical CSS** for above-the-fold content
- **Defer non-critical JavaScript** loading
- **Optimize images** and use appropriate formats
- **Minimize render-blocking resources**

### 2. Asset Delivery

- **Use CDN** for production environments
- **Implement proper caching** strategies
- **Compress assets** (gzip/brotli)
- **Use HTTP/2** for multiplexing

### 3. Code Optimization

- **Remove unused code** through tree shaking
- **Minify and compress** all assets
- **Use modern JavaScript** features
- **Implement code splitting** for large applications

### 4. Loading Strategies

- **Lazy load** non-critical components
- **Use intersection observer** for efficient loading
- **Implement progressive enhancement**
- **Optimize font loading** with font-display: swap

### 5. Monitoring and Maintenance

- **Track performance metrics** continuously
- **Monitor bundle sizes** and set thresholds
- **Use performance budgets** to prevent regressions
- **Regular performance audits** and optimization

## Performance Budgets

Set performance budgets to maintain good performance:

```python
# settings.py

METROUI5 = {
    'performance_budgets': {
        'css_size': '50KB',
        'js_size': '100KB',
        'total_size': '150KB',
        'fcp_target': '1.5s',
        'lcp_target': '2.5s',
        'cls_target': '0.1',
    },
}
```

## Environment-Specific Optimization

### Development

```python
# settings/development.py

METROUI5 = {
    'minified': False,
    'source_maps': True,
    'hot_reload': True,
    'debug_mode': True,
}
```

### Staging

```python
# settings/staging.py

METROUI5 = {
    'minified': True,
    'cdn_mode': False,
    'performance_monitoring': True,
    'bundle_analysis': True,
}
```

### Production

```python
# settings/production.py

METROUI5 = {
    'minified': True,
    'cdn_mode': True,
    'critical_css': True,
    'service_worker': True,
    'edge_caching': True,
    'performance_monitoring': True,
}
```

## Tools and Automation

### Build Tools

Integrate with build tools for optimization:

```python
# settings.py

METROUI5 = {
    'build_tools': {
        'webpack': True,
        'rollup': False,
        'esbuild': False,
    },
    'postcss': True,
    'autoprefixer': True,
    'cssnano': True,
}
```

### CI/CD Integration

Automate performance checks:

```yaml
# .github/workflows/performance.yml
name: Performance Check
on: [push, pull_request]

jobs:
  performance:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Run Performance Tests
        run: |
          python manage.py test metroui5.tests.test_performance
          python manage.py collectstatic --noinput
          python manage.py runserver &
          sleep 10
          lighthouse http://localhost:8000 --output=json --output-path=./lighthouse.json
```

---

_For more optimization techniques, see the [API Reference](API-Reference) and [Troubleshooting Guide](Troubleshooting-Guide)._
