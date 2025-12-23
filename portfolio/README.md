# Portfolio Website - Pranjali Sharma

A modern, responsive portfolio website showcasing the work and experience of Pranjali Sharma, a Software Developer.

## Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI/UX**: Clean and professional design with smooth animations
- **Sections Included**:
  - Hero section with introduction
  - About section with personal information
  - Education details
  - Skills showcase with progress bars
  - Projects portfolio (E-commerce, Snake Game, and more)
  - Work experience at Hodor Pvt Limited
  - Contact form
- **Smooth Scrolling**: Easy navigation between sections
- **Interactive Elements**: Hover effects, animations, and transitions
- **Mobile Menu**: Hamburger menu for mobile devices

## Technologies Used

- HTML5
- CSS3 (with CSS Grid and Flexbox)
- JavaScript (Vanilla JS)
- Font Awesome Icons
- Google Fonts (Poppins)

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- A local web server (optional, for development)

### Installation

1. Clone or download this repository
2. Open `index.html` in your web browser
   - Or use a local server:
     ```bash
     # Using Python
     python -m http.server 8000
     
     # Using Node.js (http-server)
     npx http-server
     
     # Using PHP
     php -S localhost:8000
     ```
3. Navigate to `http://localhost:8000` in your browser

## File Structure

```
portfolio/
│
├── index.html          # Main HTML file
├── style.css           # Stylesheet with all styling
├── script.js           # JavaScript for interactivity
└── README.md          # This file
```

## Customization

### Update Personal Information

1. **Contact Information**: Edit the contact section in `index.html` (email, phone)
2. **Social Media Links**: Update the social media links in the hero and footer sections
3. **Skills**: Modify skill levels in `index.html` (adjust width percentages in skill-progress divs)
4. **Projects**: Add your actual project links (GitHub, live demo URLs)
5. **Profile Image**: Replace the placeholder icon with your actual profile picture

### Update Colors

Edit the CSS variables in `style.css`:

```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #8b5cf6;
    --accent-color: #ec4899;
    /* ... other variables */
}
```

### Add More Projects

To add more project cards, copy the project-card structure in the projects section and update the content.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Deployment

You can deploy this portfolio to:

- **GitHub Pages**: Free hosting for static sites
- **Netlify**: Easy deployment with drag-and-drop
- **Vercel**: Fast deployment and hosting
- **Any static hosting service**

## Contact Form

The contact form currently shows an alert on submission. To make it functional:

1. Use a form service like Formspree, Netlify Forms, or EmailJS
2. Set up a backend API endpoint to handle form submissions
3. Update the form submission handler in `script.js`

## License

This portfolio template is free to use and modify for personal use.

## Credits

- Icons: Font Awesome
- Fonts: Google Fonts (Poppins)
- Design inspiration: Modern portfolio best practices

---

**Note**: Remember to update all placeholder links, contact information, and add your actual project repositories and live demos before deploying.

