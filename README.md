# Jenny Eriksson – Frontend Developer Portfolio

My personal portfolio, showing the projects I've built and a bit about who I am.

**Live site:** https://jenny97-sv.github.io/

## Pages

- **Projects** (`index.html`): a selection of my frontend projects, each linking to the live version.
- **About** (`pages/About.html`): my background in frontend, programming and audio, plus a bit about me as a person.

## Projects featured

- [Recipe site](https://recept-sidan.netlify.app/): browse recipes and create your own.
- [Task tracker](https://task-tracker-app-42nj.netlify.app/): keep several task lists and update their status.
- [Game programmer portfolio](https://www.erikssonjenny97.com/): my earlier work in game programming.

## Built with

- HTML5
- CSS3 (custom properties, Grid, Flexbox, nesting)
- No frameworks or build step. The site is plain HTML and CSS.

## Design and accessibility

- **Mobile first:** one column on phones, three columns for projects on wider screens (breakpoint at 700px).
- **Skip link** to jump straight to the main content.
- **Semantic HTML:** `header`, `nav`, `main`, `article`, `section` and `footer`.
- **Visible keyboard focus** on links and buttons.
- **Screen reader hints** for links that open in a new tab.
- Decorative SVG icons are hidden from assistive technology.
- The current page is marked with `aria-current="page"` in the navigation.

## Project structure

```
.
├── index.html          # Projects (start page)
├── pages/
│   └── About.html      # About page
├── css/
│   └── style.css       # All styling
└── Assets/             # Images and resume PDF
```

## Running it locally

1. Clone the repository:
   ```bash
   git clone https://github.com/jenny97-sv/<repository-name>.git
   ```
2. Open `index.html` in your browser. No install or build step needed.

For live reload while editing you can use the Live Server extension in VS Code.

## Deployment

The site is hosted on GitHub Pages and updates automatically when changes are pushed to the main branch.

## Contact

- Email: eriksson.jenny97@gmail.com
- LinkedIn: https://www.linkedin.com/in/jenny-eriksson-0ab452223/