# Elegant Gallery Website

A modern, elegant, and fully responsive gallery website inspired by invitation and portfolio galleries. Features smooth animations, interactive filtering, and a beautiful user interface.

## Features

✨ **Modern Design**
- Elegant typography using Playfair Display and Lato fonts
- Smooth animations and transitions throughout
- Responsive design that works on all devices
- Professional color scheme (gold and dark brown)

🖼️ **Gallery Features**
- Interactive gallery grid with beautiful hover effects
- Filter functionality (All, Photography, Art, Events)
- Lightbox modal for viewing full-size images
- Keyboard navigation (Arrow keys and Escape)
- Smooth fade-in animations

📱 **Responsive**
- Mobile-first design approach
- Hamburger menu for mobile navigation
- Optimized layouts for all screen sizes
- Flexible grid that adapts to different viewports

🎯 **Interactive Elements**
- Smooth scrolling navigation
- Active link highlighting based on scroll position
- Form validation and submission handling
- Image lazy loading
- Touch-friendly buttons and links

🎨 **Customization**
- Easy to modify colors via CSS variables
- Add your own images by replacing image URLs
- Simple structure for adding more gallery items
- Modular JavaScript for easy extension

## Sections

1. **Navigation Bar** - Fixed header with smooth scrolling links
2. **Hero Section** - Eye-catching welcome banner
3. **Gallery Section** - Filterable image grid with lightbox
4. **About Section** - Information about the gallery
5. **Contact Section** - Contact form for inquiries
6. **Footer** - Social links and copyright

## File Structure

```
elegant-gallery/
├── index.html          # Main HTML file
├── styles.css          # All styling and animations
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## How to Use

1. **Clone or download** the repository
2. **Open `index.html`** in your web browser
3. **Customize** the content:
   - Edit gallery images by changing image URLs
   - Modify text in HTML sections
   - Adjust colors in CSS variables in `styles.css`
   - Add more gallery items following the existing structure

## Customization Guide

### Change Colors
Edit the CSS variables at the top of `styles.css`:
```css
:root {
    --primary-color: #2c1810;      /* Dark brown */
    --secondary-color: #d4af37;    /* Gold */
    --text-dark: #1a1a1a;          /* Dark text */
    --bg-light: #f9f7f4;           /* Light background */
}
```

### Add Gallery Items
Copy this template in the gallery grid:
```html
<div class="gallery-item" data-category="photography">
    <div class="gallery-image-wrapper">
        <img src="YOUR_IMAGE_URL" alt="Description">
        <div class="overlay">
            <p class="overlay-text">Title</p>
        </div>
    </div>
</div>
```

### Image Sources
The gallery uses high-quality images from Unsplash. Replace URLs with your own images.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Features in Detail

### Lightbox
- Click any gallery image to open in fullscreen lightbox
- Navigate with arrow buttons or keyboard arrows
- Close with close button, Escape key, or click outside
- Smooth transitions between images

### Filter Buttons
- Click filter buttons to show specific categories
- Smooth animations when switching categories
- Active state highlighting

### Responsive Navigation
- Desktop: Horizontal menu bar
- Mobile: Hamburger menu that slides down
- Auto-closes when a link is clicked
- Active link highlighting as you scroll

## Performance Optimizations

- Minimal CSS and JavaScript
- No heavy dependencies or frameworks
- Lazy loading for images
- Smooth animations using CSS transforms
- Optimized media queries

## Deployment

Deploy to GitHub Pages:
1. Push to your GitHub repository
2. Go to repository Settings
3. Navigate to GitHub Pages section
4. Select main branch as source
5. Your site will be live at `https://username.github.io/elegant-gallery`

## License

Free to use and modify for personal and commercial projects.

## Credits

- Images from [Unsplash](https://unsplash.com/)
- Fonts from [Google Fonts](https://fonts.google.com/)

## Support

Feel free to customize, modify, and extend this gallery for your needs. Enjoy! 🎨