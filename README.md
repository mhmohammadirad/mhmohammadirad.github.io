# Mohammad Rad — Personal Portfolio

A static personal portfolio for Mohammad Rad, a Data Engineer at Nokia with experience in data engineering, industrial analytics, and applied machine learning.

The site uses the Bootstrap 4 resume template structure with a custom dark theme and responsive project cards.

## View the portfolio

- Live portfolio: https://mhmohammadirad.github.io/
- LinkedIn: https://www.linkedin.com/in/mohammadrad/
- GitHub: https://github.com/mhmohammadirad

## Project structure

- `index.html` — page content, navigation, profile, experience, education, skills, projects, and honors
- `css/resume.css` — readable compiled stylesheet
- `css/resume.min.css` — stylesheet loaded by the browser
- `scss/` — editable Sass source files
- `img/profile.jpg` — profile image
- `favicon.svg` — minimal MR browser-tab icon
- `js/` — navigation and scrolling behavior
- `vendor/` — local Bootstrap, jQuery, Font Awesome, Devicons, and Simple Line Icons files

## Local preview

Open `index.html` directly in a browser, or run a local static server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Styling

The browser loads `css/resume.min.css`. When editing Sass files, rebuild the compiled and minified stylesheets so the browser-facing files stay synchronized.

The project includes the original Gulp workflow:

```bash
npm install
gulp
```

The current styling is maintained in:

- `scss/_global.scss` — page typography, text, and background colors
- `scss/_bootstrap-overrides.scss` — navigation and link colors
- `scss/_resume-item.scss` — sections and project cards
- `scss/_variables.scss` — primary color token

## Updating content

Most portfolio content is maintained directly in `index.html`.

To add another project, copy one of the existing `<article class="project-card">` blocks and update:

- Project title
- Description
- Technology tags
- GitHub link

Keep project descriptions and links factual and supported by the corresponding repository or CV.

## License

The original template is based on Start Bootstrap Resume and is released under the MIT License. See `LICENSE`.
