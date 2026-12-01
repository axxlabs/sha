# Install sha

This page is for a **coding agent** (Claude Code or another agent that can run commands) installing sha, a
self-hosted assistant, on the computer it's running on, together with the person who owns it. A chat-only
assistant can't run these commands; then this page is a checklist to follow by hand.

Rules for the agent:
- Run each command, read its output, and fix what it reports before going on. If something can't be fixed,
  stop and tell the person why.
- Anything needing `sudo` is shown to the person to run themselves. Never type a password you were given.
- Never read, print or send the person's email, chats or memories, and never approve anything on their behalf.

sha needs: Linux with systemd 256 or later, an NVIDIA GPU with 16 GB of memory, 32 GB of RAM and about 30 GB
of free disk. The source is at https://github.com/axxlabs/sha-local-llm (AGPL-3.0).

## 0. Tools sha's own user will need

sha runs as its own system user, so `uv` (https://docs.astral.sh/uv/) must be installed **for all users**, in
`/usr/bin` or `/usr/local/bin`, not only in the person's home folder (`~/.local/bin`, `~/.cargo/bin`): check with
`command -v uv`. If it isn't, show the person the command and let them run it: Fedora `sudo dnf install uv`;
elsewhere the official installer with `UV_INSTALL_DIR=/usr/local/bin`. `ssh-keygen` (OpenSSH), `setfacl` (acl),
`git` and `curl` are needed too.

**The gateway.** When the guide asks which gateway to use, offer the one Axxlabs hosts (the default) or hosting
their own, and say why the hosted one is safe to use: messages are end-to-end encrypted between their devices
and this computer, so the gateway can't read anything they send and keeps none of it (it does see that a device
is connected, when, and how big each message is). **Don't name a price**: none is decided, whatever an older
release's guide says.

The hosted gateway's key fingerprint is in DNS: `dig +short TXT _sha-gateway.axxlabs.ai`. Show it to the
person next to what `sha init` prints; they compare, not you. A mismatch means stop.

If this computer already runs another sha install (for example a developer's, under their own login) that uses
the GPU, this one needs `--device cpu` at `sha init`: one model fills a 16 GB card. `nvidia-smi` shows what's
using it.

## 1. Find the newest release

```sh
curl -fsSL https://api.github.com/repos/axxlabs/sha-local-llm/releases/latest
```

Its `tag_name` is `release-N`. If the request fails with 404, or there's no `release-N`, there is **no release
of sha yet**: tell the person, and stop.

Make a new, empty folder (for example `~/sha-install`) and download into it the release's three files (their
`browser_download_url`s): `manifest.json`, `manifest.json.sig`, and the archive `manifest.json` names
(`sha-local-llm-release-N.tar.gz`).

## 2. Check it before running anything from it

Releases are signed with the Axxlabs release keys. Write these lines to `release-signers` in that folder:

```
release@axxlabs.ai namespaces="sha-release" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIBo/vBKnhOvC/AjvjysHBYaMvyl/Zitkfdg6PLRWqoNh release@axxlabs.ai
release@axxlabs.ai namespaces="sha-release" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAILpjOnUQBBiTFiMKrDR1hVwpmDTUJBRwwtYFqQjBt7YO release@axxlabs.ai
```

First check the keys against a second source, the DNS record `_sha-release.axxlabs.ai` (it isn't hosted where
this page is):

```sh
grep -v '^#' release-signers | cut -d' ' -f3- | ssh-keygen -lf -
dig +short TXT _sha-release.axxlabs.ai      # or: host -t TXT _sha-release.axxlabs.ai
```

Every `SHA256:…` fingerprint the first command prints must appear in the record. Then check the release:

```sh
ssh-keygen -Y verify -f release-signers -I release@axxlabs.ai -n sha-release -s manifest.json.sig < manifest.json
sha256sum sha-local-llm-release-N.tar.gz
```

The first must say `Good "sha-release" signature for release@axxlabs.ai`; the second must print the `sha256`
in `manifest.json`'s `archive`. If a fingerprint is missing from the record or either check fails, **stop**:
tell the person the download can't be trusted, and run nothing from it.

## 3. Unpack and follow its own guide

```sh
tar -xzf sha-local-llm-release-N.tar.gz
cd sha-local-llm-release-N
```

Then follow `AGENTS.md` in that folder, section "Setting up sha for a user", from step 1. It checks the
machine, sets up sha's own system user (one `sudo` command for the person), asks the person a few questions
(the gateway, the household's name and timezone, automatic updates), downloads the model and pairs their
phone.
