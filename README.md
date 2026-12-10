# deSEC Labs

Landing page for <https://labs.desec.io/>, published with GitHub Pages.

Plain static HTML and CSS, no build step. To add a project, copy one of the
`<li>` cards in `index.html`.

## Articles, talks, fun, podcasts

- Newest first within each section.
- Each section shows a few picked items; the rest goes into the
  `<details class="more">` fold below them. Update the count in its
  `<summary>` when adding to it.
- Talks with their own video and thumbnail are cards (640×360 JPEG in `img/`);
  other talks are rows inside the fold, like the articles, with a small
  thumbnail in front (320×180 JPEG, `link-media` on the link).
- A recording of a whole session cannot be linked at a timestamp on Zoom, so
  the text says where the talk starts.
- The meta line warns about anything unexpected behind the link: `in German`,
  `paywalled`, `PDF`.
- Files hosted here (such as `papers/`) get the `link-local` class and a `→`.

The pages run no JavaScript: their Content-Security-Policy only allows local
stylesheets and images. That is a choice, not a requirement; to use a script,
add `script-src 'self'` to the policy in both `index.html` and `404.html`.

Because this is the organisation site, every other Pages-enabled repository in
this organisation without its own custom domain is served at
`https://labs.desec.io/<repository>/`.

Preview locally with `python3 -m http.server` and open <http://localhost:8000/>.
