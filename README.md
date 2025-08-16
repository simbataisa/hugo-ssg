# Hugo Static Site Generator Project

A comprehensive Hugo static site generator project featuring modern design, custom layouts, beautiful styling, and enhanced user experience. This project showcases advanced Hugo features with a vibrant green color palette and professional typography.

## 🚀 Features

- **Modern Design**: Beautiful vibrant green color palette with gradients
- **Custom Layouts**: Comprehensive template system with partials and shortcodes
- **SEO Optimized**: Meta tags, Open Graph, Twitter Cards, and JSON-LD structured data
- **Responsive Design**: Mobile-first approach with modern CSS Grid and Flexbox
- **Performance**: Optimized assets with minification and caching
- **Accessibility**: High contrast ratios and semantic HTML structure
- **Content Management**: Rich content types with taxonomies and pagination

## 📁 Project Structure

```
.
├── archetypes/              # Content templates
│   └── default.md          # Default archetype for new content
├── assets/                  # Asset pipeline files
│   └── css/
│       └── custom.css      # Custom styling with vibrant green palette
├── content/                 # Site content
│   ├── about/              # About page
│   │   └── index.md
│   └── posts/              # Blog posts
│       ├── advanced-hugo-features.md
│       ├── getting-started-with-hugo.md
│       └── welcome.md
├── data/                    # Data files for Hugo
├── layouts/                 # Custom layout templates
│   ├── _default/           # Default layouts
│   │   └── baseof.html     # Base template with SEO and styling
│   ├── partials/           # Reusable template components
│   │   ├── footer.html     # Site footer with gradient background
│   │   ├── header.html     # Site header with navigation
│   │   └── seo.html        # SEO meta tags and structured data
│   ├── posts/              # Post-specific layouts
│   │   ├── list.html       # Posts listing page
│   │   └── single.html     # Individual post layout
│   ├── shortcodes/         # Custom shortcodes
│   │   ├── note.html       # Styled note boxes
│   │   └── youtube.html    # Responsive YouTube embeds
│   ├── 404.html           # Custom 404 error page
│   └── index.html         # Homepage layout
├── static/                  # Static files
├── themes/                  # Hugo themes
│   └── ananke/             # Ananke theme (as Git submodule)
├── hugo.toml               # Site configuration
└── README.md               # This documentation
```

## 🎨 Design System

### Color Palette

The site features a vibrant green color system:

- **Primary**: `#26FEA9` (Bright lime green)
- **Secondary**: `#1DD18A` (Fresh teal)
- **Accent**: `#15A66D` (Forest green)
- **Dark**: `#0D7D51`, `#065637`, `#02321E` (Deep greens)
- **Text**: High contrast blacks and grays for optimal readability

### Typography

- **Font Family**: Inter (Google Fonts) with system font fallbacks
- **Weights**: 300-900 for comprehensive typography hierarchy
- **Contrast**: Enhanced for accessibility compliance
- **Responsive**: Fluid typography scaling across devices

## 🛠️ Getting Started

### Prerequisites

- **Hugo Extended** (v0.148.1 or later)
- **Git** for version control
- **Node.js** (optional, for advanced asset processing)

### Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd hugo-ssg-sample
   ```

2. **Initialize theme submodule**:
   ```bash
   git submodule update --init --recursive
   ```

3. **Start development server**:
   ```bash
   hugo server -D
   ```

4. **Open in browser**: Navigate to `http://localhost:1313`

### Quick Commands

```bash
# Create new post
hugo new posts/my-awesome-post.md

# Create new page
hugo new about/team.md

# Build for production
hugo --minify

# Clean build cache
hugo mod clean
```

## 📝 Content Management

### Front Matter Template

```yaml
---
title: "Your Post Title"
date: 2024-01-15T10:00:00Z
draft: false
author: "Author Name"
description: "SEO-friendly description"
tags: ["hugo", "web-development", "static-site"]
categories: ["tutorial", "blog"]
featured_image: "/images/post-image.jpg"
seo_keywords: ["keyword1", "keyword2"]
---
```

### Custom Shortcodes

#### Note Shortcode
```markdown
{{< note type="info" >}}
This is an informational note with beautiful styling.
{{< /note >}}
```

Available types: `info`, `warning`, `danger`, `success`, `tip`

#### YouTube Shortcode
```markdown
{{< youtube id="dQw4w9WgXcQ" title="Video Title" >}}
```

### Taxonomies

- **Tags**: Topical keywords for content discovery
- **Categories**: Broad content classification
- **Authors**: Content attribution (configurable)

## 🎯 SEO Features

### Meta Tags
- Open Graph for social media sharing
- Twitter Cards for enhanced Twitter previews
- Canonical URLs for duplicate content prevention
- Meta descriptions and keywords

### Structured Data
- JSON-LD schema markup
- Article and WebSite schemas
- Breadcrumb navigation
- Organization information

### Performance
- Asset minification and compression
- Lazy loading for images
- Critical CSS inlining
- Resource bundling and caching

## 🚀 Deployment

### Netlify (Recommended)
```toml
# netlify.toml
[build]
  command = "hugo --minify"
  publish = "public"

[build.environment]
  HUGO_VERSION = "0.148.1"
```

### Vercel
```json
{
  "builds": [
    {
      "src": "package.json",
      "use": "@vercel/static-build"
    }
  ],
  "env": {
    "HUGO_VERSION": "0.148.1"
  }
}
```

### GitHub Pages
```yaml
# .github/workflows/hugo.yml
name: Deploy Hugo site to Pages

on:
  push:
    branches: ["main"]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive
      - name: Setup Hugo
        uses: peaceiris/actions-hugo@v2
        with:
          hugo-version: '0.148.1'
          extended: true
      - name: Build
        run: hugo --minify
      - name: Deploy
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./public
```

## 🔧 Configuration

### Hugo Configuration (`hugo.toml`)

Key configuration sections:

```toml
[params]
  description = "A modern Hugo static site"
  author = "Your Name"
  
[menu]
  [[menu.main]]
    name = "Home"
    url = "/"
    weight = 1
    
[pagination]
  pagerSize = 10
  path = "page"
  
[markup]
  [markup.goldmark]
    [markup.goldmark.renderer]
      unsafe = true
  [markup.highlight]
    style = "github"
    lineNos = true
```

## 🎨 Customization

### Custom Styling

The `assets/css/custom.css` file contains:
- CSS custom properties for theming
- Responsive design utilities
- Component-specific styles
- Animation and transition effects

### Layout Customization

1. **Override theme layouts**: Create files in `layouts/` matching theme structure
2. **Custom partials**: Add reusable components in `layouts/partials/`
3. **Shortcodes**: Create content widgets in `layouts/shortcodes/`

### Adding New Features

1. **Custom CSS**: Extend `assets/css/custom.css`
2. **JavaScript**: Add files to `assets/js/`
3. **Images**: Optimize and place in `static/images/`
4. **Data**: Use `data/` for structured content

## 📊 Performance Optimization

- **Asset Pipeline**: Hugo's built-in asset processing
- **Image Optimization**: WebP format with fallbacks
- **CSS Minification**: Automatic in production builds
- **Resource Bundling**: Combined CSS and JS files
- **Caching Headers**: Configured for static hosting

## 🔍 Development Tips

### Local Development
```bash
# Watch for changes with drafts
hugo server -D --navigateToChanged

# Build with verbose output
hugo --verbose --debug

# Check for broken links
hugo --printPathWarnings
```

### Content Creation
- Use descriptive filenames for SEO
- Optimize images before adding
- Write compelling meta descriptions
- Use consistent front matter

### Performance Monitoring
- Test with Google PageSpeed Insights
- Validate HTML and CSS
- Check accessibility with WAVE
- Monitor Core Web Vitals

## 🤝 Contributing

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Code Style
- Follow Hugo best practices
- Use semantic HTML
- Write accessible CSS
- Comment complex logic
- Test across browsers

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Hugo](https://gohugo.io/) - The world's fastest framework for building websites
- [Ananke Theme](https://github.com/theNewDynamic/gohugo-theme-ananke) - Beautiful Hugo theme
- [Inter Font](https://rsms.me/inter/) - Modern typography
- [CSS Grid](https://css-tricks.com/snippets/css/complete-guide-grid/) - Layout system

---

**Built with ❤️ using Hugo and modern web technologies**