# Portfolio Website - Shail Rawat

A modern, responsive portfolio website built with HTML, CSS, and JavaScript.

## Features

- **Responsive Design**: Fully responsive layout that works on all devices (desktop, tablet, mobile)
- **Modern UI/UX**: Clean, professional design with smooth animations and transitions
- **Smooth Scrolling**: Enhanced navigation with smooth scroll behavior
- **Interactive Elements**: Animated skill bars, project cards, and scroll effects
- **Contact Form**: Functional contact form for user inquiries
- **Mobile Navigation**: Hamburger menu for mobile devices

## Sections

1. **Home/Hero**: Introduction section with name, title, and call-to-action buttons
2. **About**: Personal information and statistics
3. **Skills**: Technical skills with animated progress bars
4. **Education**: Academic background with timeline
5. **Experience**: Work experience and projects
6. **Projects**: Portfolio of completed projects
7. **Contact**: Contact information and form

## File Structure

```
Portfolio_shelly/
│
├── index.html          # Main HTML file
├── styles.css          # CSS styling file
├── script.js           # JavaScript functionality
└── README.md          # This file
```

## Getting Started

1. Open `index.html` in a web browser
2. No build process or dependencies required
3. All assets are included or loaded from CDN (Font Awesome)

## Customization

### Updating Personal Information

1. **Name**: Update "Shail Rawat" throughout `index.html`
2. **Contact Details**: Update email, phone, and location in the Contact section
3. **Social Links**: Update social media links in the Hero and Contact sections
4. **About Section**: Modify the about text in the About section
5. **Skills**: Update skill names and percentages in the Skills section
6. **Education**: Update education details in the Education section
7. **Experience**: Update work experience in the Experience section
8. **Projects**: Update project details in the Projects section

### Styling

- Modify CSS variables in `styles.css` (root section) to change colors
- Adjust spacing, fonts, and layout as needed
- All colors are defined as CSS variables for easy customization

### Adding Projects

To add a new project, copy the project card structure in the Projects section:

```html
<div class="project-card">
    <div class="project-image">
        <i class="fas fa-icon-name"></i>
    </div>
    <div class="project-content">
        <h3>Project Name</h3>
        <p>Project description...</p>
        <div class="project-tech">
            <span>Technology 1</span>
            <span>Technology 2</span>
        </div>
        <div class="project-links">
            <a href="#" class="project-link"><i class="fab fa-github"></i> GitHub</a>
            <a href="#" class="project-link"><i class="fas fa-external-link-alt"></i> Live Demo</a>
        </div>
    </div>
</div>
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Technologies Used

- HTML5
- CSS3 (with CSS Variables, Flexbox, Grid)
- JavaScript (Vanilla JS)
- Font Awesome (Icons)

## Notes

- The contact form currently shows an alert on submission. To make it functional, you'll need to integrate it with a backend service or email service provider.
- Update placeholder content with actual information from your resume.
- Replace placeholder project images/icons with actual project screenshots or relevant icons.
- Add your actual social media links and contact information.

## License

This project is open source and available for personal use.

## Contact

For questions or suggestions, please contact through the contact form on the website.

