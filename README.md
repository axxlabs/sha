# sha website

The landing page for **sha, a self-hosted assistant**, published with GitHub Pages from `main`.

- `index.html`: the whole page, as a chat with sha in the look of the app (direction F): the hero wordmark, a blank
  page with the welcome line, then one question and answer per section (what it is, why it is private, whether it is
  safe, the computer it needs, how to install, the mailing list, which posts to a Google Form). One inline script
  types each question and fades its answer in as it scrolls into view, fills the context line and runs the Copy
  buttons. With no script, or with reduced motion, the page is the whole chat as text. Nothing loads from a third
  party: no fonts, no libraries.
  The "safe" answer links `security-fable.md`, which is not published yet: don't merge before that is decided.
- `install.md`: the page a person gives their coding agent to install sha (served as raw Markdown, `.nojekyll`).
  It holds the release key's public half; keep it the same as sha-local-llm's `deploy/release-signers`, and the
  fingerprint in the install line (`index.html`) and sha-local-llm's README the same as the everyday key's.
  "Lowest release allowed" is the oldest a new install may start from: raise it after a security fix.
- `android/`: the Android icon pack (`sha-icons.apk`, signed with the key in `~/.config/sha/android-icons.keystore`,
  never committed), the raw icons (`sha-android-icons.zip`, with `gen.py` to remake them) and `preview.png`. A new
  APK needs a new SHA-256 on `android/index.html`.
- Don't claim more than the product does: check claims against the code in sha-local-llm and sha-gateway.

The product itself: [sha-local-llm](https://github.com/axxlabs/sha-local-llm) (runs on your computer) and
[sha-gateway](https://github.com/axxlabs/sha-gateway) (relays messages, keeps nothing).
