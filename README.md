# ARAMIS Developer Guide

Courses and practical sessions on **software development with Python**.

The guide is available online: https://www.aramislab.fr/dev-guide/

This repo was generated with the tool [Slidev](https://sli.dev/) for the presentations. Have a look at [this](https://aramislab.fr/dev-presentation) to see what Slidev can do!

It uses [MkDocs](https://www.mkdocs.org/) for the practical sessions.

## Installation

### Install Node.js

Install `Node.js`:
```bash
brew install node@24
```

Check `Node.js` version:
```bash
node -v # must return v24.21.0
```

Check `npm` version:
```bash
npm -v # must return 11.19.0
```

### Install the dependencies

```bash
npm install
```

Install the Python dependencies:

```bash
python3 -m pip install -r requirements-docs.txt
```

## Start the slide show

To open one of your presentation, run:

```bash
npm run dev slides/<x-presentation>.md # for example npm run dev slides/1-introduction.md
```

You can modify the corresponding markdown and view the changes live.

## Build the website

To build the entire website with all your presentations, run:

```bash
npm run site
```

Then, open `http://localhost:3000/dev-guide/`.

The homepage also links to the **practical sessions**, built from Markdown in `pages/`.

## Add a new presentation

Create a markdown file in `slides/`. The name of the file **must start with a number**.

Then, modify `index.html`, which is the homepage, by adding a reference to your new presentation:

```html
    <section class="menu-section" aria-labelledby="slides-heading">
      <h2 id="slides-heading">Slides</h2>
      <div class="menu-grid">
        ...
        <a class="menu-card" href="X-new_presentation/index.html">
          <h3>A new presentation</h3>
          <p>Blabla</p>
        </a>
        ...
      </div>
    </section>
```

## Add a new practical session

Create a markdown file in `pages/`.

Then, modify the `mkdocs.yml` to add your page in the `nav:` section.

```yaml
nav:
  - Home: index.md
  ...
  - Session X: X-new_session.md
```

Then, modify `index.html` by adding a reference to your new practical session:

```html
    <section class="menu-section" aria-labelledby="pages-heading">
      <h2 id="pages-heading">Practical sessions</h2>
      <div class="menu-grid">
        ...
        <a class="menu-card" href="pages/X-new_session/">
          <h3>Session X</h3>
          <p>Blabla</p>
        </a>
        ...
      </div>
    </section>
  </main>
```

