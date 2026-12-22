# Akul Gumudavalli — Portfolio

A responsive, image-free portfolio for GitHub Pages.

## Structure

- `personalPage.html` — portfolio landing page
- `Style.css` — design tokens, responsive layout, light/dark themes, and case-study styles
- `app.js` — mobile navigation, theme toggle, scroll-spy, and contact-form mailto handling
- `work/` — individual project case studies, including the QBDVision internship workflow

## Homepage order

The landing page follows this sequence after the hero: About, Skills, Experience, Projects, then Contact.
- `favicon.svg` — typographic monogram
- `og-card.svg` — typographic Open Graph preview

## Local preview

Open `personalPage.html` in a browser, or serve this directory with any static HTTP server.

## GitHub Pages

The site is static and uses relative paths, so it can be published from the repository under `/PersonalPage/`.

## Contact form

The form validates fields in the browser and prepares an email addressed to the portfolio owner using the visitor's default email application. It does not submit data to a server or store visitor messages.

## Content notes

Project dates and unverified performance figures are intentionally omitted. The 98% result on the Emotion Recognizer case study is qualified with its original test conditions.
