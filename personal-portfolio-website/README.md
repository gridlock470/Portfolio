# Arjun Ahlawat — Personal Portfolio

A responsive, multi-page personal portfolio website built with **HTML5**, **CSS3**, **JavaScript**, and **Bootstrap 5**.

**Live site:** Hosted on Netlify — _[insert your Netlify URL, e.g. https://arjunahlawat.netlify.app]_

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

## Deployment

This site is deployed and available on **Netlify**. The contact form and custom 404 page both rely on Netlify's built-in features.

### Contact Form

The contact form uses **Netlify Forms** markup (`data-netlify="true"`). After deploying:

- Ensure form detection is enabled in Netlify.
- Trigger a new deploy after adding or changing the form.
- Submit a test message on the live site and confirm it appears in Netlify Forms.
- The form redirects to `thank-you.html` after submission.

### 404 Page

The included `404.html` is automatically served by Netlify for missing routes.

## Project Source

Repository: [https://github.com/gridlock470/Portfolio](https://github.com/gridlock470/Portfolio)
