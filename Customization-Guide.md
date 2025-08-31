# Customization Guide

This guide covers various ways to customize Django MetroUI5, from basic theming to advanced component customization and styling.

## Table of Contents

- [Basic Theming](#basic-theming)
- [CSS Customization](#css-customization)
- [Component Customization](#component-customization)
- [Layout Customization](#layout-customization)
- [Advanced Styling](#advanced-styling)
- [Custom Components](#custom-components)
- [Theme System](#theme-system)
- [Responsive Customization](#responsive-customization)
- [Accessibility Customization](#accessibility-customization)

## Basic Theming

### Color Scheme Customization

Customize the color scheme using CSS custom properties:

```css
/* static/css/custom-theme.css */
:root {
	/* Primary Colors */
	--metro-primary: #007bff;
	--metro-primary-dark: #0056b3;
	--metro-primary-light: #3399ff;

	/* Secondary Colors */
	--metro-secondary: #6c757d;
	--metro-secondary-dark: #495057;
	--metro-secondary-light: #adb5bd;

	/* Success Colors */
	--metro-success: #28a745;
	--metro-success-dark: #1e7e34;
	--metro-success-light: #48c774;

	/* Danger Colors */
	--metro-danger: #dc3545;
	--metro-danger-dark: #c82333;
	--metro-danger-light: #e4606d;

	/* Warning Colors */
	--metro-warning: #ffc107;
	--metro-warning-dark: #e0a800;
	--metro-warning-light: #ffca2c;

	/* Info Colors */
	--metro-info: #17a2b8;
	--metro-info-dark: #117a8b;
	--metro-info-light: #3dd5f3;

	/* Neutral Colors */
	--metro-light: #f8f9fa;
	--metro-dark: #343a40;
	--metro-white: #ffffff;
	--metro-black: #000000;
}
```

### Typography Customization

Customize typography settings:

```css
/* static/css/typography.css */
:root {
	/* Font Families */
	--metro-font-family-sans: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
	--metro-font-family-serif: Georgia, "Times New Roman", serif;
	--metro-font-family-mono: "Courier New", Courier, monospace;

	/* Font Sizes */
	--metro-font-size-base: 1rem;
	--metro-font-size-sm: 0.875rem;
	--metro-font-size-lg: 1.25rem;
	--metro-font-size-xl: 1.5rem;
	--metro-font-size-2xl: 2rem;

	/* Font Weights */
	--metro-font-weight-light: 300;
	--metro-font-weight-normal: 400;
	--metro-font-weight-medium: 500;
	--metro-font-weight-semibold: 600;
	--metro-font-weight-bold: 700;

	/* Line Heights */
	--metro-line-height-tight: 1.25;
	--metro-line-height-normal: 1.5;
	--metro-line-height-relaxed: 1.75;
}
```

### Spacing Customization

Customize spacing and layout:

```css
/* static/css/spacing.css */
:root {
	/* Spacing Scale */
	--metro-spacing-xs: 0.25rem; /* 4px */
	--metro-spacing-sm: 0.5rem; /* 8px */
	--metro-spacing-md: 1rem; /* 16px */
	--metro-spacing-lg: 1.5rem; /* 24px */
	--metro-spacing-xl: 2rem; /* 32px */
	--metro-spacing-2xl: 3rem; /* 48px */

	/* Border Radius */
	--metro-border-radius-sm: 0.25rem;
	--metro-border-radius-md: 0.5rem;
	--metro-border-radius-lg: 1rem;
	--metro-border-radius-xl: 1.5rem;

	/* Shadows */
	--metro-shadow-sm: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
	--metro-shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
	--metro-shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
	--metro-shadow-xl: 0 20px 25px -5px rgba(0, 0, 0, 0.1);
}
```

## CSS Customization

### Component-Specific Styling

Customize specific MetroUI components:

```css
/* static/css/component-overrides.css */

/* Button Customization */
.metro-button {
	border-radius: var(--metro-border-radius-lg);
	font-weight: var(--metro-font-weight-medium);
	text-transform: uppercase;
	letter-spacing: 0.5px;
	transition: all 0.3s ease;
}

.metro-button:hover {
	transform: translateY(-2px);
	box-shadow: var(--metro-shadow-lg);
}

/* Card Customization */
.metro-card {
	border: none;
	border-radius: var(--metro-border-radius-xl);
	box-shadow: var(--metro-shadow-md);
	transition: box-shadow 0.3s ease;
}

.metro-card:hover {
	box-shadow: var(--metro-shadow-lg);
}

/* Form Customization */
.metro-form-control {
	border-radius: var(--metro-border-radius-md);
	border: 2px solid var(--metro-light);
	transition: border-color 0.3s ease;
}

.metro-form-control:focus {
	border-color: var(--metro-primary);
	box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.1);
}
```

### Utility Classes

Create custom utility classes:

```css
/* static/css/utilities.css */

/* Text Utilities */
.text-gradient {
	background: linear-gradient(
		45deg,
		var(--metro-primary),
		var(--metro-secondary)
	);
	-webkit-background-clip: text;
	-webkit-text-fill-color: transparent;
	background-clip: text;
}

/* Animation Utilities */
.fade-in {
	animation: fadeIn 0.5s ease-in;
}

.slide-up {
	animation: slideUp 0.3s ease-out;
}

/* Hover Effects */
.hover-lift {
	transition: transform 0.3s ease;
}

.hover-lift:hover {
	transform: translateY(-5px);
}

/* Custom Animations */
@keyframes fadeIn {
	from {
		opacity: 0;
	}
	to {
		opacity: 1;
	}
}

@keyframes slideUp {
	from {
		transform: translateY(20px);
		opacity: 0;
	}
	to {
		transform: translateY(0);
		opacity: 1;
	}
}
```

## Component Customization

### Button Variants

Create custom button variants:

```css
/* static/css/button-variants.css */

/* Gradient Buttons */
.btn-gradient-primary {
	background: linear-gradient(
		45deg,
		var(--metro-primary),
		var(--metro-primary-dark)
	);
	border: none;
	color: white;
	position: relative;
	overflow: hidden;
}

.btn-gradient-primary::before {
	content: "";
	position: absolute;
	top: 0;
	left: -100%;
	width: 100%;
	height: 100%;
	background: linear-gradient(
		45deg,
		transparent,
		rgba(255, 255, 255, 0.2),
		transparent
	);
	transition: left 0.5s;
}

.btn-gradient-primary:hover::before {
	left: 100%;
}

/* Outline Buttons */
.btn-outline-custom {
	border: 2px solid var(--metro-primary);
	color: var(--metro-primary);
	background: transparent;
	position: relative;
	overflow: hidden;
}

.btn-outline-custom::before {
	content: "";
	position: absolute;
	top: 0;
	left: 0;
	width: 0;
	height: 100%;
	background: var(--metro-primary);
	transition: width 0.3s ease;
	z-index: -1;
}

.btn-outline-custom:hover::before {
	width: 100%;
}

.btn-outline-custom:hover {
	color: white;
}
```

### Card Variants

Customize card components:

```css
/* static/css/card-variants.css */

/* Glassmorphism Cards */
.card-glass {
	background: rgba(255, 255, 255, 0.1);
	backdrop-filter: blur(10px);
	border: 1px solid rgba(255, 255, 255, 0.2);
	box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
}

/* Gradient Cards */
.card-gradient {
	background: linear-gradient(
		135deg,
		var(--metro-primary),
		var(--metro-secondary)
	);
	color: white;
	border: none;
}

/* Interactive Cards */
.card-interactive {
	cursor: pointer;
	transition: all 0.3s ease;
}

.card-interactive:hover {
	transform: scale(1.02);
	box-shadow: var(--metro-shadow-xl);
}
```

### Form Customization

Customize form elements:

```css
/* static/css/form-customization.css */

/* Floating Labels */
.form-floating {
	position: relative;
}

.form-floating input {
	border: none;
	border-bottom: 2px solid var(--metro-light);
	border-radius: 0;
	padding: 1rem 0.5rem 0.5rem;
	background: transparent;
}

.form-floating label {
	position: absolute;
	top: 1rem;
	left: 0.5rem;
	color: var(--metro-secondary);
	transition: all 0.3s ease;
	pointer-events: none;
}

.form-floating input:focus + label,
.form-floating input:not(:placeholder-shown) + label {
	top: 0.25rem;
	font-size: 0.75rem;
	color: var(--metro-primary);
}

/* Custom Checkboxes */
.checkbox-custom {
	position: relative;
	display: inline-block;
	width: 20px;
	height: 20px;
}

.checkbox-custom input {
	opacity: 0;
	position: absolute;
}

.checkbox-custom .checkmark {
	position: absolute;
	top: 0;
	left: 0;
	width: 20px;
	height: 20px;
	background: white;
	border: 2px solid var(--metro-light);
	border-radius: 4px;
	transition: all 0.3s ease;
}

.checkbox-custom input:checked + .checkmark {
	background: var(--metro-primary);
	border-color: var(--metro-primary);
}

.checkbox-custom .checkmark::after {
	content: "";
	position: absolute;
	left: 6px;
	top: 2px;
	width: 5px;
	height: 10px;
	border: solid white;
	border-width: 0 2px 2px 0;
	transform: rotate(45deg);
	opacity: 0;
	transition: opacity 0.3s ease;
}

.checkbox-custom input:checked + .checkmark::after {
	opacity: 1;
}
```

## Layout Customization

### Grid System Customization

Customize the MetroUI grid system:

```css
/* static/css/grid-customization.css */

/* Custom Container Sizes */
.container-custom {
	max-width: 1400px;
	margin: 0 auto;
	padding: 0 var(--metro-spacing-md);
}

.container-fluid-custom {
	width: 100%;
	padding: 0 var(--metro-spacing-lg);
}

/* Custom Breakpoints */
@media (min-width: 576px) {
	.container-custom {
		max-width: 540px;
	}
}

@media (min-width: 768px) {
	.container-custom {
		max-width: 720px;
	}
}

@media (min-width: 992px) {
	.container-custom {
		max-width: 960px;
	}
}

@media (min-width: 1200px) {
	.container-custom {
		max-width: 1140px;
	}
}

@media (min-width: 1400px) {
	.container-custom {
		max-width: 1320px;
	}
}

/* Custom Grid Gaps */
.row-custom {
	margin: 0 calc(-1 * var(--metro-spacing-sm));
}

.row-custom > * {
	padding: 0 var(--metro-spacing-sm);
}

.row-custom.gap-0 {
	gap: 0;
}
.row-custom.gap-1 {
	gap: var(--metro-spacing-xs);
}
.row-custom.gap-2 {
	gap: var(--metro-spacing-sm);
}
.row-custom.gap-3 {
	gap: var(--metro-spacing-md);
}
.row-custom.gap-4 {
	gap: var(--metro-spacing-lg);
}
.row-custom.gap-5 {
	gap: var(--metro-spacing-xl);
}
```

### Navigation Customization

Customize navigation components:

```css
/* static/css/navigation-customization.css */

/* Custom Navbar */
.navbar-custom {
	background: rgba(255, 255, 255, 0.95);
	backdrop-filter: blur(10px);
	border-bottom: 1px solid rgba(0, 0, 0, 0.1);
	transition: all 0.3s ease;
}

.navbar-custom.scrolled {
	background: rgba(255, 255, 255, 0.98);
	box-shadow: var(--metro-shadow-md);
}

/* Custom Sidebar */
.sidebar-custom {
	background: linear-gradient(
		180deg,
		var(--metro-primary),
		var(--metro-primary-dark)
	);
	color: white;
	min-height: 100vh;
	transition: all 0.3s ease;
}

.sidebar-custom.collapsed {
	width: 60px;
}

.sidebar-custom .nav-link {
	color: rgba(255, 255, 255, 0.8);
	transition: all 0.3s ease;
	border-radius: var(--metro-border-radius-md);
	margin: 0.25rem 0.5rem;
}

.sidebar-custom .nav-link:hover,
.sidebar-custom .nav-link.active {
	color: white;
	background: rgba(255, 255, 255, 0.1);
}
```

## Advanced Styling

### CSS-in-JS Alternative

Use CSS custom properties for dynamic styling:

```javascript
// static/js/theme-manager.js
class ThemeManager {
	constructor() {
		this.currentTheme = "light";
		this.themes = {
			light: {
				"--metro-primary": "#007bff",
				"--metro-secondary": "#6c757d",
				"--metro-background": "#ffffff",
				"--metro-text": "#212529",
			},
			dark: {
				"--metro-primary": "#0d6efd",
				"--metro-secondary": "#adb5bd",
				"--metro-background": "#212529",
				"--metro-text": "#f8f9fa",
			},
			custom: {
				"--metro-primary": "#ff6b6b",
				"--metro-secondary": "#4ecdc4",
				"--metro-background": "#f7f1e3",
				"--metro-text": "#2c3e50",
			},
		};
	}

	setTheme(themeName) {
		const theme = this.themes[themeName];
		if (theme) {
			Object.entries(theme).forEach(([property, value]) => {
				document.documentElement.style.setProperty(property, value);
			});
			this.currentTheme = themeName;
			localStorage.setItem("metro-theme", themeName);
		}
	}

	toggleTheme() {
		const newTheme = this.currentTheme === "light" ? "dark" : "light";
		this.setTheme(newTheme);
	}
}

// Usage
const themeManager = new ThemeManager();
themeManager.setTheme("custom");
```

### Animation System

Create custom animations:

```css
/* static/css/animations.css */

/* Entrance Animations */
.animate-fade-in {
	animation: fadeIn 0.6s ease-out;
}

.animate-slide-in-left {
	animation: slideInLeft 0.6s ease-out;
}

.animate-slide-in-right {
	animation: slideInRight 0.6s ease-out;
}

.animate-slide-in-up {
	animation: slideInUp 0.6s ease-out;
}

.animate-slide-in-down {
	animation: slideInDown 0.6s ease-out;
}

/* Hover Animations */
.animate-hover-bounce:hover {
	animation: bounce 0.6s ease-in-out;
}

.animate-hover-pulse:hover {
	animation: pulse 0.6s ease-in-out;
}

.animate-hover-shake:hover {
	animation: shake 0.6s ease-in-out;
}

/* Keyframes */
@keyframes fadeIn {
	from {
		opacity: 0;
	}
	to {
		opacity: 1;
	}
}

@keyframes slideInLeft {
	from {
		transform: translateX(-100%);
		opacity: 0;
	}
	to {
		transform: translateX(0);
		opacity: 1;
	}
}

@keyframes slideInRight {
	from {
		transform: translateX(100%);
		opacity: 0;
	}
	to {
		transform: translateX(0);
		opacity: 1;
	}
}

@keyframes slideInUp {
	from {
		transform: translateY(100%);
		opacity: 0;
	}
	to {
		transform: translateY(0);
		opacity: 1;
	}
}

@keyframes slideInDown {
	from {
		transform: translateY(-100%);
		opacity: 0;
	}
	to {
		transform: translateY(0);
		opacity: 1;
	}
}

@keyframes bounce {
	0%,
	20%,
	53%,
	80%,
	100% {
		transform: translate3d(0, 0, 0);
	}
	40%,
	43% {
		transform: translate3d(0, -30px, 0);
	}
	70% {
		transform: translate3d(0, -15px, 0);
	}
	90% {
		transform: translate3d(0, -4px, 0);
	}
}

@keyframes pulse {
	0% {
		transform: scale(1);
	}
	50% {
		transform: scale(1.05);
	}
	100% {
		transform: scale(1);
	}
}

@keyframes shake {
	0%,
	100% {
		transform: translateX(0);
	}
	10%,
	30%,
	50%,
	70%,
	90% {
		transform: translateX(-10px);
	}
	20%,
	40%,
	60%,
	80% {
		transform: translateX(10px);
	}
}
```

## Custom Components

### Custom Alert Component

Create a custom alert component:

```css
/* static/css/custom-alert.css */
.alert-custom {
	position: relative;
	padding: var(--metro-spacing-md);
	margin-bottom: var(--metro-spacing-md);
	border: none;
	border-radius: var(--metro-border-radius-lg);
	background: var(--metro-light);
	color: var(--metro-dark);
	overflow: hidden;
}

.alert-custom::before {
	content: "";
	position: absolute;
	top: 0;
	left: 0;
	width: 4px;
	height: 100%;
	background: var(--metro-primary);
}

.alert-custom.alert-success::before {
	background: var(--metro-success);
}

.alert-custom.alert-danger::before {
	background: var(--metro-danger);
}

.alert-custom.alert-warning::before {
	background: var(--metro-warning);
}

.alert-custom.alert-info::before {
	background: var(--metro-info);
}

.alert-custom .close {
	position: absolute;
	top: var(--metro-spacing-sm);
	right: var(--metro-spacing-sm);
	background: none;
	border: none;
	font-size: 1.5rem;
	cursor: pointer;
	opacity: 0.5;
	transition: opacity 0.3s ease;
}

.alert-custom .close:hover {
	opacity: 1;
}
```

### Custom Modal Component

Create a custom modal component:

```css
/* static/css/custom-modal.css */
.modal-custom {
	position: fixed;
	top: 0;
	left: 0;
	width: 100%;
	height: 100%;
	background: rgba(0, 0, 0, 0.5);
	backdrop-filter: blur(5px);
	display: flex;
	align-items: center;
	justify-content: center;
	z-index: 1050;
	opacity: 0;
	visibility: hidden;
	transition: all 0.3s ease;
}

.modal-custom.show {
	opacity: 1;
	visibility: visible;
}

.modal-custom .modal-content {
	background: white;
	border-radius: var(--metro-border-radius-xl);
	box-shadow: var(--metro-shadow-xl);
	max-width: 500px;
	width: 90%;
	max-height: 90vh;
	overflow-y: auto;
	transform: scale(0.7);
	transition: transform 0.3s ease;
}

.modal-custom.show .modal-content {
	transform: scale(1);
}

.modal-custom .modal-header {
	padding: var(--metro-spacing-lg);
	border-bottom: 1px solid var(--metro-light);
	display: flex;
	align-items: center;
	justify-content: space-between;
}

.modal-custom .modal-title {
	margin: 0;
	font-size: var(--metro-font-size-xl);
	font-weight: var(--metro-font-weight-semibold);
}

.modal-custom .modal-body {
	padding: var(--metro-spacing-lg);
}

.modal-custom .modal-footer {
	padding: var(--metro-spacing-lg);
	border-top: 1px solid var(--metro-light);
	display: flex;
	gap: var(--metro-spacing-sm);
	justify-content: flex-end;
}
```

## Theme System

### Theme Configuration

Configure themes in Django settings:

```python
# settings.py

METROUI5 = {
    'themes': {
        'default': {
            'css_file': 'metroui5/themes/default.css',
            'variables': {
                '--metro-primary': '#007bff',
                '--metro-secondary': '#6c757d',
            }
        },
        'dark': {
            'css_file': 'metroui5/themes/dark.css',
            'variables': {
                '--metro-primary': '#0d6efd',
                '--metro-secondary': '#adb5bd',
            }
        },
        'corporate': {
            'css_file': 'metroui5/themes/corporate.css',
            'variables': {
                '--metro-primary': '#2c3e50',
                '--metro-secondary': '#34495e',
            }
        },
    },
    'default_theme': 'default',
    'theme_switcher': True,
}
```

### Theme Switcher Component

Create a theme switcher component:

```html
<!-- templates/metroui5/theme-switcher.html -->
<div class="theme-switcher">
	<label for="theme-select">Theme:</label>
	<select id="theme-select" class="form-select">
		<option value="default">Default</option>
		<option value="dark">Dark</option>
		<option value="corporate">Corporate</option>
	</select>
</div>
```

```javascript
// static/js/theme-switcher.js
document.addEventListener("DOMContentLoaded", function () {
	const themeSelect = document.getElementById("theme-select");
	const savedTheme = localStorage.getItem("metro-theme") || "default";

	themeSelect.value = savedTheme;
	loadTheme(savedTheme);

	themeSelect.addEventListener("change", function () {
		const selectedTheme = this.value;
		loadTheme(selectedTheme);
		localStorage.setItem("metro-theme", selectedTheme);
	});
});

function loadTheme(themeName) {
	// Remove existing theme
	const existingTheme = document.getElementById("metro-theme");
	if (existingTheme) {
		existingTheme.remove();
	}

	// Load new theme
	const link = document.createElement("link");
	link.id = "metro-theme";
	link.rel = "stylesheet";
	link.href = `/static/metroui5/themes/${themeName}.css`;
	document.head.appendChild(link);
}
```

## Responsive Customization

### Mobile-First Customization

Customize for mobile devices:

```css
/* static/css/responsive-customization.css */

/* Mobile Navigation */
@media (max-width: 768px) {
	.navbar-custom .navbar-nav {
		flex-direction: column;
		width: 100%;
	}

	.navbar-custom .navbar-nav .nav-link {
		padding: var(--metro-spacing-md);
		border-bottom: 1px solid rgba(0, 0, 0, 0.1);
	}

	.sidebar-custom {
		position: fixed;
		left: -100%;
		transition: left 0.3s ease;
	}

	.sidebar-custom.show {
		left: 0;
	}
}

/* Tablet Adjustments */
@media (min-width: 769px) and (max-width: 1024px) {
	.container-custom {
		max-width: 100%;
		padding: 0 var(--metro-spacing-lg);
	}

	.card-custom {
		margin-bottom: var(--metro-spacing-lg);
	}
}

/* Desktop Enhancements */
@media (min-width: 1025px) {
	.container-custom {
		max-width: 1400px;
	}

	.card-custom:hover {
		transform: translateY(-5px);
	}
}
```

## Accessibility Customization

### Focus Management

Improve focus management:

```css
/* static/css/accessibility.css */

/* Focus Indicators */
.metro-button:focus,
.metro-form-control:focus,
.metro-nav-link:focus {
	outline: 2px solid var(--metro-primary);
	outline-offset: 2px;
}

/* Skip Links */
.skip-link {
	position: absolute;
	top: -40px;
	left: 6px;
	background: var(--metro-primary);
	color: white;
	padding: 8px;
	text-decoration: none;
	border-radius: var(--metro-border-radius-sm);
	z-index: 1000;
}

.skip-link:focus {
	top: 6px;
}

/* High Contrast Mode */
@media (prefers-contrast: high) {
	:root {
		--metro-primary: #000080;
		--metro-secondary: #800000;
		--metro-background: #ffffff;
		--metro-text: #000000;
	}
}

/* Reduced Motion */
@media (prefers-reduced-motion: reduce) {
	*,
	*::before,
	*::after {
		animation-duration: 0.01ms !important;
		animation-iteration-count: 1 !important;
		transition-duration: 0.01ms !important;
	}
}
```

---

_For more customization techniques, see the [API Reference](API-Reference) and [Performance Optimization](Performance-Optimization) guides._
