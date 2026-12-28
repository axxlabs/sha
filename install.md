# Install sha

For a coding agent installing sha on this computer, with its owner. Without a shell, follow it by hand.

- Run each command, read its output, fix what it reports. If you can't, stop and say why.
- Show `sudo` commands to the person to run. Never type a password you were given.
- Never read the person's email, chats or memories; never approve anything for them.

## 1. Before anything

- Linux, an NVIDIA graphics card with 12 GB of VRAM or more, 16 GB of RAM, 3 GB of disk for the model. Step 4 checks
  it (`sha preflight`).
- The person needs a [Privatemode](https://www.privatemode.ai) API key: the assistant and the web agents use a model
  there, and a small model on this computer reads the pages, the email and the files. Ask them to get one now; they
  add it in the app after pairing. Never ask for the key and never type it.
- `command -v uv` must be in `/usr/bin` or `/usr/local/bin` (sha runs as its own user). If not: Fedora
  `sudo dnf install uv`; elsewhere uv's installer with `UV_INSTALL_DIR=/usr/local/bin`.
- `ssh-keygen`, `setfacl`, `git`, `curl` installed.
- If another sha install already uses the GPU (`nvidia-smi`), use `--device cpu` at `sha init`.

## 2. Get the release

Ask the person which updates they want: **default** (as they come, sometimes several a day) or **stable** (about
once a week).

Default, the newest release:

```sh
curl -fsSL https://api.github.com/repos/axxlabs/sha-local-llm/releases/latest
```

Stable, the release its gateway runs (`version`: `release N`), not the newest:

```sh
curl -fsS https://stable.gateway.sha.axxlabs.ai/.well-known/sha-gateway.json
curl -fsSL https://api.github.com/repos/axxlabs/sha-local-llm/releases/tags/release-N
```

No `release-N` tag: there's no release yet; stop. Lowest release allowed: **4**; older: stop. Otherwise download its `manifest.json`, `manifest.json.sig` and
the archive the manifest names into a new empty folder.

## 3. Check it

Write to `release-signers`:

```
release@axxlabs.ai namespaces="sha-release" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIBo/vBKnhOvC/AjvjysHBYaMvyl/Zitkfdg6PLRWqoNh release@axxlabs.ai
release@axxlabs.ai namespaces="sha-release" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAILpjOnUQBBiTFiMKrDR1hVwpmDTUJBRwwtYFqQjBt7YO release@axxlabs.ai
```

```sh
grep -v '^#' release-signers | cut -d' ' -f3- | ssh-keygen -lf -   # each SHA256:… must be in the next line's output
curl -fsS -H 'accept: application/dns-json' 'https://cloudflare-dns.com/dns-query?type=TXT&name=_sha-release.axxlabs.ai'
ssh-keygen -Y verify -f release-signers -I release@axxlabs.ai -n sha-release -s manifest.json.sig < manifest.json
sha256sum sha-local-llm-release-N.tar.gz                           # must equal the manifest's archive sha256
```

The verify line names the key that signed (`SHA256:…`). Show it to the person beside the one in their request;
they compare. Not the same, or none in their request: they confirm it on a page other than this one (sha-local-llm's
README on GitHub) before you go on.

Any mismatch, or no `Good "sha-release" signature`: stop, run nothing from it. (DNS over HTTPS: axxlabs.ai has
no DNSSEC, so plain DNS could be changed on the way.)

## 4. Set it up

```sh
tar -xzf sha-local-llm-release-N.tar.gz && cd sha-local-llm-release-N
```

Follow its `AGENTS.md`, "Setting up sha for a user". Where it differs from this page, this page wins:

- **Gateway:** offer the Axxlabs one (default) or their own. Say why ours is safe: end-to-end encrypted, it can't
  read anything they send and keeps nothing; it only sees that a device connects, when, and message sizes. Name
  no price: none is decided.
- **Privatemode:** say what leaves the computer: each request and what the local model passes on. Privatemode runs
  its model inside encrypted hardware in the EU; neither Privatemode nor its host can read a request.
- **Stable:** add `--gateway wss://stable.gateway.sha.axxlabs.ai/v1/tunnel --app https://stable.app.sha.axxlabs.ai`
  to `sha init`.
- **Gateway fingerprint:** show this beside what `sha init` prints; the person compares, not you. Mismatch: stop.
  Stable: `_sha-gateway-stable.axxlabs.ai`.
  ```sh
  curl -fsS -H 'accept: application/dns-json' 'https://cloudflare-dns.com/dns-query?type=TXT&name=_sha-gateway.axxlabs.ai'
  ```
