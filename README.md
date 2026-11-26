# marslan.cs.luc.edu

Personal academic site. Plain HTML, no build step, no JavaScript.

## Editing

Everything lives in `index.html`. Edit it, commit, push to `main`.
GitHub Actions publishes to GitHub Pages within about a minute.

| What | Where in `index.html` |
|---|---|
| Bio, contact list | `<section id="about">` |
| Papers | `<section id="papers">` |
| Posters | `<section id="posters">` |
| Experience, education | `<section id="experience">` |
| Service, awards | `<section id="service">` |
| Sidebar news and recent papers | `<aside>` blocks |
| Colours, type, layout | the `<style>` block in `<head>` |

Photo: `school-pics/profile.png`. Replace the file to change it.

## Adding a paper

Copy an existing `<li>` inside the right `<h3>` group:

```html
<li><a href="PDF_URL">Title</a> [VENUE YEAR]<br>
  <span class="authors"><span class="me">A. Bisharat</span>, Co Author</span>
</li>
```

Add it to the `Recent Papers` `<aside>` too if it should appear in the sidebar.

## Domain

`CNAME` holds the custom domain. Do not delete it: Pages rewrites the
domain setting from this file on every deploy.
