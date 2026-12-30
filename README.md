# Open Source AI

Open Source AI is a lightweight directory for finding open-source AI tools by task. Browse projects, compare their repository licenses, copy a few quick-start commands, and continue to each project’s source on GitHub.

## Browse the directory

The site groups projects into these shelves:

- Run models
- Chat
- Documents
- Coding
- Images
- Audio
- Workflows
- Fine-tuning
- Evaluation
- Vector search

Search the full list by project name or task, or open a category page directly from the homepage.

## Run it locally

There is no build step or package install. From the project directory, run:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Publish with GitHub Pages

In the repository settings, open **Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save. The category links and assets use relative paths so they work under the repository’s GitHub Pages URL.

## Project layout

- `index.html` — homepage, search, filters, quick starts, and the project data
- `*/index.html` — static pages for each category
- `favicon.svg` — browser icon
- `og.jpg` — social preview image
- `sitemap.xml` and `robots.txt` — crawler files

The theme button follows your system appearance until you choose a mode, then remembers your choice in that browser.

## Listings and licenses

Each project card links to its source repository. License labels summarize the repository’s code license; check the repository for the full terms. Model weights, datasets, and bundled third-party components can have separate licenses.

When adding a project, update the `apps` list in `index.html` and the matching category page. Keep the description short, link to the canonical project repository, and verify the license from that repository before committing.
