# Website Template - Vanlife Outfitters Design

A modern, responsive website template based on the Vanlife Outfitters design pattern. This template provides a complete foundation for building e-commerce or content-focused websites with a clean, professional layout.

## 🚀 Features

- **Responsive Design**: Mobile-first approach that works perfectly on all devices
- **Modern UI/UX**: Clean, professional interface inspired by successful e-commerce sites
- **Interactive Components**: 
  - Mobile hamburger menu
  - Dropdown navigation
  - FAQ accordion
  - Newsletter subscription
  - Shopping cart functionality
  - Product cards with hover effects
- **Accessibility**: WCAG compliant with keyboard navigation and screen reader support
- **Performance**: Optimized CSS with custom properties and efficient JavaScript
- **Easy Customization**: Well-organized code with clear comments and structure

## 📁 Project Structure

```
website-template/
├── index.html          # Main HTML file
├── css/
│   └── styles.css      # Complete stylesheet with responsive design
├── js/
│   └── main.js         # Interactive functionality
├── images/             # Place for your images
└── README.md          # This file
```

## 🛠️ Setup Instructions

### 1. Clone or Download

Clone this repository to your local machine or download the ZIP file:

```bash
git clone <your-repo-url>
cd website-template
```

### 2. Open in Browser

Simply open `index.html` in your web browser. No build process or dependencies required!

```bash
# On Windows
start index.html

# On Mac
open index.html

# On Linux
xdg-open index.html
```

### 3. Customize Content

Edit the following files to make it your own:

- **`index.html`**: Update text, links, and structure
- **`css/styles.css`**: Modify colors, fonts, and styling
- **`js/main.js`**: Add custom JavaScript functionality

## 🎨 Customization Guide

### Branding

Update the branding in `index.html`:

```html
<!-- Logo -->
<a href="#" class="logo">
    <span class="logo-text">YourBrand</span>
</a>

<!-- Colors in CSS -->
:root {
    --color-primary: #1a1a1a;      /* Main brand color */
    --color-accent: #3b82f6;       /* Accent/button color */
    --color-success: #10b981;      /* Success messages */
    /* ... more colors */
}
```

### Navigation

Update menu items in `index.html`:

```html
<nav class="main-nav">
    <ul class="nav-list">
        <li class="nav-item dropdown">
            <a href="#" class="nav-link dropdown-toggle">Shop</a>
            <ul class="dropdown-menu">
                <li><a href="#" class="dropdown-link">Your Category</a></li>
            </ul>
        </li>
    </ul>
</nav>
```

### Images

Replace placeholder SVGs with your images:

```html
<!-- Replace this -->
<svg width="400" height="300" viewBox="0 0 400 300" fill="none">
    <rect width="400" height="300" fill="#f3f4f6"/>
    <text x="200" y="150" text-anchor="middle" fill="#9ca3af">Hero Image</text>
</svg>

<!-- With this -->
<img src="images/your-image.jpg" alt="Descriptive alt text">
```

### Products

Update product cards in the HTML:

```html
<div class="product-card">
    <div class="product-image">
        <img src="images/product.jpg" alt="Product Name">
    </div>
    <div class="product-info">
        <h3 class="product-title">Your Product</h3>
        <p class="product-description">Product description</p>
        <div class="product-price">$99.99</div>
        <div class="product-rating">★★★★★ (42)</div>
        <button class="btn btn-outline">Add to Cart</button>
    </div>
</div>
```

## 📱 Responsive Breakpoints

The template uses the following breakpoints:

- **Mobile**: < 768px
- **Tablet**: 768px - 1024px  
- **Desktop**: > 1024px

## 🔧 Functionality Overview

### Mobile Menu
- Hamburger menu for mobile devices
- Smooth slide-in animation
- Click outside to close
- Keyboard accessible (ESC to close)

### Dropdown Navigation
- Hover activation on desktop
- Click activation on mobile
- Auto-close when clicking outside
- Smooth animations

### FAQ Accordion
- Click to expand/collapse
- Auto-close other items when one opens
- Smooth height animation
- Keyboard accessible

### Newsletter Form
- Email validation
- Loading state during submission
- Success notification
- Form reset after submission

### Shopping Cart
- Add to cart functionality
- Cart count badge
- LocalStorage persistence
- Success notifications

### Search
- Click search icon to activate
- Basic search prompt (customize for your needs)
- Integration-ready for search APIs

## 🎯 Adding to Your Repository

### Option 1: Direct Integration

1. Copy all files to your existing repository
2. Update links and paths as needed
3. Commit and push to your repository

### Option 2: Subdirectory Integration

1. Create a subdirectory in your repo (e.g., `web/` or `site/`)
2. Copy template files there
3. Update any relative paths
4. Commit and push

### Option 3: GitHub Pages

1. Create a new GitHub repository
2. Upload these files
3. Enable GitHub Pages in repository settings
4. Your site will be live at `https://yourusername.github.io/repository-name`

## 🌐 Deployment Options

### Static Hosting
- **GitHub Pages**: Free, easy setup
- **Netlify**: Free tier with continuous deployment
- **Vercel**: Free tier with great performance
- **Firebase Hosting**: Free tier with Firebase integration

### Traditional Hosting
- Upload files via FTP/SFTP
- Ensure `index.html` is the default document
- No server-side requirements

## 📝 Content Sections

The template includes these sections:

1. **Announcement Bar**: Top promotional banner
2. **Header**: Logo, navigation, user actions
3. **Hero Section**: Main call-to-action
4. **Featured Collections**: Product category grid
5. **Content Section**: Informational content with images
6. **Builder Section**: Interactive tool promotion
7. **FAQ Section**: Accordion-style questions
8. **Products Section**: Product grid with cards
9. **Reviews Section**: Customer testimonials
10. **Newsletter Section**: Email signup
11. **Footer**: Links, social media, legal

## 🔐 Accessibility Features

- Semantic HTML structure
- ARIA labels and roles
- Keyboard navigation support
- Focus indicators
- Screen reader friendly
- Reduced motion support
- Color contrast compliance

## ⚡ Performance Optimizations

- CSS custom properties for theming
- Efficient JavaScript with event delegation
- Lazy loading for images
- Minimal external dependencies
- Optimized animations and transitions

## 🐛 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📞 Support and Customization

For customization help or questions:

1. Review the code comments in each file
2. Check the CSS custom properties for easy theming
3. Modify HTML structure as needed for your content
4. Extend JavaScript functionality in `main.js`

## 📄 License

This template is provided as-is for your use. Modify and customize freely for your projects.

## 🙏 Acknowledgments

Design pattern inspired by [Vanlife Outfitters](https://www.vanlifeoutfitters.com/) - a excellent example of modern e-commerce design.

---

**Built with ❤️ using HTML, CSS, and vanilla JavaScript**

No frameworks, no build tools, just clean, efficient code that works everywhere.