# Yang Liu's homepage

Research homepage for Yang Liu, a Ph.D. student in Computer Science at Bocconi University.

## Update the content

Edit [`_data/homepage.yml`](_data/homepage.yml) locally or with GitHub's file editor. It contains the biography, contact links, research topics, publications, education, and personal details. Use Markdown links in `bio` and `about`.

To add a publication, insert an entry under `publications`. Papers appear in the order listed.

```yaml
  - title: "My Paper: A Subtitle"
    authors: [Y. Liu, A. Coauthor]
    venue: Conference Name
    year: 2027
    links:
      - label: Paper
        url: https://example.org/paper
      - label: Slides (PDF)
        url: /static/slides/my-paper-2027.pdf
    award: Best Paper Award
```

Omit `links` and `award` when they don't apply. To add a notice to a paper, follow the Cavern entry's `note` example. Quote YAML titles containing a colon followed by a space.

For inline math in a title, use LaTeX delimiters such as `\(\mathbb{Z}_{2^n}\)`. Put the title in single YAML quotes to preserve the backslashes. MathJax renders the expression in the browser.

Put presentation PDFs under `static/slides/` and add a link with a URL starting with `/static/slides/`, as shown above.

To change the portrait, add the new image under `static/assets/img/` and update its path, description, and dimensions in the YAML file.

## Preview and publish

With Jekyll installed, run `jekyll serve` in the repository root and open <http://localhost:4000>. Jekyll renders the YAML into HTML. Edit `index.html` for layout changes and `static/css/homepage.css` for visual changes.

GitHub Pages builds the site from the publishing branch. If configuring Pages for the first time, select **Deploy from a branch** in **Settings > Pages**, then choose the branch and its **/ (root)** folder. Content edits go live after the updated branch deploys.
