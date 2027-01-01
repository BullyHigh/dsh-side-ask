# Side ask (侧边提问)

[English](README.md) | [中文](README.zh.md)

Ask a read-only side question about the current conversation while that
conversation keeps working. The side question runs in its own session, shown in
a right-sidebar tab. The tab opens below an inherited-history divider: the
copied history is folded out of view (the model still carries the whole
conversation, including a turn that is still running), and the main composer's
unsent draft comes along. Closing the tab stops and archives the side session.

A DSH plugin bundle (`dsh.bundle`) for DeepSeek Harness 0.3.0-rc.4 and newer
0.3.x. No dependencies, no build step: the package ships the finished Host and
browser halves.

## Install

- **Desktop app** — open **Plugins**, choose **Add plugin** (or the arrow →
  **Install a third-party plugin**), and paste `github:BullyHigh/dsh-side-ask`.
  The Desktop profile is managed by the app, so the CLI cannot install into it.

- **CLI** — for a web or npm-style profile, name the profile you run:

  ```sh
  dsh plugin --profile web add github:BullyHigh/dsh-side-ask
  ```

- **Tarball** — download the `dsh-side-ask-<version>.tgz` asset from
  [Releases](https://github.com/BullyHigh/dsh-side-ask/releases) and pick the
  file in **Add plugin** (CLI: `dsh plugin --profile <name> add
  /absolute/path/dsh-side-ask-<version>.tgz`).

- **Source folder** — point **Add plugin** at a clone of this repository; that
  installs a link, so keep the folder where it is.

Restart DSH if the Plugins page reports that a restart is required. The plugin
only uses DSH Client services and slots plus one internal slash command; a
different DSH release may change those and need an update.

## Usage

- **Header button** — the speech-bubble button beside the conversation title.
- **Shortcut** — `Alt+Q` on Desktop, `Ctrl+Alt+Q` (`Cmd+Alt+Q` on macOS) in the
  browser. Change it under **Settings → Shortcuts** (`sideAsk.open`). Pressing
  it again reuses the existing side question for that conversation instead of
  creating another.
- **Selection menu** — select text in the transcript and the floating menu
  offers **Quote text** and **Ask on the side**. The side-ask action opens (or
  reveals) the side question and puts the selection into its composer as a
  quote, ready for your question.
- **Right Sidebar's add menu** — the guide page lists an **Ask on the side**
  card next to the shipped tools.

The selection menu is the host's own Quote interaction with this plugin's
surface drawn in front of it: quoting keeps the host's behaviour, and unloading
the plugin restores the host's own button.
- The right-sidebar tab hosts the ordinary conversation UI (scroll, stop,
  permission control) with a **Read-only** badge in its tab header. It opens below
  the inherited-history divider: only the turns you ask in the side session
  appear beneath it until you load older pages.
- The main composer's unsent text is moved into the side composer when a new
  side question is created (text only; staged attachments stay in the main
  composer).
- Closing the tab stops any running work in the side session and archives it
  silently. DSH 0.3 hides side conversations from the sidebar even under
  **Show archived**, so a closed side ask stays on disk without a list entry
  to reopen it.

## How it works

1. The conversation is forked at its current durable tail (`ctx.sessions.fork`
   with the latest event seq and `origin: 'side'`), so the side question sees
   history up to the moment you click — including a turn that is still running
   — and DSH 0.3 records it as a side conversation instead of an ordinary
   session in the sidebar. A conversation without a forkable turn (for example
   a brand-new blank one) gets a notice to send a message first; no session is
   created.
2. The child is titled `Side ask · <original title>` and the Host's internal
   `/side-ask-readonly <session-id>` command appends `sandbox/mode = read-only`
   and `approval/policy = ask` to its session log.
3. The parent's live draft is read through `ctx.conversation.input.for(scope)`
   and written into the child with `requestDraftInitialization`; the parent
   draft is cleared only after the tab opened, and only while it still holds the
   moved text.
4. The tab body renders the shipped `conversation.content` factory. Its retained
   Session reference keeps the `conversation` facet, and the resource sets
   `setInheritedHistoryFolded(true)` on that Conversation binding while the tab
   is open (unfolding when it closes). This feeds the Chat view and folds the
   inherited rows below DSH's inherited-history divider.
5. Closing the tab archives the child with `stopActivity: true`. If archiving
   fails, an error notice offers **Reopen**; the parent → child mapping is
   kept so the same child comes back instead of a new fork.

The internal command appears in the `/` command list of this DSH version, but
its transcript row is hidden. It only accepts the id of the session it runs in,
so running it in an ordinary conversation changes nothing.

## Limits

- Folding the inherited history is a display rule, not a context cut: the folded
  turns are still in the side session and the model can refer to and quote them.
- The fork captures durable events. Assistant text that is still streaming at
  the moment you click is not part of the copy until it settles.
- Attachments staged in the main composer are not moved; only the text draft is.
- Both sessions share one working folder. The read-only sandbox is the only
  write barrier, and it governs file operations only — not network, processes,
  or credentials.
- The model can still request a temporary sandbox escalation
  (`sandbox_permissions`); `approval/policy = ask` forces that through a human
  approval.
- Archiving is not deletion: the log, index, and spill files remain on disk.
  DSH 0.3 hides side-origin sessions from the sidebar, including archived ones,
  so an archived side conversation has no in-app row to reopen it.
- An archived ordinary session cannot be opened directly; unarchive it first.
- Archiving accumulates; DSH has no bulk delete. Archived side conversations
  have no list row to unarchive; removing their storage files yourself is
  unsupported and risky.
- The tool set matches the source session (the fork reuses its preset), so web
  search, file reads, and read-only commands work; only writes are refused.
- The fork uses the current default model, which may differ from the model the
  source session used.
- The side session carries its own copy of the source conversation's goal, with
  automatic continuation disarmed, so it never runs extra rounds on its own.
- Reloading the page or disabling the plugin does not archive a side ask; its
  log remains on disk, and a reload keeps the tab through the saved sidebar
  layout.

## License

[MIT](LICENSE) © Yi Zhang
