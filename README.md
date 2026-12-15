# Frontend Playground

A collection of small frontend projects by [Anas Zitouny](https://github.com/anaszworks). The gallery brings together interface studies, JavaScript utilities and two separately hosted websites.

[Visit the live gallery](https://anas-projects.netlify.app/)

## Projects in this repository

| Project | What it does | Technologies |
| --- | --- | --- |
| [SoulTravel](projects/demos/soul-travel/) | Travel landing page with a collapsible menu and entrance animations | HTML, CSS, JavaScript, Remix Icon, ScrollReveal |
| [YouTube clone](projects/demos/youtube-clone/) | Recreates a video homepage with sidebar navigation and a thumbnail grid | HTML, CSS, Material Icons |
| [To-do app](projects/demos/todo-app/) | Add, edit, complete and delete tasks | HTML, JavaScript, Tailwind CSS, Font Awesome |
| [Digital clock](projects/demos/digital-clock/) | Displays local time with circular progress indicators | HTML, CSS, JavaScript, SVG |
| [Stopwatch](projects/demos/stopwatch/) | Start, pause and reset an elapsed-time counter | HTML, CSS, JavaScript |
| [Calculator](projects/demos/calculator/) | Enter and evaluate arithmetic expressions | HTML, CSS, JavaScript |

## External projects

The gallery also links to the [responsive books website](https://responsive-book-website-by-anas.netlify.app/) and the [React portfolio](https://66cfb24a29e7904bce10bf00--venerable-starship-b11a62.netlify.app/). Their source code is maintained separately.

## Run locally

Open [projects/index.html](projects/index.html) in a browser, or serve the gallery over HTTP with Python 3.

```sh
git clone https://github.com/anaszworks/frontend-playground.git
cd frontend-playground
python -m http.server 8000 --directory projects
```

Visit [localhost:8000](http://localhost:8000/). No package installation or build step is required. Some demos load fonts, icons and scripts from CDNs and need an internet connection.

## Repository layout

- [projects/](projects/) is the static site root and Netlify publish directory.
- [projects/assets/](projects/assets/) contains the gallery styles, preview images and scripts, including Swiper for the carousel.
- [projects/demos/](projects/demos/) contains the six standalone projects. Each folder has its own `index.html`.
- [projects/_redirects](projects/_redirects) maps legacy Netlify paths to the renamed demos. A basic local file server only serves the new paths.
