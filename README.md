# SchunterNet Theme - A Modern, Accessible Hugo Theme

SchunterNet is a modern, accessible, and ultra-minimal theme for personal blogs. Originally forked from hugo-sugoi, it has been significantly modernized with improved accessibility, SEO optimization, dark mode support, and performance enhancements.

## ✨ Features

### Core Features
- **Truly JavaScript-free** - No external JS dependencies, only inline SVG icons
- **Accessible** - WCAG compliant with proper semantic HTML5, ARIA labels, and skip navigation
- **Dark Mode** - Automatic dark mode support using CSS custom properties and `prefers-color-scheme`
- **SEO Optimized** - Open Graph, Twitter Cards, JSON-LD structured data, and canonical URLs
- **Lightweight** - Minimal CSS based on Skeleton framework
- **Responsive** - Mobile-first design that works on all devices
- **Flexible Contact Options** - Mailto links, Netlify Forms, or any form backend (fully configurable)

### Design Features
- Clean landing page with latest 6 blog posts
- Custom icons for categories
- Reading time displayed on articles and list pages
- Toggle-based hamburger menu (no JavaScript required)
- Hero sections with customizable backgrounds
- Modern SVG icons (home, calendar, clock, fire, menu bars)

### Technical Features
- Hugo internal templates support:
  - Google Analytics
  - Disqus comments integration
- Multi-language support with i18n
- Custom 404 error page
- Blog, single page, contact page, and list templates

## 🚀 Installation

Inside the folder of your Hugo site run:

```bash
git submodule add https://github.com/jsievertde/schunternet-theme.git themes/schunternet
```

Then, update your `config.toml`:

```toml
theme = "schunternet"

[params]
  description = "Your site description"
  author = "Your Name"
  contact = "Get in touch with us!"

  # Optional: Contact options (choose one)
  contact_email = "you@example.com"  # Simple mailto link (no dependencies)
  # OR
  # contact_form_action = "https://formspree.io/f/YOUR_ID"  # Any form service
  # contact_form_netlify = true  # If using Netlify Forms

  # Optional: Add Open Graph image
  image = "images/og-image.png"

  # Optional: Twitter handle for Twitter Cards
  twitter = "yourusername"

  # Optional: Favicon
  favicon = "favicon.png"
```

## 📝 Configuration Example

Create a `config.toml` in your site root:

```toml
baseURL = "https://example.com/"
languageCode = "en-us"
title = "My Awesome Blog"
theme = "schunternet"

[params]
  description = "A blog about awesome things"
  author = "Your Name"
  contact = "Have a question? Send us a message!"
  contact_email = "hello@example.com"  # Simple email link

[menu]
  [[menu.nav]]
    name = "About"
    url = "/about/"
    weight = 1

  [[menu.nav]]
    name = "Contact"
    url = "/contact/"
    weight = 2
```

## 📄 Content Structure

Create content following Hugo's standard structure:

```
content/
├── post/
│   ├── my-first-post.md
│   └── another-post.md
├── about.md
└── contact.md
```

Example post front matter:

```yaml
---
title: "My First Post"
date: 2025-01-15
categories: ["Technology", "Hugo"]
icon: "fas fa-code"  # Optional custom icon class
---

Your post content here...
```

## 🎨 Dark Mode

The theme automatically respects the user's system preference for dark mode using CSS media queries. No configuration needed!

## 📧 Contact Options

The theme provides flexible contact options with **no required external dependencies**. Choose the approach that works best for you:

### Option 1: Simple Email Link (Recommended - No Dependencies)

The simplest approach with zero external dependencies:

```toml
[params]
  contact_email = "hello@example.com"
```

This displays a "Send Email" button that opens the user's default email client.

### Option 2: Netlify Forms (If hosted on Netlify)

If you're hosting on Netlify, you can use their built-in form handling:

```toml
[params]
  contact_form_action = "/contact"
  contact_form_netlify = true
```

### Option 3: External Form Service

Use any form backend service (Formspree, Getform, Basin, etc.) or your own API:

```toml
[params]
  contact_form_action = "https://formspree.io/f/YOUR_ID"
  # OR
  # contact_form_action = "https://getform.io/f/YOUR_ID"
  # OR
  # contact_form_action = "https://your-api.com/contact"

  # Optional: Override default POST method
  # contact_form_method = "POST"
```

**No configuration?** The contact page will display helpful setup instructions.

## 🔧 Customization

### Custom CSS

Add your own styles by creating `static/css/custom-override.css` and including it in your config.

### Custom Icons

The theme uses inline SVG icons. To add more icons, edit `layouts/partials/svg-icons.html`.

## 📊 SEO Features

The theme includes comprehensive SEO optimization:

- **Meta Tags**: Proper title, description, and author tags
- **Open Graph**: Facebook and social media sharing optimization
- **Twitter Cards**: Enhanced Twitter sharing with large images
- **JSON-LD**: Structured data for search engines
- **Canonical URLs**: Prevent duplicate content issues
- **Semantic HTML**: Proper use of HTML5 semantic elements

## ♿ Accessibility Features

- Semantic HTML5 landmarks (`<header>`, `<main>`, `<footer>`)
- Skip to main content link
- Proper ARIA labels and roles
- Keyboard navigation support
- Color contrast compliant with WCAG guidelines
- Screen reader friendly

## 🌍 Multi-language Support

The theme supports Hugo's multi-language features. Add translations in your `config.toml`:

```toml
[languages]
  [languages.en]
    languageName = "English"
    weight = 1

  [languages.de]
    languageName = "Deutsch"
    weight = 2
```

## 📦 What's Included

```
schunternet-theme/
├── archetypes/           # Content templates
├── layouts/
│   ├── _default/         # Default layouts
│   │   ├── baseof.html   # Base template
│   │   ├── list.html     # List template
│   │   └── single.html   # Single post template
│   ├── partials/         # Reusable components
│   │   ├── head.html
│   │   ├── header.html
│   │   ├── footer.html
│   │   ├── hero.html
│   │   ├── contact.html
│   │   ├── svg-icons.html
│   │   ├── seo.html
│   │   └── structured-data.html
│   ├── index.html        # Homepage
│   └── 404.html          # 404 page
├── static/
│   ├── css/
│   │   ├── normalize.css
│   │   ├── skeleton.css
│   │   └── custom.css
│   └── images/
└── exampleSite/          # Example site
```

## 🎯 Performance

The theme is optimized for performance:

- No JavaScript dependencies (truly static)
- Minimal CSS (~30KB total)
- Inline SVG icons (no icon font loading)
- CSS custom properties for theming
- Responsive images support ready
- Fast initial page load

## 📋 Requirements

- Hugo version 0.110.0 or higher

## 🐛 Known Issues

- None currently

## 📝 Changelog

### Version 2.0.0 (2025-01)
- ✅ Replaced Font Awesome JS (1.2MB) with inline SVG icons (~5KB)
- ✅ Added comprehensive accessibility improvements
- ✅ Implemented automatic dark mode support
- ✅ Added Open Graph and Twitter Card meta tags
- ✅ Added JSON-LD structured data
- ✅ Fixed and improved contact form with Formspree integration
- ✅ Updated Hugo minimum version to 0.110.0
- ✅ Modernized CSS with custom properties
- ✅ Fixed code quality issues
- ✅ Improved documentation

## 📜 License

[![License](https://img.shields.io/badge/license-MIT-green)](https://github.com/jsievertde/schunternet-theme/blob/master/LICENSE)

## 🙏 Acknowledgements

- [hugo-sugoi](https://github.com/aanupam23/hugo-sugoi) - Original theme
- [Skeleton](https://github.com/dhg/Skeleton/) - CSS framework
- [Hugo](https://gohugo.io/) - Static site generator
- [Hugo Templates](https://gohugo.io/templates) - Documentation

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 💬 Support

If you have any questions or issues, please [open an issue](https://github.com/jsievertde/schunternet-theme/issues) on GitHub.

---

Made with ❤️ for the Hugo community
