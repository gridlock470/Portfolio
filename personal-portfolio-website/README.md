# Arjun Ahlawat — Personal Portfolio

A responsive, multi-page personal portfolio website built with **HTML5**, **CSS3**, **JavaScript**, and **Bootstrap 5**.

## Pages

| Page | Description |
|------|-------------|
| `index.html` | Home |
| `work.html` | Work / Portfolio index |
| `project-portfolio.html` | Project detail / case study |
| `about.html` | About |
| `contact.html` | Contact form |
| `resume.html` | Resume / CV |
| `thank-you.html` | Contact submission confirmation |
| `404.html` | Custom not-found page |

## Run Locally

1. Extract the ZIP folder.
2. Open the folder in **VS Code**.
3. Open `index.html` in a browser, or use the **VS Code Live Server** extension.
4. An internet connection is required for the Bootstrap and Google Fonts CDN links.

## Contact Form Deployment

The contact form uses **Netlify Forms** markup (`data-netlify="true"`). After deploying:

- Ensure form detection is enabled in Netlify.
- Trigger a new deploy after adding or changing the form.
- Submit a test message on the live site and confirm it appears in Netlify Forms.
- The form redirects to `thank-you.html` after submission.

## 404 Page on Netlify

The included `404.html` is automatically served by Netlify for missing routes.

## Image Placeholders

Search the HTML files for `INSERT IMAGE HERE`. Comments identify where to add images. Keep images in `assets/images/` and use relative paths, for example:

```html
<img src="assets/images/profile.jpg" alt="Portrait of Arjun Ahlawat">
