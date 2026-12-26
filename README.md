# ps_showcase

Personal portfolio website of **Prachi Sharma**, a Python backend developer.

**Live site:** https://prachisharma.vercel.app/

## About

A one-page static site with these sections: Home, About, Skills, Projects and Contact. It is built with plain HTML and Tailwind CSS, with CSS-only animations and no JavaScript.

The contact form sends messages by email through [FormSubmit](https://formsubmit.co/).

## Built with

- HTML
- Tailwind CSS (built with the Tailwind CLI)
- CSS animations
- Hosted on Vercel

## Project structure

```
ps_showcase/
├── index.html
├── css/
│   ├── input.css      # Tailwind source file
│   └── output.css     # built CSS used by the page
└── assets/
    ├── images/        # profile photo
    └── videos/        # project preview videos
```

## Run locally

Open a terminal in the project folder and start a local server:

```bash
python -m http.server
```

Then open `http://localhost:8000` in your browser.

## Edit the styles

Tailwind classes are written directly in `index.html`. After changing them, rebuild the CSS:

```bash
npx @tailwindcss/cli -i ./css/input.css -o ./css/output.css --minify
```

Use `--watch` in place of `--minify` to rebuild automatically while you work.

## Deploy

The site is deployed on Vercel from this repository. Commit the updated `css/output.css` along with your changes, then push to `main`, and Vercel updates the live site automatically.

```bash
git add .
git commit -m "Update site"
git push
```

## Contact

Find me on [LinkedIn](https://www.linkedin.com/in/prachi-sharma-667061335/) or [Instagram](https://www.instagram.com/prachiisharma.112/), or use the contact form on the site.
