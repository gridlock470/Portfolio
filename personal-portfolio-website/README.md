# Personal Portfolio Website — Arjun Ahlawat

A responsive, multi-page personal portfolio built with HTML5, CSS3, JavaScript and Bootstrap 5.

## Pages
- `index.html` — Home
- `work.html` — Work / Portfolio index
- `project-portfolio.html` — Project detail / case study
- `about.html` — About
- `contact.html` — Contact form
- `resume.html` — Resume / CV
- `thank-you.html` — Contact submission confirmation
- `404.html` — Custom not-found page

## Run locally
1. Extract the ZIP folder.
2. Open the folder in VS Code.
3. Open `index.html` in a browser, or use the VS Code Live Server extension.
4. Internet access is needed for the Bootstrap and Google Fonts CDN links.

## Before submitting / publishing
1. Replace all `INSERT IMAGE HERE` comments or visual placeholders with your own images/screenshots.
2. Add your final résumé PDF at `assets/docs/Arjun-Ahlawat-Resume.pdf`.
3. Replace the LinkedIn placeholder URL with your actual profile.
4. Verify every personal detail, skill and project description.
5. Update the sample project descriptions with final, accurate implementation details.
6. Test all pages at mobile, tablet and desktop widths.
7. Test the contact form after deploying to Netlify. Netlify Forms are not processed by simply opening the HTML file locally.
8. Connect the GitHub repository to Netlify and publish the site.

## Contact form deployment
The contact form uses Netlify Forms markup (`data-netlify="true"`). After deploying:
- Ensure form detection is enabled in Netlify.
- Trigger a new deploy after adding or changing the form.
- Submit a test message on the live site and confirm it appears in Netlify Forms.
- The form redirects to `thank-you.html`.

## 404 page on Netlify
The included `404.html` is automatically used by Netlify for missing routes.

## Image placeholders
Search the HTML files for `INSERT IMAGE HERE`. Comments identify where to add images. Keep images in `assets/images/` and use relative paths such as:
`<img src="assets/images/profile.jpg" alt="Portrait of Arjun Ahlawat">`

## Project source
The report lists the repository: https://github.com/gridlock470/Portfolio
