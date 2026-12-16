# TuLV - DevSecOps Engineer Portfolio

Personal portfolio website of **TuLV**, a DevSecOps Engineer.

- Live site: [luutu185.github.io](https://luutu185.github.io)
- Content: About, Resume (education, certificates, professional experience), Skills, Services, Contact

## Tech stack

Static site built on top of the [iPortfolio](https://bootstrapmade.com/iportfolio-bootstrap-portfolio-websites-template/) Bootstrap template by [BootstrapMade](https://bootstrapmade.com/) (see [`Readme.txt`](./Readme.txt) and [`changelog.txt`](./changelog.txt) for template licensing/version info), customized with:

- HTML5, CSS3 (Bootstrap 4)
- Vendor libraries in [`assets/vendor`](./assets/vendor) (AOS, Typed.js, Owl Carousel, Isotope, Venobox, etc.)
- Contact form backend in [`forms/contact.php`](./forms/contact.php)

## Local preview

No build step is required. Serve the folder with any static file server, for example:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080/index.html`.

## Deployment

The site is deployed via GitHub Pages directly from this repository.