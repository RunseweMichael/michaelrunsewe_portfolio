# Michael Runsewe — Portfolio

Premium dark/lime portfolio with curtain intro, code-to-website hero animation,
light/dark toggle, project case studies, testimonials, and CV downloads.

## Run locally
Open `index.html` in a browser, or serve it:
`python3 -m http.server 8000` then visit http://localhost:8000

## Deploy on Vercel
1. Push this folder to a GitHub repository (index.html at the repo root).
2. On vercel.com, Add New Project and import the repository.
3. Framework Preset: Other. No build command. Output directory: leave default/root.
4. Deploy. Every push to the main branch redeploys automatically.

## Editing
Everything is in the single `index.html` file (HTML, CSS in the style block,
JavaScript at the end of body). Images and CV PDFs are embedded in the file,
so it works standalone with no asset folder.
