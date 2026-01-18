# College Mentoring & Tutoring Website

A fully functional multi-page website for a college mentoring and tutoring business.

## Features

- **Home Page** - Hero section, services overview, and rotating success stories slideshow
- **About Page** - Personal bio, qualifications, and teaching philosophy
- **Pricing Page** - Three pricing tiers with detailed information
- **Contact Page** - Functional contact form with validation

## Pages

1. **index.html** - Main landing page with success stories slideshow
2. **about.html** - About me page with credentials
3. **pricing.html** - Pricing plans and packages
4. **contact.html** - Contact form and information

## Slideshow Setup

The success stories slideshow is located on the home page. To add your mentee images:

1. Place your images in the `images/` folder
2. Name them: `student1.jpg`, `student2.jpg`, `student3.jpg`
3. Edit the slideshow content in `index.html` to update names and testimonials

### Adding More Slides

To add more success stories:

1. In `index.html`, duplicate a slide div:
```html
<div class="slide">
    <img src="images/student4.jpg" alt="Student 4">
    <div class="slide-content">
        <h3>Student Name</h3>
        <p>"Their testimonial here..."</p>
        <p class="major">Their Major</p>
    </div>
</div>
```

2. Add a corresponding dot in the dots section:
```html
<span class="dot" onclick="currentSlide(4)"></span>
```

## Image Requirements

### Success Stories (Slideshow)
- Location: `images/student1.jpg`, `student2.jpg`, `student3.jpg`
- Recommended size: 400x400px (square)
- Format: JPG or PNG

### About Page Profile
- Location: `images/tutor-profile.jpg`
- Recommended size: 400x500px (portrait)
- Format: JPG or PNG

## Customization

### Update Your Information

1. **About Page** - Edit `about.html`:
   - Replace `[Your Name]` with your name
   - Replace `[Your Degree]` and `[Your University]`
   - Update qualifications list
   - Customize teaching philosophy

2. **Contact Information** - Edit `contact.html`:
   - Update email, phone, and location
   - Modify availability hours

3. **Pricing** - Edit `pricing.html`:
   - Adjust prices and package details
   - Modify service descriptions

4. **Brand Name** - Replace "AcademicEdge" throughout all HTML files

## Running the Website

Simply open `index.html` in a web browser. All pages are linked and functional.

For local development:
```bash
cd tutoring-website
python3 -m http.server 8000
```
Then visit: http://localhost:8000

## Features

- ✅ Fully responsive design
- ✅ Auto-rotating slideshow (5-second intervals)
- ✅ Manual slideshow navigation
- ✅ Contact form with validation
- ✅ Mobile-friendly navigation
- ✅ Professional styling
- ✅ Easy to customize

## Browser Support

Works on all modern browsers:
- Chrome
- Firefox
- Safari
- Edge
