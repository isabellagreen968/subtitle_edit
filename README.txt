===============================================
  SUBTITLE EDIT - WEBSITE DOCUMENTATION
===============================================

Welcome to the Subtitle Edit website! This README provides all the information you need to set up, customize, and maintain your website.

===============================================
  TABLE OF CONTENTS
===============================================
1. Project Overview
2. File Structure
3. Running the Website Locally
4. Customization Guide
5. Color Palette
6. Updating Links and URLs
7. Adding Content
8. SEO Optimization
9. Responsive Design
10. Browser Compatibility
11. Support & Contact

===============================================
  1. PROJECT OVERVIEW
===============================================

This is a professional, modern, responsive multi-page website built with HTML, CSS, and JavaScript. The website includes:

- Home Page (index.html) - Hero section with keywords and internal linking
- About Page (about.html) - Company mission, vision, and values
- Contact Page (contact.html) - Google Form integration for inquiries
- Download Page (download.html) - Software download information
- Responsive Navigation - Works on all devices
- Modern Animations - Smooth transitions and scroll effects
- SEO Optimized - Semantic HTML and proper meta tags

===============================================
  2. FILE STRUCTURE
===============================================

subtitleedit/
│
├── index.html          # Home page with hero and features
├── about.html          # About page with mission and values
├── contact.html        # Contact page with Google Form
├── download.html       # Download page with system requirements
├── style.css           # All styling and responsive design
├── script.js           # Interactive features and animations
└── README.txt          # This file - Setup and customization guide

===============================================
  3. RUNNING THE WEBSITE LOCALLY
===============================================

OPTION 1: Direct File Opening
------------------------------
1. Navigate to the project folder
2. Double-click on "index.html"
3. The website will open in your default browser
4. Navigate between pages using the menu

OPTION 2: Local Server (Recommended)
-------------------------------------
Using Python 3:
1. Open terminal/command prompt in project folder
2. Run: python -m http.server 8000
3. Open browser and visit: http://localhost:8000

Using Node.js (with http-server):
1. Install: npm install -g http-server
2. Run: http-server
3. Open browser and visit: http://localhost:8080

Using VS Code:
1. Install "Live Server" extension
2. Right-click on index.html
3. Select "Open with Live Server"

===============================================
  4. CUSTOMIZATION GUIDE
===============================================

CHANGING SITE NAME/BRANDING:
---------------------------
1. Open each HTML file (index.html, about.html, contact.html, download.html)
2. Find: <span class="logo-text">Subtitle Edit</span>
3. Replace "Subtitle Edit" with your desired name
4. Update <title> tags in each file
5. Update footer branding in all files

UPDATING HERO SECTION:
---------------------
1. Open index.html
2. Find the <section class="hero"> tag
3. Modify:
   - .hero-title - Main headline
   - .hero-description - Subheading text
   - .hero-buttons - Button text and links

CHANGING CONTENT:
----------------
1. Open the respective HTML file
2. Find the section you want to edit
3. Modify text between HTML tags
4. Keep HTML structure intact
5. Save and refresh browser to see changes

===============================================
  5. COLOR PALETTE
===============================================

Current Colors (defined in style.css):
-------------------------------------
- Primary Blue: #196CF2 (Buttons, links, accents)
- Secondary Light: #F2F5FD (Backgrounds, cards)
- White: #FFFFFF (Main backgrounds)
- Dark Text: #26272C (Headings and main text)
- Light Text: #5A5A5F (Paragraphs and descriptions)

TO CHANGE COLORS:
----------------
1. Open style.css
2. Find the :root section at the top
3. Modify these variables:
   --color-primary: #196CF2;      /* Main brand color */
   --color-secondary: #F2F5FD;    /* Light background */
   --color-white: #FFFFFF;        /* White backgrounds */
   --color-dark: #26272C;         /* Dark text */
   --color-text: #26272C;         /* Body text */
   --color-text-light: #5A5A5F;   /* Secondary text */
4. Save the file - all colors will update automatically!

EXAMPLE COLOR SCHEMES:
---------------------
Modern Purple:
- Primary: #7C3AED
- Secondary: #F5F3FF
- Dark: #1E1B4B

Professional Green:
- Primary: #10B981
- Secondary: #ECFDF5
- Dark: #064E3B

Corporate Red:
- Primary: #DC2626
- Secondary: #FEF2F2
- Dark: #7F1D1D

===============================================
  6. UPDATING LINKS AND URLs
===============================================

GOOGLE FORM LINK (Contact Page):
--------------------------------
1. Open contact.html
2. Find: href="https://docs.google.com/forms/d/e/..."
3. Replace with your Google Form URL
4. Save the file

DOWNLOAD PAGE LINK:
------------------
1. Open download.html
2. Find: href="https://subtitleedit.net/download/"
3. Replace with your download URL
4. Also update in index.html (hero section)

GITHUB LINK:
-----------
1. Open all HTML files
2. Find: href="https://github.com/isabellagreen968/SubtitleEdit"
3. Replace with your GitHub repository URL
4. Save all files

OFFICIAL SITE LINK:
------------------
1. Open index.html
2. Find: href="https://subtitleedit.net/"
3. Replace with your official website URL
4. Update footer links in all files

KEYWORD LINKS (Index Page):
--------------------------
Located in index.html feature cards:
- Subtitle edit: https://subtitleedit.net/
- Whisper integration: https://subtitleedit.net/subtitle-edit-whisper/
- Auto sync: https://subtitleedit.net/synchronizing-subtitles-with-subtitle-edit/

To update:
1. Find these links in index.html
2. Replace URLs with your target pages
3. Keep anchor text natural and contextual

===============================================
  7. ADDING CONTENT
===============================================

ADDING A NEW FEATURE CARD:
-------------------------
1. Open index.html
2. Find: <div class="features-grid">
3. Copy one <div class="feature-card">...</div> block
4. Paste it inside the grid
5. Update the icon SVG, title, and description
6. Save and refresh

ADDING A NEW VALUE CARD (About Page):
------------------------------------
1. Open about.html
2. Find: <div class="values-grid">
3. Copy one <div class="value-card">...</div> block
4. Paste it inside the grid
5. Update icon, title, and description
6. Save and refresh

ADDING A NEW PAGE:
-----------------
1. Copy an existing HTML file (e.g., about.html)
2. Rename it (e.g., features.html)
3. Update the <title> tag
4. Update the active navigation class
5. Replace content in <main> section
6. Add link to navigation in all HTML files:
   <li><a href="features.html" class="nav-link">Features</a></li>
7. Add link to footer in all HTML files

===============================================
  8. SEO OPTIMIZATION
===============================================

META TAGS:
---------
Each HTML file has meta tags in the <head> section:
<meta name="description" content="Your page description">

Update these for each page to improve search rankings.

KEYWORDS:
--------
Current focus keywords are naturally integrated:
- "subtitle edit"
- "subtitle edit whisper integration"
- "subtitle edit auto sync"

To add new keywords:
1. Identify target keywords
2. Add them naturally in content (paragraphs)
3. Link to relevant pages if appropriate
4. Avoid keyword stuffing

HEADINGS:
--------
Use proper heading hierarchy:
- H1: Main page title (only one per page)
- H2: Major sections
- H3: Subsections
- Keep them descriptive and keyword-rich

===============================================
  9. RESPONSIVE DESIGN
===============================================

The website is fully responsive for:
- Desktop (1200px+)
- Tablet (768px - 1199px)
- Mobile (320px - 767px)

TESTING RESPONSIVENESS:
----------------------
1. Open website in browser
2. Press F12 to open Developer Tools
3. Click device toolbar icon (Ctrl+Shift+M)
4. Test different screen sizes
5. Check navigation, buttons, and layout

MOBILE MENU:
-----------
- Automatically appears on screens < 768px
- Hamburger icon toggles menu
- Menu slides in from right side
- Click outside to close

===============================================
  10. BROWSER COMPATIBILITY
===============================================

Tested and compatible with:
- Google Chrome (latest)
- Mozilla Firefox (latest)
- Microsoft Edge (latest)
- Safari (latest)
- Opera (latest)

Minimum browser versions:
- Chrome 90+
- Firefox 88+
- Edge 90+
- Safari 14+

===============================================
  11. SUPPORT & CONTACT
===============================================

COMMON ISSUES:
-------------

Issue: Menu not working on mobile
Solution: Clear browser cache and refresh

Issue: Styles not loading
Solution: Check that style.css is in the same folder as HTML files

Issue: Animations not smooth
Solution: Ensure script.js is properly linked in HTML files

Issue: Forms not submitting
Solution: Verify Google Form URL is correct and accessible

CUSTOMIZATION HELP:
------------------
For custom modifications:
1. Always make backups before editing
2. Test changes in one file first
3. Use browser developer tools to debug
4. Validate HTML at https://validator.w3.org/

DEPLOYING TO WEB:
----------------

Option 1: GitHub Pages
1. Create GitHub repository
2. Upload all files
3. Enable GitHub Pages in settings
4. Your site will be at: username.github.io/repo-name

Option 2: Netlify (Free Hosting)
1. Sign up at netlify.com
2. Drag and drop project folder
3. Site will be live in seconds
4. Custom domain available

Option 3: Traditional Web Hosting
1. Get web hosting (Bluehost, SiteGround, etc.)
2. Upload files via FTP
3. Point domain to hosting
4. Site goes live

MAINTENANCE TIPS:
----------------
1. Regularly update content
2. Test on multiple devices
3. Check for broken links monthly
4. Backup files regularly
5. Keep track of customizations

===============================================

Thank you for using Subtitle Edit Website Template!

For questions or support, please use the contact form
on the website or reach out through GitHub.

Designed & Developed with Excellence
© 2024 Subtitle Edit. All rights reserved.

===============================================
