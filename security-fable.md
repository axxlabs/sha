# Security assessment of sha, release 48

- **Assessed by:** Fable, an AI.
- **Date:** 2026-12-28.
- **Release:** 48.
- **Method:** read-only code review of the release's tagged code, plus a few ordinary visitor requests to the
  hosted app and gateway. No live testing beyond that.
- **Note:** sha is in development.

An independent, read-only review of sha at release 48. Code reviewed, at the `release-48` tags: sha-local-llm
`82ce135`, sha-gateway `7d8e3d9`, sha-app `61d78e5`; the website at `eba9338`. The previous assessment was at
release 12 (2026-12-07); its finding numbers (`SA-nn`) are kept here so the two can be compared. Findings new
in this assessment are `SB-nn`.

This is the public version. It is written for people deciding whether to trust sha. A finding that is fixed is
described. A finding that is open is named by what is at risk and what a user can do; the detail that would
help an attacker is left out until it is fixed. A few points rest on material that is not public (the
maintainer's release procedure and how the hosted servers are run) and are given in one line each.

How it was done: six reviewers each read one slice of the code (the computer's install, keys and updater; the
protocol and the gateway; the app; the assistant, its gate and the prompt-injection defences; the browser and
the other tools; the remote-model path, topic tools and scheduled runs). A lead then read the findings ranked
medium again in the code. Claims were checked against the code, not against the documentation. No model was
called, no service was run, and no key, token, vault or conversation was opened. Proofs ran on copied logic
with made-up inputs.

Limits to keep in mind:

- Every finding of the form "text on a page makes the assistant do…" assumes the model follows that text. That
  was not tested.
- The browser and the remote-model proxy that sha uses were not run. Findings that depend on their behaviour
  say so.

Severity: **critical** (anyone, remotely, no conditions), **high** (a likely attacker reaches a person's data,
acts in their name, or chooses the code people run), **medium** (needs a further condition, or hits
availability or one layer of defence), **low**, **info**.

---

## 1. Summary

**Open: 0 critical, 0 high, 15 medium, 34 low. Since release 12: 5 findings fixed, 3 no longer apply, 5 changed
for the better with a part left.**

No reviewer found a way for a stranger, the gateway or a web page to read a person's messages, forge one, join
a pairing, or choose the code a computer runs.

**What holds**

- **End-to-end encryption.** Pairing binds to the secret in the QR code, which the gateway never sees. The
  gateway relays ciphertext and keeps nothing. Only devices on the computer's own list are accepted.
- **Updates.** A computer installs only a release signed by a release key it already trusts, and never goes
  back to an older one. The hosted app and gateway build only signed releases.
- **Data at rest.** Everything sha stores is encrypted with a key sealed to the computer.
- **Approvals.** One place in the code decides what needs a card. A card is built by code from what will
  really run, cannot be edited, and can be answered only from the person's own device. By default sha asks
  before it sends an email, a message, changes a calendar or a file, types into a page, searches, opens an
  address that nothing showed it, or makes a schedule.
- **The app.** No path was found for outside text to run as script in the app. Its storage is encrypted.
- **Prompt-injection defences (new).** Outside content is read by a small model on the computer before the
  assistant sees it. When it finds text addressed to an AI, sha says so and shows a card with the words found.
  That card shows only words the page really holds. Only the person can blacklist a page or a site. If the
  reader fails, nothing is passed on. No image from outside content reaches any model.
- **The remote model (new).** The assistant uses a model at Privatemode through a proxy on the computer that
  verifies the service before sending. There is one such path and no fallback to another provider. See "What a
  user should know" for what leaves the computer.

**What does not hold yet**

1. **A page that fools the assistant can still do some things with no card**: open addresses a page showed,
   click on sites where the person is signed in (a button that buys or deletes is not always recognised, SA-08),
   and save a note for later (SB-15). Two optional settings, off by default, widen this (SB-03, SB-09).
2. **The assistant's browser is kept away from the home network by application code only** (SA-10).
3. **The gateway can make the app forget its pairing** (SA-11), and the hosted gateway can be made unavailable
   by one determined party (SB-04). Neither exposes data.
4. **The supply chain has soft spots**: some build steps fetch code that the signed release does not fix
   (SA-09), the release keys are software keys (SA-15), and files from outside are parsed in the process that
   holds the keys (SA-14).

**What a user should do**

- Leave **"Open websites to read without asking"** and **"Create schedules without asking"** off unless you
  accept the wider risk described under SB-03 and SB-09.
- Use **"Always allow"** sparingly: it can cover more than the one card showed (SA-06).
- Read each card. On sites where you are signed in to something that can spend money or delete things, prefer
  to do that step yourself.
- When sha says a page or message "held text addressed to an AI", treat what follows in that topic with care.
- Keep the computer sha runs on to people you trust: its administrator can read the data, and every member of
  a household can change household-wide settings.
- If you pair a device with a different computer, or hand a phone on, clear the app's site data in the browser
  as well as using Unpair (SA-30).
- Before a first install, compare the release key's fingerprint from two places, as the install guide says.

**What a user should know about the remote model**

- What sha stores stays on the computer, encrypted. But each request to the assistant sends the conversation
  of that topic to the model, and with it whatever the assistant read to answer: extracts of mail, calendar,
  files and chats, saved notes, and photos you attach. The proxy encrypts this to the verified service.
- Privatemode still sees who is asking (the account of the key), from which address, when, and how much.
- There is no spending limit inside sha (SB-10). Set one with the provider if it offers it, and watch
  schedules that run often.

---

## 2. Threat model

### What is protected

- Confidentiality of a person's messages, notes, mail, calendar, files and browser sign-ins.
- Integrity: nothing is sent, changed, bought or approved in their name without a card they saw; the action
  that runs is the one the card showed.
- The code people run: the release on the computer, the app each device loads, the gateway.
- Availability: sha answers, pairing works, updates arrive.

### Attackers

| # | Attacker | Controls | Main findings |
|---|---|---|---|
| A1 | Outside content: a web page, email, invite, file, chat message, search result | Text, links, titles and frames that a model or the browser reads | SA-01, 06, 08, 10, 14, 24; SB-01, 02, 03, 09, 15 |
| A2 | A compromised or malicious gateway | Frames outside the encryption, timing, close codes, the release number it announces | SA-11, 26, 31 |
| A3 | A network attacker | Packets, DNS | SA-26; TLS and pins otherwise hold |
| A4 | Anyone on the internet, no account | Connections to the hosted gateway | SB-04, SA-28 |
| A5 | Write access to a public repository or a package registry, without a release key | Branches, package versions | SA-09, 16, 29; SB-05 |
| A6 | A stolen release key | Signatures | SA-15, 31 |
| A7 | Another member of the household | Their own paired device | SA-20; SB-07, 08, 13 |
| A8 | A stolen unlocked phone | The device's keys and stored messages | SA-30; accepted in part |
| A9 | A compromised container on the computer | Its mounts and networks | SA-10, 21, 25 |
| A10 | A local account on the computer | Files it can write | SA-21 |

### Trust boundaries

1. **Outside content to the models.** Text of pages, mail and results is data. Defences: the reader, flags,
   marker neutralisation, and above all the gate, which does not depend on what a model says.
2. **Model to the world: the gate and the card.**
3. **Device to computer: the end-to-end channel.**
4. **Gateway to both ends.** Not trusted for content. Trusted for delivery and for the release number
   computers follow.
5. **App origin to the device.** Trusted on every load (an accepted risk).
6. **Release channel to the computer and the servers.** Signed releases.
7. **Computer to the remote model.** Through the verifying proxy.
8. **Containers to the host, and the service account to root.**
9. **Household members to each other** inside one computer.

---

## 3. Findings

### Fixed since release 12

- **SA-07 · Limits on the hosted gateway.** Fixed: limits count a source, a failed pairing guess costs only its
  source, and connections have a maximum for each source and in total. A wider form remains (SB-04).
- **SA-12 · Text reaching the model with the person's rank.** Fixed: saved notes are no longer placed in every
  prompt, and summaries and briefs are neutralised. A smaller form remains (SB-02, SB-14).
- **SA-17 · The app saving its encryption state out of order.** Fixed: one queue writes it.
- **SA-18 · A tapped quick reply giving an address the person's rank.** Fixed: a tapped reply is marked and
  gives no address that rank.
- **SA-27 · One slow device stalling its computer; the notification relay taking any key.** Fixed: sends to a
  device time out, and only a paired computer can send notifications.

### No longer applies

- **SA-13 · The sign-in tool.** Removed. The assistant no longer types sign-in details; the person types them
  in the app's browser panel, after a card that names the site.
- **SA-12, the image part.** No image from outside content reaches any model now.
- **SA-06, the edited-recipients part.** Cards can no longer be edited.

### Changed for the better, part left

- **SA-08 · A button that commits, pressed with no card.** Clicks by screen position are gone. Still open: see
  Medium.
- **SA-22 · Secret values in what the model reads.** Fields are now hidden by their type, and hidden when in
  doubt. Still open in part (SB-18).
- **SA-23 · Disguised markers.** Invisible characters and look-alike letters are handled. Some forms still pass.
- **SA-25 · Container hardening.** The browser now drops its privileges before it starts. Other differences
  from the design remain.
- **SA-36 · Runs holding each other up.** A waiting card now holds only its own topic. See SB-23.

### Medium (open)

Each is named by what is at risk. The condition an attacker needs comes first.

- **SA-11 · The gateway can make the app delete its pairing.** Needs: control of the gateway. Risk: devices
  must be paired again; unsent messages are lost. No data is exposed. You can: pair again.
- **SA-10 · The browser's separation from the home network is in application code only.** Needs: a hostile
  page that sha's browser opens. Risk: that page may be able to send requests to devices on the home network.
  You can: keep devices on your network protected by their own passwords.
- **SB-01 · The remote-model proxy is on the same internal network as the browser.** Needs: the same. Risk:
  use of your Privatemode key at your cost; no data. Not confirmed: the browser's own rules may already stop
  it.
- **SA-08 · A button that commits can be activated with no card** in some cases. Needs: a page that fools the
  assistant, on a site where you are signed in. Risk: a purchase, a deletion or a confirmation in your name.
  You can: do such steps yourself on sites that hold money or important data.
- **SB-02 · Some lines that sha's own code writes around what the reader extracted carry text from the page or
  message unchanged**, and the models are told to treat them as facts. Needs: a page, or anyone who can send
  you an email or share a file. Risk: text addressed to the AI arrives with more standing than it should, with
  no flag. What the model then does still meets the gate and its cards.
- **SB-03 · With "Open websites to read without asking" on, an address the assistant writes itself opens with
  no card.** Needs: the setting on, and a page that fools the assistant. Risk: what the assistant read can
  leave inside an address. You can: leave the setting off (the default).
- **SA-01, SA-24 · What counts as "an address a page showed" is too wide** in two ways. Needs: searches allowed
  with no card (SA-01), or nothing more (SA-24). Risk: an address opens with no card when it should have
  asked.
- **SA-06 · "Always allow" can cover more than the card showed** for two kinds of action. Needs: you ticked it
  once in that topic. You can: tick it rarely.
- **SA-09 · Some build steps fetch code that the signed release does not fix.** Needs: control of a package
  that those steps fetch. Risk: unsigned code on computers at an update, or in the gateway.
- **SA-14 · Pages, PDFs and images from outside are parsed in the process that holds the keys.** Needs: a flaw
  in one of those parsers. None is claimed.
- **SA-15 · The release keys are software keys**, and one of two is enough to sign.
- **SB-04 · The hosted gateway can be filled by one determined party.** Risk: new pairings or connections are
  refused for a time. No data.
- **SB-05 · On the hosted app server, a test build can affect the production service indirectly.** Needs: the
  right to change the app's public source, without a release key. Risk: to the hosted service itself, and
  delayed releases. It cannot put code on the production app directly: that is built only from signed
  releases.
- **SA-16 · The hosted servers are set up from unsigned source, by an account with full rights on them.** How
  the servers are run beyond the public files is not described here.

### Low (open)

Named briefly; none exposes data to a stranger on its own.

- **Household.** A paired device can stop the computer's service for everyone with a malformed message (SB-07)
  or drop its connection at each notification (SB-08). Any member can replace the household's Privatemode key
  (SB-13). Pairing does not prove a device's signing key is new (SA-20). Any device has every power of its
  account (SA-34).
- **Schedules and cost.** With "Create schedules without asking" on, an unattended run can change its own
  schedule (SB-09). No spending limit (SB-10). Editing a schedule's words from the app does not work at this
  release; Stop and Delete do (SB-12). One oversized result can make a topic unusable; unattended cards never
  expire (SB-23).
- **Injection defences.** A flag can be lost when the reader's reply is cut short or formatted unusually
  (SB-16). A blacklist entry is literal, so a nearby address is not covered, and blacklisting a flagged search
  result as a site can block all searching until the entry is removed in Security (SB-17). Mail, chats, files
  and calendar get the warning line but no card yet. The assistant can save a note with no card, and later
  topics read it (SB-15). Text from earlier conversations comes back with weak marking of who said it (SB-14).
  Some disguised markers pass (SA-23).
- **Browser.** A secret you type on a page can, for some kinds of field, be read by the model afterwards
  (SB-18). Two small gaps in the address checks (SB-26). A page can, in one case, have a public post treated as
  ordinary typing on a site you trusted for typing (SB-06). A WhatsApp recipient is matched by display name
  (SB-24). A spreadsheet formula filter is incomplete (SA-38).
- **App.** Pairing with a different computer keeps unsent messages, and Unpair while offline does not tell the
  computer (SA-30). A link in an answer can show one address and open another (SA-19). Two tabs can overlap
  for a moment (SB-19). A web page's alert is shown in the app's own style (SB-20). A bad cached file would
  outlive a server compromise until the next release (SB-21).
- **Data at rest.** Deleting a topic leaves its working records, encrypted, until history is cleared (SB-11).
  An export contains account tokens unencrypted and is not cleaned up (SA-32). No protection against an older
  copy of a stored file being put back (SA-37).
- **Computer and updates.** Some administrator steps act on files a less trusted account can write (SA-21).
  Container settings differ from the design (SA-25). The gateway decides when computers update, though only to
  a signed, newer release (SA-31). The gateway's key proof is not bound to the session (SA-26). The release
  procedure runs other code while the signing key is unlocked (SB-22). The first install trusts the website
  and one other place (SA-29). Problem reports have a small shared budget (SA-28). One library's logging is
  not silenced (SA-33).

### Info

- **SB-25 · The website's wording.** "Your data stays on your computer" is true of what is stored. What the
  assistant reads to answer a request goes to the remote model with that request (see the summary).
- **SB-27 · The household's name** is sent to the gateway at each connection; the gateway's code does not keep
  it.
- **SA-35 · Encryption details.** Limits on skipped messages are now bounded in total and by age. The
  post-quantum part does not rotate its keys (an accepted risk).

---

## 4. What is done well

Each point was confirmed in code.

- **Pairing.** The exchange binds every public value and the QR secret; the proof is compared in constant
  time; a failed proof closes the code; one code admits one device. The app requires an encrypted connection,
  checks the fingerprint, asks for a button press, and warns on a different computer.
- **Encryption of messages.** Decryption works on a copy and commits only on success; used keys are deleted;
  state is saved before a send and after an accept. The app and the computer match each other.
- **Devices.** Only the computer's own list admits a device. A new device alerts the account's other devices.
  No path was found from one household member's device to another member's data.
- **Gateway.** Keeps state in memory only, logs no identifiers, checks signatures before anything else, has
  strict message formats and per-source limits, and runs in a locked-down container.
- **Updater.** Signature before parsing, the release number bound, the download's hash checked, safe
  extraction, never older or the same, and a rollback that never moves encryption state back. The hosted app
  and gateway build only signed releases bound to their repository and number.
- **The reader's model file.** Its hash is inside the signed release, and the download is checked whole before
  it is used.
- **Stored data.** A key per file, authenticated encryption, unencrypted data refused, the main key sealed to
  the computer's hardware, and a root helper with one exact permitted command.
- **Gate and cards.** One function decides; cards come from code and real arguments; decline and stop mean not
  done. The assistant itself has no web tool, and the web agents have no tool for the person's accounts.
- **Reader, flag, blacklist.** Quotes on the injection card are checked against the page; only the person
  changes the blacklist; no tool can; a reader failure passes nothing on.
- **Remote model.** One path through a verifying proxy whose image is pinned; no fallback; the key encrypted
  at rest and never sent to a device or a log; prompts are not logged.
- **Topic tools and schedules.** Scoped to the account; runs are separate per account and topic; a schedule
  shows a card by default and a run cannot widen its own permissions.
- **Browser.** The assistant cannot type sign-in details; what the person types never enters a result or the
  history; the browser's sandbox is on; its code-running and upload tools are refused.
- **App.** One guarded place renders formatted text, with raw HTML and images off; everything else is plain
  text; a strict content policy, confirmed on the live hosts; encrypted storage; notification text is fixed or
  decrypted on the device; a pinned build.
- **No model-controlled code.** Nothing on the computer evaluates text from a model as code.

---

## 5. Not covered

- **Model behaviour.** No prompt was sent. Whether the reader flags a given injection, or the assistant obeys
  one, is untested.
- **The pinned browser and the Privatemode proxy.** Neither was run or examined inside. What the proxy
  verifies, and that it refuses when verification fails, is taken from its maker's description.
- **Live systems.** Apart from a few visitor requests (response headers, the published version, no directory
  listings), the hosted servers were not examined. No running computer was inspected.
- **Credentials.** No key, token or vault was opened.
- **Dependencies.** Versions are fixed in lock files; known flaws were not looked up, and package contents
  were not audited.
- **Code read in part only.** Some reading and listing code of the mail, calendar, files and chat tools, older
  storage migrations, the app's stylesheet, and the website's Android page.
- **Browser behaviour** in two timing cases (SA-30, SB-19).
- **External review of the encryption design** (an accepted risk). This was a comparison of code with the
  design, not a cryptographic proof.
