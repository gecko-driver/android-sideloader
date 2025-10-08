===============================================
    ROOKIE SIDELOADER WEBSITE - README
===============================================

Thank you for using this professional, modern, and responsive multi-page website!
This website is built with HTML, CSS, and JavaScript, inspired by rookiesideloader.com 
but with a unique, cleaner, and more professional design.

===============================================
📁 FILE STRUCTURE
===============================================

Your website includes the following files:

├── index.html          (Home Page)
├── about.html          (About Page)
├── contact.html        (Contact Page)
├── download.html       (Download Page)
├── style.css           (All Styling)
├── script.js           (Interactivity & Animations)
└── README.txt          (This File)

===============================================
🚀 HOW TO RUN THE SITE LOCALLY
===============================================

Method 1: Double-Click
----------------------
Simply double-click on "index.html" to open it in your default web browser.
Navigate between pages using the navigation menu.

Method 2: Using VS Code Live Server (Recommended)
--------------------------------------------------
1. Install "Live Server" extension in VS Code
2. Right-click on "index.html"
3. Select "Open with Live Server"
4. The website will open in your browser with live reload

Method 3: Using Python HTTP Server
-----------------------------------
1. Open terminal/command prompt in the project folder
2. Run: python -m http.server 8000
   (or: python3 -m http.server 8000)
3. Open browser and go to: http://localhost:8000

Method 4: Using Node.js HTTP Server
------------------------------------
1. Install: npm install -g http-server
2. Run: http-server
3. Open browser and go to: http://localhost:8080

===============================================
🎨 HOW TO CHANGE COLORS
===============================================

All colors are defined in "style.css" at the top using CSS variables.
Open style.css and look for the :root section (lines 1-11).

Current Color Palette:
----------------------
--primary-color: #89ABE3;     (Blue - Main brand color)
--secondary-color: #FFFFFF;   (White - Background & text)
--accent-color: #F96167;      (Coral/Red - Call-to-action buttons)
--text-color: #000000;        (Black - Main text)
--text-light: #666666;        (Gray - Secondary text)

To Change Colors:
-----------------
1. Open "style.css"
2. Find the ":root" section at the top
3. Replace the hex color codes with your desired colors
4. Save the file and refresh your browser

Example:
--------
Change primary color to purple:
--primary-color: #9B59B6;

Change accent color to green:
--accent-color: #2ECC71;

===============================================
🔗 HOW TO REPLACE LINKS
===============================================

Google Form Link:
-----------------
Location: contact.html (around line 84)
Find: href="https://docs.google.com/forms/d/e/..."
Replace with your own Google Form link

GitHub Link:
------------
Multiple locations in all HTML files
Find: href="https://github.com/gecko-driver/RookieSideLoader"
Replace with your GitHub repository URL

Download Link:
--------------
Location: download.html (around line 88)
Find: href="https://rookiesideloader.com/download-latest-rookie-side-loader-version/"
Replace with your download page URL

Official Site Link:
-------------------
Multiple locations (index.html, all pages)
Find: href="https://rookiesideloader.com/"
Replace with your official website URL

Keyword Links (for SEO):
------------------------
Located in index.html in the features section:
- Line ~92: "is Rookie Sideloader safe" link
- Line ~97: "how to install Rookie Sideloader" link
- Line ~138: "Rookie Sideloader" link

Replace these with your desired URLs or remove the <a> tags to make them plain text.

===============================================
✏️ HOW TO CHANGE TEXT & KEYWORDS
===============================================

To Change Site Name:
--------------------
1. Search for "Rookie Sideloader" in all HTML files
2. Replace with your desired name
3. Update the logo in navigation (class="logo")

To Change Page Titles:
-----------------------
Each HTML file has a <title> tag in the <head> section.
Example: <title>Rookie Sideloader - iOS Sideloading Made Easy</title>
Replace with your desired page title.

To Change Focus Keywords:
--------------------------
Current keywords naturally included:
- "rookie sideloader"
- "is rookie sideloader safe"
- "how to install rookie sideloader"

These appear in index.html. You can:
1. Find these phrases in index.html
2. Replace with your own keywords
3. Update or remove the links around them

To Add More Content:
--------------------
1. Open the HTML file you want to edit
2. Find the section you want to modify
3. Add your content within the appropriate <div> or <section>
4. Follow the existing structure and classes for consistency

===============================================
📱 RESPONSIVE DESIGN
===============================================

This website is fully responsive and works on:
- 📱 Mobile phones (320px and up)
- 📱 Tablets (768px and up)
- 💻 Laptops (1024px and up)
- 🖥️ Desktop computers (1200px and up)

The navigation automatically converts to a mobile menu (hamburger icon) 
on screens smaller than 768px.

===============================================
🎯 SEO OPTIMIZATION
===============================================

Each page includes:
- Meta descriptions
- Semantic HTML (header, nav, main, section, footer)
- Descriptive alt text for images (if you add images)
- Internal linking structure
- Keyword-optimized content

To Improve SEO Further:
-----------------------
1. Add actual images and include alt text
2. Ensure all links work properly
3. Add more relevant content
4. Use heading hierarchy properly (h1, h2, h3, etc.)
5. Add a sitemap.xml file
6. Add a robots.txt file

===============================================
🛠️ CUSTOMIZATION TIPS
===============================================

Adding Your Logo:
-----------------
1. Replace the text logo in navigation with an image:
   <a href="index.html" class="logo">
       <img src="logo.png" alt="Rookie Sideloader Logo">
   </a>
2. Adjust the logo styling in style.css

Adding Images:
--------------
1. Create an "images" folder
2. Add your images to this folder
3. Reference them in HTML: <img src="images/your-image.jpg" alt="Description">

Changing Fonts:
---------------
1. The site uses "Poppins" from Google Fonts
2. To change: Find the Google Fonts link in <head> section
3. Replace with your desired font
4. Update font-family in style.css (:root or body selector)

Adding More Pages:
------------------
1. Copy an existing HTML file
2. Rename it (e.g., services.html)
3. Update the content
4. Add a link to it in the navigation menu of all pages

===============================================
🔧 TROUBLESHOOTING
===============================================

Problem: Styles not loading
Solution: Ensure style.css is in the same folder as HTML files

Problem: JavaScript not working
Solution: Check that script.js is in the same folder and linked properly

Problem: Mobile menu not working
Solution: Clear browser cache and refresh

Problem: Links not working
Solution: Check that all href attributes have correct URLs

Problem: Colors not changing
Solution: Use Ctrl+Shift+R (or Cmd+Shift+R on Mac) to hard refresh

===============================================
⚡ PERFORMANCE TIPS
===============================================

1. Compress images before adding them
2. Minify CSS and JS for production
3. Use a CDN for hosting
4. Enable browser caching
5. Use lazy loading for images

===============================================
🌐 DEPLOYMENT OPTIONS
===============================================

GitHub Pages (Free):
--------------------
1. Create a GitHub repository
2. Upload all files
3. Go to Settings > Pages
4. Select main branch and save
5. Your site will be live at: username.github.io/repo-name

Netlify (Free):
---------------
1. Sign up at netlify.com
2. Drag and drop your project folder
3. Site will be live instantly with a custom URL

Vercel (Free):
--------------
1. Sign up at vercel.com
2. Import your project
3. Deploy with one click

Traditional Web Hosting:
------------------------
1. Get a hosting plan (Bluehost, HostGator, etc.)
2. Upload files via FTP
3. Point your domain to the hosting

===============================================
📞 SUPPORT & UPDATES
===============================================

For questions or issues:
- Check this README file first
- Review the code comments in HTML/CSS/JS files
- Search for tutorials on specific features
- Refer to official documentation:
  * HTML: developer.mozilla.org/en-US/docs/Web/HTML
  * CSS: developer.mozilla.org/en-US/docs/Web/CSS
  * JavaScript: developer.mozilla.org/en-US/docs/Web/JavaScript

===============================================
✨ FEATURES INCLUDED
===============================================

✅ Fully responsive design
✅ Modern, clean UI/UX
✅ Mobile navigation (hamburger menu)
✅ Smooth scrolling
✅ Scroll animations
✅ Scroll-to-top button
✅ SEO-optimized structure
✅ Accessibility features
✅ Cross-browser compatible
✅ Fast loading performance
✅ Professional color palette
✅ Icon integration (inline SVG)
✅ Footer with social links
✅ Contact form integration (Google Forms)
✅ Download page with system requirements
✅ About page with stats and mission
✅ Professional hero sections

===============================================
📝 VERSION HISTORY
===============================================

Version 1.0 (Current)
---------------------
- Initial release
- 4 pages (Home, About, Contact, Download)
- Fully responsive design
- Modern animations and interactions
- SEO-optimized structure

===============================================
🎉 THANK YOU
===============================================

Thank you for using this website template!
Feel free to customize it to match your brand and requirements.

Designed & Developed with ❤️

For more information, visit: https://rookiesideloader.com/

===============================================
© 2024 Rookie Sideloader. All Rights Reserved.
===============================================
