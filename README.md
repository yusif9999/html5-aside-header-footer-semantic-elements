# Personal CV Page

A one-page online resume built with **HTML5 and CSS only**, no frameworks and no JavaScript.

I built this project to practice HTML5 structural tags (`header`, `aside`, `section`, `article`, `footer`) and to create a clean, printable CV that I can share as a link or download as a PDF.

<!-- Add a screenshot: save it as img/screenshot.png and remove the comment below -->
<!-- ![CV page screenshot](img/screenshot.png) -->

## Features

- **Header** with name, job title and a **Download CV** button that downloads the PDF version
- **Sidebar** (`aside`) with a round profile photo, contact links, skill bars and languages
- **Skill bars** made with two nested `div`s, where the inner width shows the skill level
- **Project cards** (`article`) numbered 01, 02, 03 with **CSS counters**
- **Education table** with a colored header row and row hover effect
- **Two-column layout** built with `float`

## Built With

- HTML5
- CSS3 (with native CSS nesting)
- [Font Awesome](https://fontawesome.com/) for icons

## What I Practiced

| Topic | Where it's used |
|---|---|
| HTML5 structural tags | `header`, `aside`, `section`, `article`, `footer` |
| Float & overflow | Two-column layout; `overflow: auto` keeps containers from collapsing |
| Attribute selectors | Icon colors based on link type: `[href^="mailto"]`, `[href^="tel"]`, `[href^="https"]` |
| CSS counters | `counter-reset`, `counter-increment` and `::before` for project numbers |
| Pseudo-classes | `:hover`, `:last-child`, `:first-child` |
| Tables | `thead`, `tbody`, `border-collapse` and row hover |
| Borders & backgrounds | Round profile photo, skill bars, cards |
| Opacity & cursor | Faded project numbers that get stronger on hover, pointer cursor on cards |
| Download links | The `download` attribute on the PDF link |

## Project Structure

```
personal-cv-page/
├── index.html
├── style.css
├── img/
│   └── profile.svg
└── pdf/
    └── cv.pdf
```

## How to Run

No installation needed.

1. Clone the repository:
   ```bash
   git clone https://github.com/yusif9999/html5-aside-header-footer-semantic-elements.git
   ```
2. Open `index.html` in your browser.

> An internet connection is needed for the Font Awesome icons to load.
>
> When the page is opened directly from your computer, some browsers open the PDF in a new tab instead of downloading it. The download works as expected when the page is served from a real address, such as GitHub Pages.

## Updating the PDF

The PDF does not update automatically when the page changes. To create a new one:

1. Open `index.html` in Chrome or Edge.
2. Press `Ctrl + P` and choose **Save as PDF**.
3. Under **More settings**, turn on **Background graphics** so the colored sidebar is kept.
4. Save it as `pdf/cv.pdf`.

## Possible Improvements

- Make the page responsive with media queries
- Add Google Fonts for better typography
- Add a contact form
- Add real links for each project
