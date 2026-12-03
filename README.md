# sha website

The landing page for **sha, a self-hosted assistant**, published with GitHub Pages from `main`.

- `index.html`: the whole page, plain HTML and CSS, no JavaScript. Four sections: the hero (title, the phone
  mock-up, a short paragraph), the diagram, how to install (the one line to give a coding agent), and a form to join the mailing list (it posts to a Google Form; the emails land in its responses).
- `install.md`: the page a person gives their coding agent to install sha (served as raw Markdown, `.nojekyll`).
  It holds the release key's public half; keep it the same as sha-local-llm's `deploy/release-signers`, and the
  fingerprint in the install line (`index.html`) and sha-local-llm's README the same as the everyday key's.
  "Lowest release allowed" is the oldest a new install may start from: raise it after a security fix.
- Don't claim more than the product does: check claims against the code in sha-local-llm and sha-gateway.

The product itself: [sha-local-llm](https://github.com/axxlabs/sha-local-llm) (runs on your computer) and
[sha-gateway](https://github.com/axxlabs/sha-gateway) (relays messages, keeps nothing).
