# RYL Dashboard - UI Template

A static eight-page admin dashboard UI template built with HTML and hand-written CSS.

## Overview

This project is a front-end dashboard template branded "RYL". It includes a shared sidebar/top-bar shell and separate pages for a dashboard overview, courses, files, friends, plans, profile, projects, and settings. The UI is made entirely of HTML and CSS with no backend, routing library, or JavaScript interactions; navigation works through ordinary links between the HTML files.

The content is sample dashboard data (statistics, tasks, projects, news, and profile details) intended as a visual starting point.

## Pages

| File | Page | Highlights |
| --- | --- | --- |
| `index.html` | Dashboard | Quick draft, yearly targets, ticket statistics, latest news, tasks, uploads, project progress, reminders, latest post |
| `courses.html` | Courses | Course cards/table layout |
| `files.html` | Files | File listings and file statistics |
| `freinds.html` | Friends | Friends/contacts grid (filename spelled `freinds.html`) |
| `plans.html` | Plans | Plan cards and comparison layout |
| `profile.html` | Profile | Profile overview, skills, and latest activities |
| `projects.html` | Projects | Project cards and progress/status UI |
| `settings.html` | Settings | Site control, general/security/social info, widgets control, backup manager |

## Features

- Persistent sidebar navigation linking all eight pages
- Top bar with search, notifications, and profile controls
- Dashboard cards, tables, lists, progress bars, toggle-style controls, and status chips
- Profile, settings, plans, projects, and file-management page layouts
- Custom CSS framework/utilities (`CSS/freamwork.css`), reset (`CSS/normalise.css`), and page styles (`CSS/style.css`)
- Local images, icons, and webfonts, plus a Font Awesome CDN stylesheet
- Responsive layout rules and CSS custom properties for theme colors

The controls and forms are presentational only; they do not save data or connect to an API.

## Tech stack

- HTML5, CSS3
- Font Awesome (local assets and CDN stylesheet)
- No JavaScript framework, package manager, or build step

## Project structure

```text
U.I.-Template/
|-- index.html          Dashboard
|-- courses.html        Courses page
|-- files.html          Files page
|-- freinds.html        Friends page
|-- plans.html          Plans page
|-- profile.html        Profile page
|-- projects.html       Projects page
|-- settings.html       Settings page
|-- CSS/                all.min.css, freamwork.css, normalise.css, style.css
|-- imgs/               Dashboard, course, file, friend, and project images
`-- webfonts/           Font files
```

## Getting started

1. Open `index.html` in a modern browser.
2. Use the sidebar to move between the eight pages.
3. For icons that reference the CDN stylesheet, keep an internet connection available; local assets cover the rest of the template.

No install, build, or server command is required.

## Customization

- Edit page content in the corresponding HTML file.
- Change theme colors via the `:root` custom properties in `CSS/style.css`, and adjust layout utilities in `CSS/freamwork.css`.
- Replace images in `imgs/` and update the paths in each HTML page.
- Add JavaScript and a backend only when you are ready to replace the static sample data and controls with real behavior.

## License

No license file is included. This repository is a front-end practice/template project with demo branding, copy, and third-party assets. Any material derived from a tutorial or third-party template, as well as bundled libraries, fonts, icons, and images, remains subject to its original terms.
