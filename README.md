# Premium Medical Portfolio Website

A world-class, luxury portfolio website for Senior Consultant Medical Doctors with an elegant, international-standard healthcare UI.

## Features

- **Premium Design**: Luxury aesthetic with deep navy blue, soft gold accents, and glassmorphism effects
- **Fully Responsive**: Mobile-first design that works on all devices
- **Smooth Animations**: Subtle fade and slide-in animations on scroll
- **SEO Optimized**: Semantic HTML with proper meta tags
- **Accessible**: WCAG compliant with proper focus states and ARIA labels
- **Fast Loading**: Optimized CSS and JavaScript
- **Easy to Customize**: Clear structure with placeholder content

## File Structure

```
doctor/
├── index.html      # Main HTML file
├── styles.css      # All styling (luxury design system)
├── script.js       # Interactive features and animations
└── README.md       # This file
```

## Customization Guide

### 1. Doctor Information

Replace all instances of `[Name]`, `[City]`, `[State]`, etc. with actual information:

- **Doctor Name**: Search for `Dr. [Name]` and replace
- **Specialization**: Update "Cardiology & Internal Medicine" in hero section
- **Contact Details**: Update phone, email, and address in booking section
- **Years of Experience**: Update "18+" in trust strip and throughout

### 2. Sections to Customize

#### Hero Section
- Doctor name and title
- Specialization
- Credibility statement
- Doctor portrait (replace placeholder with actual image)

#### Trust Strip
- Years of experience
- Patients treated count
- Hospitals associated
- Certifications count

#### Professional Overview
- Executive bio
- Clinical focus areas
- Languages spoken
- Core medical values

#### Career Timeline
- Update years, hospital names, and descriptions
- Add/remove timeline items as needed

#### Education & Credentials
- Medical degree details
- Board certifications
- Fellowships
- International training

#### Services
- Customize service descriptions
- Add/remove services
- Update pricing if needed

#### Testimonials
- Replace with real patient testimonials
- Update patient names and dates

#### Research & Publications
- Update paper counts
- Conference details
- Media features

### 3. Adding Doctor Portrait

Replace the placeholder in the hero section:

```html
<div class="hero-image-placeholder">
    <!-- Replace this with: -->
    <img src="path/to/doctor-photo.jpg" alt="Dr. [Name]">
</div>
```

### 4. Color Customization

Edit CSS variables in `styles.css`:

```css
:root {
    --color-primary: #0A2540;      /* Deep Navy Blue */
    --color-accent: #D4AF37;        /* Soft Gold */
    --color-bg-primary: #FAF9F6;    /* Off-white / Pearl */
}
```

### 5. Specialization Selection

To change the default specialization, update:
- Hero section: `hero-specialization` class
- Overview section: Clinical Focus detail
- Any other mentions throughout

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- Optimized CSS with minimal animations
- Debounced scroll events
- Lazy loading ready for images
- Fast initial load time

## Accessibility

- Semantic HTML structure
- ARIA labels where needed
- Keyboard navigation support
- Focus indicators
- Reduced motion support

## Form Handling

The appointment form currently shows a success notification. To connect to a backend:

1. Update the form submission handler in `script.js`
2. Add your API endpoint
3. Handle form validation server-side

## Next Steps

1. Replace all placeholder content with actual doctor information
2. Add doctor portrait image
3. Update contact information
4. Customize colors if desired
5. Add real patient testimonials
6. Connect appointment form to backend
7. Add Google Maps integration for clinic locations
8. Add real images for facilities/research sections

## License

This template is provided for use in creating medical portfolio websites.

---

**Note**: Remember to replace all placeholder text (`[Name]`, `[City]`, etc.) with actual information before going live.


