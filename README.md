# Kemudi Devops
Personal macOS app for running dev/ops work on remote servers: a sidebar of
servers, apps and one-click actions next to real terminal tabs. Actions open
(or type into) a visible terminal, so you can watch the output, hit Ctrl+C and
keep typing. It uses the system `ssh`, so `~/.ssh/config`, ProxyJump, keys
and ssh-agent work exactly as they do in your terminal.

No accounts, no cloud, no telemetry. Kemudi only talks to your servers (ssh
and the reachability/VPN probes). It also asks AWS for an Auto Scaling group's
instances when you use one, and checks GitHub for updates when you ask.

## Install

Download the `.dmg` from [Releases](https://github.com/wmfairuz/kemudi-devops/releases),
open it and drag **Kemudi Devops** to Applications. It runs on macOS 12+ (Apple Silicon
and Intel). On first launch it writes a sample config to
`~/.config/kemudi/servers.yaml`. Add your servers with **Add server**, or edit that file. It uses your own `~/.ssh/config` and ssh-agent, so whatever
`ssh <alias>` does in your terminal works the same in Kemudi.

## Updates

**Kemudi ▸ Check for Updates…** (also in Settings ▸ About) asks GitHub for the latest
release. If there's a newer one it shows the release notes, and **Update and restart**
downloads it. Before installing, Kemudi checks the download's signature against the key
built into the app, then installs it and restarts. Your config, History, passwords and
tabs stay where they are.

Kemudi never checks on its own unless you turn on **Settings ▸ About ▸ Check for updates
at launch** (off by default). With that on, it checks at most once a day, and if a newer
release exists it shows a toast.

## Prerequisites (building from source)

- macOS on Apple Silicon, Xcode command line tools
- Rust stable (`rustup`): `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`
- Node 22+ and pnpm

## Run

```bash
pnpm install
pnpm tauri dev          # dev build with hot reload
pnpm tauri build        # release .app + .dmg in src-tauri/target/release/bundle/
```

## Checks

```bash
pnpm tsc --noEmit
cd src-tauri && cargo test && cargo clippy --all-targets -- -D warnings
cd src-tauri && cargo test -- --ignored   # machine-dependent PTY/login-env smoke test
# validate a servers.yaml without launching the app
cd src-tauri && KEMUDI_VALIDATE=~/.config/kemudi/servers.yaml cargo test validate_file -- --ignored --nocapture
# the .env read/write scripts need GNU coreutils: dump them, run in Ubuntu
mkdir -p /tmp/rf && cd src-tauri && KEMUDI_RF_OUT=/tmp/rf cargo test dump_scripts -- --ignored
docker run --rm -v /tmp/rf:/t:ro ubuntu:24.04 sh -c 'mkdir -p /srv/app && printf "A=1\nSECRET=x\n" > /srv/app/.env && sh /t/write.sh && cmp /srv/app/.env /t/expected.env && sh /t/stale.sh'
# (it also writes sup-*.sh / cron-*.sh: run them as a user with sudo, with
#  supervisord and cron installed, to check reread, restore and crontab -)
```

## How it works

- **Terminals**: xterm.js in the webview, `portable-pty` in Rust. PTY output
  streams as raw bytes over a Tauri Channel; input goes back through
  `pty_write`.
- **Environment**: Apps launched from Finder get launchd's bare PATH. At
  startup Kemudi runs your login shell once (`$SHELL -l -i`), captures its
  environment and uses it for every terminal, so `ssh`, `dep`, `php` and the
  agent behave as they do in Warp.
- **Look**: the whole window is Dracula-tinted and set in Menlo (like the
  terminal and Warp); terminal defaults to Menlo 14 with Warp-like spacing,
  overridable with `terminal: { font_family, font_size, line_height }`.
  Layout follows the Claude Design handoff in `design/`.
- **Keyboard**: every key except ⌘ chords goes to the terminal (Ctrl+C, Ctrl+R,
  Ctrl+D, Esc, arrows, Option-arrows). ⌘C/⌘V copy and paste.
- **Design**: `design/` holds the Claude Design handoff (`Kemudi.dc.html` is the
  board, `KemudiWindow.dc.html` the window component). Tokens live in
  `src/index.css`; design primitives in `src/components/kit/`.

## Configuration

Everything in the sidebar comes from `~/.config/kemudi/servers.yaml` (set
`KEMUDI_CONFIG=/path/to/file.yaml` to use another file). The first-run screen
has a **Create servers.yaml** button that writes a commented sample. The file
hot-reloads on save; if a save breaks it, Kemudi keeps the last good config
(marked STALE) and shows the error with its line number.

- **Servers and apps in the sidebar** (Querious-style rows with initials):
  **click** a server or an app for its tab (below),
  **double-click** to ssh straight in (into the app's path for an app),
  **right-click** for Settings… / Add app… / Duplicate / Delete…. The arrows button next to **+** collapses or expands every server (so does ⌥-clicking a server's arrow). **Duplicate**
  (also in the server's Settings) copies a server right after itself, with its
  connection, apps and actions, as "<name> copy" and opens it, so you change
  only what differs (say, the AWS profile for production). The **+** next to
  *Servers* adds one. Kemudi edits only the lines it must, keeps your
  comments, and checks the result before writing it; with no servers.yaml
  yet, the first server creates it.
- **Server groups**: give servers a `group:` (in the server's Settings, right-click ▸
  **Group…**, or drag a server onto a group's heading) and the sidebar lists them
  under that heading. Ungrouped servers come first. Click a heading to open or
  close it. Right-click one to **Rename…** it (or merge it into an existing group)
  or **Ungroup** it (the servers stay). Dropping a server among another group's
  servers moves it into that group.
- **Open / closed is remembered**: servers and groups stay as you left them,
  across restarts. Bringing an app's tab to the front no longer reopens its
  server; a closed server whose app is in front is highlighted instead.
- **Sidebar filters**: under the filter box, chips with counts for each
  environment, Urgent / Attention (as in Home ▸ Needs attention) and
  Unreachable narrow the server list ("Servers 3 of 19", with Clear); they
  combine with the words typed in the box, open closed groups while on,
  and are cleared by jumping to an app from ⌘K.
- **Home tab** (pinned first; the start screen), the workspace: New
  terminal, SSH to host, Add server; then
  - **Find and filter** (with more than one server): a search box (a
    server's name, host or group, or any app on it) and chips with counts
    for each environment, Urgent / Needs attention and Unreachable; they
    narrow both Needs attention and Servers (and Check all checks just the
    ones shown);
  - **Needs attention**: what the background checks found on the team in
    front's servers, worst first (urgent, soon, info), each with when it was
    read and one button to look into it (Monitor, Health, Apps, Setup,
    the app's tab). The hourly system check also warns about a service
    that keeps failing to start (urgent on production; e.g. Supervisor
    stopped by a worker whose folder is gone, which stops every worker),
    Supervisor not running, and workers not RUNNING (FATAL, BACKOFF,
    STOPPED…). **Snooze** hides one for a day, 7 or 30 days. **Check
    all** checks every server now; **Checks…** opens Settings ▸ Checks.
  - **Servers**: a grid of each server's last results (fullest disk,
    memory, updates and ↻ restart needed, days to the first certificate
    running out, failed services, setup ✓/✗, when checked), coloured by the
    warning levels; grey when the server isn't answering. A cell opens that
    section of the server's tab; ↻ checks that server now.
  - your workflows, tab configs (one click opens one) and recent runs
    (click to run again, asking first like a click), and links to Settings,
    History, Passwords, SSH hosts, Environment, ~/.ssh/config.
- **Background checks** (Settings ▸ Checks): read-only, over the same ssh
  connection the server's tabs use, only on servers that answer the
  reachability probe. Each has its own interval (0 turns it off; Check now
  still runs it):
  - **System**, hourly: disks and inodes, load per CPU, memory, swap,
    failed systemd units.
  - **Updates**, every 6 h: pending and security updates (apt-check),
    restart needed (and since when), each app's APP_ENV / APP_DEBUG and
    maintenance mode (`storage/framework/down`, and since when).
  - **Certificates**, daily (every 4 h once one is within the warning):
    what nginx/Apache serve for each name (as Health checks them) and
    whether something renews them.
  - **Setup**, daily: the server against its profile (servers with one).

  System and updates go in one ssh command when both are due. Results are
  kept in `watch.json` in Kemudi's data folder with when they were read, so
  a launch shows them straight away and only checks what's due; days left
  on a certificate are counted on this Mac from its saved end date. A
  Health or Setup check you run counts too. A check that fails is tried
  again after 30 minutes. Warning levels (disk 80% / urgent 90%, inodes,
  memory, swap, load, certificate 21 / urgent 7 days), servers left out,
  AWS groups on or off, and the notification (one per problem, when it
  turns urgent) are all set there. Settings are kept in
  `watch-settings.json`. A test copy (`KEMUDI_QUIET`) checks only when asked.
  **Check servers in the background** off stops everything that connects
  by itself: these checks, the reachability probe (every 5 minutes, a TCP
  connect to the server or its first jump host) and the probe of every
  server when Kemudi's window comes to the front. What you start still
  connects: Check all, a server's Check now, opening a server, running an
  action. Worth turning off behind a shared jump host: each check is an ssh
  login there, and the probes count against its sshd `MaxStartups`.
- **Security check** (a server's tab ▸ **Security**, its menu, or ⌘K
  *Security check: …* / *Security check all servers*): runs your secops
  skill's read-only `secops-check.sh` on the server: miners, backdoors, web
  shells, bad cron, dropped files, open database ports, firewall and SSH,
  patches, old PHP, certificates, Livewire / Ignition holes, APP_DEBUG,
  planted PHP, tampered system files. The script is piped in over the same
  ssh connection (nothing is copied to the server) and runs as root through
  sudo when it can (passwordless, or the server's saved sudo password). It
  shows a verdict (Compromised, At risk, Hardening, Clean), the critical and
  warning findings with their detail, the Laravel app table (only flagged
  apps unless you ask for all) and everything it checked; *composer audit*
  adds `composer audit` per app. The raw output is saved as
  `reports/<host>-<date>.txt` in the secops folder, as `/secops` does, so
  `/secops <host> --fix` in Claude Code picks it up. Compromised and
  takeover-able apps (Livewire < 3.6.4, Ignition with APP_DEBUG) show in
  Needs attention as urgent. It walks every app, so it never runs with Check
  all; Settings ▸ Checks can give it its own interval (off by default) and
  set the secops folder (default `~/.claude/skills/secops`, the script in
  its `scripts/`). Not on AWS groups yet.
- **A server's tab** (one per server, its home; clicking the server in the
  sidebar opens it): **Overview** (its Needs attention and what the
  background checks last found: disks, load and memory, updates,
  certificates, apps (how many, and which have APP_DEBUG on, maintenance or
  a missing folder; each count, e.g. "10 prod" or "5 in maintenance", opens
  Apps showing just those, an app's name opens its tab, and a long list
  ends in "+14 more"), setup;
  nothing is read from the server to show it; *Check now*), **Apps** (its
  apps, with + Add app / Discover apps… / New app… at the top right, in a
  capsule like the title bar's, so they stay in reach with many apps; above
  them a row of numbers: how many apps (with a URL, pictured), by
  environment, how many need a look, when Discover last ran here and what
  it found, and apps added / removed in the last 30 days, from a small log
  on this Mac, `apps-log.json` in the data folder, of what Discover, New app
  and the app form did; an app added by editing servers.yaml isn't in it;
  each tile filters the list: Apps shows them all again, "60 with a URL",
  an environment, Need a look (or one of its parts: folder missing,
  APP_DEBUG on, in maintenance), Last discover (the apps Discover added)
  and Added · 30 days; the tile that's on is outlined; then a search
  box (name, URL, folder; words all match) and chips for each environment,
  Live / Maintenance, Auth on / off and Need a look, each with its count,
  clicked again to clear; the title says "12 of 67")
  and what the checks found
  in each: APP_ENV, APP_DEBUG on, maintenance, folder missing; the most
  recently active first ("active 2 h ago"; hover says what): its latest
  History row (actions, saves, database changes, fills), when its tab was
  last opened here, or the newest of its deploy and config files on the
  server (git pull, a Deployer `current` link, .env, composer.lock, vendor,
  config cache; one `stat` in the background check); as
  **Pictures** of each app's front page, like Herd's (the default; the
  switch next to the title gives a **List**): taken
  by Chrome, Edge, Chromium or Brave running headless on this Mac, in a
  profile of its own, so an app behind a login shows that page; kept in
  `shots/` in the data folder and taken again when a week old, or with
  *Retake pictures* / ↻ on a picture. This is the one thing besides ssh
  that opens a connection, and only in Pictures view; each card, and each
  row in List, has the app's **Live / Maintenance** and **Basic auth**
  switches, read (read-only) when the section opens, with the server's
  notes about its vhosts and the default login above the apps), **Files**, **Logs**, **Monitor**, **Health**, **Security**, **Tune**,
  **Setup** and **Settings** (the server's own: name, SSH host, team,
  environment, VPN, tab colour…; Save, Duplicate, Delete…). **Open shell**
  is at the right of the section bar. Monitor, Health… from a menu open that
  section; a section you've looked at stays loaded while you switch, so
  going back doesn't read the server again. ⌘-click a section (or ↗) for a
  tab of its own. The sidebar's ⚠ badge (red: urgent, amber: a warning)
  opens the Overview.
  A plain click in the sidebar opens a **preview tab** (its name in
  italics): the next server you click takes its place, so clicking through
  servers doesn't leave a tab for each. It becomes a normal tab once you do
  something in it (pick a section, click or type in it), double-click it,
  or right-click ▸ **Keep tab**; a server that already has a tab just
  switches to it.
- **An app's tab** (one per app; clicking the app in the sidebar opens it,
  as a preview tab like a server's: servers and apps share the one
  preview): **Overview** (its path and URL, what Inspect found as a line
  each for the web server, Supervisor, cron and .env, each opening its
  section, and its Code), **Web server**, **Supervisor**, **Cron**, **.env**
  (each what Inspect found, at full width, with its *Inspect again*),
  **Files**, **Logs**, **Queues**, **Database** and **Settings** (the app's own: name,
  path, URL, branch, git remote, PHP, environment, tab colour; Save,
  Delete…). **Open shell** (in the app's folder) is at the right of the bar;
  ⌘-click Files, Logs or Queues (or ↗) for a tab of its own. In a tab, what
  Inspect sets (a pinned vhost or Supervisor file, *Use as branch*, *Use PHP
  …*) is saved straight away; the Settings form keeps its own unsaved
  changes while you switch sections.
- **Git remote per app** (`repo:`): in the app's Settings, **Detect** reads
  `git remote get-url origin` in the app's path over ssh (read-only), **Open ↗**
  opens it in the browser; usable as `{{ app.repo }}`. Credentials in a clone
  URL (`https://user:token@…`) are stripped and never saved.
- **Inspect** (an app's tab ▸ Overview, Web server, Supervisor, Cron, .env): a read-only look at the app's folder
  on the server: git branch and last commit, Laravel version, the Nginx/Apache
  vhost(s) and Supervisor programs that mention the path (with status, whole
  config files to show or copy), cron lines, and the .env (secrets hidden until
  clicked; copy one, selected or all entries; APP_DEBUG/APP_ENV warnings on
  prod). Files only root can read (configs, other users' crontabs, git in a
  folder the login user can't read) are read with sudo, like everywhere else
  in Kemudi (see below); the Laravel version comes from composer.lock. If
  there's no working sudo, Inspect says which files it couldn't read instead
  of reporting them as absent.
  An app with no cron line running its scheduler gets **Add the scheduler…**
  in its Cron section, and one with no Supervisor program **Add a queue
  worker…** in its Supervisor section: a dialog shows the file Kemudi would
  write, as New app writes them (`/etc/cron.d/laravel-<id>`: `schedule:run`
  every minute; `<Supervisor's include folder>/<id>-worker.conf`:
  `queue:work`, one process), run as the owner of its `storage/` with the
  app's PHP, in its `current/` for Deployer apps. You can edit it first;
  Add writes only that new file (never over a different one; not when a
  cron line already runs its scheduler), then `supervisorctl reread` and
  `update` for a worker. Needs sudo; recorded in History.
- **How Kemudi gets root** (Inspect, file editing, logs, queues, Discover,
  certificates, New app): as root, nothing; else passwordless `sudo -n`;
  else `sudo -n su` when sudoers allows only that (`user ALL = (root)
  NOPASSWD: /bin/su`); else the server's saved sudo password (askpass, never
  on a command line). It never prompts.
  Wildcard vhosts (root `…/$app/public`) are found by the app's parent folder
  and labelled *wildcard*; the link becomes the app's real host
  (`billing.staging.example.com`). Configs that don't name the path can be
  **pinned**: pick from the server's vhost / Supervisor files (saved as
  `vhost_files:` / `supervisor_files:`), and Inspect always reads them.
  *Use as branch* / *Use PHP x.y* fill the form. Each Supervisor program has
  **Restart** (`sudo supervisorctl restart '<name>:*'` as a built-in danger
  action: asks first, runs in a tab, recorded in History). The Web server
  section has **Test & reload nginx** (`sudo nginx -t && sudo systemctl reload
  nginx`) and **Restart nginx** (config test first, then `systemctl restart`);
  Apache gets the same with `apachectl configtest`. The last result is
  kept per app with an "Inspected 2h ago · 16:40" stamp. .env values whose
  key looks secret (`*PASS*`, `*KEY*`, `*TOKEN*`, `*SECRET*`, a URL with a
  password, …) are kept apart, encrypted (ChaCha20-Poly1305) in
  `~/Library/Application Support/kemudi/inspect-secrets.bin`; the one key is a
  Keychain item, "Kemudi Devops cache key" (delete it to make every cached
  secret unreadable). macOS asks for your Mac login password the first time
  (and a dev build again after each rebuild, as its signature changes): enter
  it and choose *Always Allow*. If the prompt is refused, Kemudi stops asking
  for that launch, keeps secrets in memory only, and the .env section offers
  **Try again**. (`KEMUDI_SECRET_CACHE=off` keeps secrets in memory only and
  never touches the Keychain, for a second test copy of the app.)
- **Edit .env** (an app tab ▸ .env ▸ Edit): a **Table** (change values, rename or
  remove keys, add new ones; a key that's already there turns Add into
  **Set**, which changes its value; secrets masked until you show them) or **Text**
  (CodeMirror). Edits change one line at a time, so comments, blank lines,
  order, `export` and inline `# comments` are kept. **Review changes** shows a
  diff and what changed by key name; on prod you type the server name to
  save. Saving writes only if the file is still what you opened (otherwise
  *changed on the server*: reload or copy your version), keeps a backup next
  to it (`.env.kemudi-YYYYmmdd-HHMMSS`, newest 5 kept), keeps its owner and
  mode, and uses sudo only if your ssh user can't write it (passwordless sudo
  only, for now). The content goes over ssh's stdin, never a command line.
  History records which keys changed, never values. If Laravel's config is
  cached, Kemudi offers **Re-cache config** (`artisan config:cache`), since
  .env changes do nothing until then; queue workers need a restart too.
- **Edit Supervisor and cron** (an app tab ▸ Supervisor ▸ a config's *Edit*;
  an app tab ▸ Cron ▸ *Edit* / *Add*): CodeMirror, diff review, conflict check,
  backups and prod's type-the-name, as for .env.
  - *Supervisor*: only `/etc/supervisor/…`, `/etc/supervisord.d/…` or a file
    pinned on an app. After saving, Kemudi runs `supervisorctl reread` and
    shows what it says; nothing restarts until **Apply** (`supervisorctl
    update`: only changed programs restart). If Supervisor can't read the new
    config, **Restore the backup** puts the old one back.
  - *Cron*: whichever crontab or `/etc/cron.d` file holds the app's lines
    (Inspect finds them; with none, your crontab or www-data's). Lines are
    checked as you type (5 time fields + command; + user in `/etc/crontab` and
    cron.d). A crontab is installed with `crontab -`, which rejects a bad file
    whole; its backup goes to `~/.kemudi-backups` (mode 600) on the server.
- **Edit a vhost** (an app tab ▸ Web server ▸ a vhost's *Edit*): nginx or Apache
  configs under `/etc/nginx`, `/etc/apache2`, `/etc/httpd` or pinned on an
  app. A symlink (sites-enabled → sites-available) is followed, so the link
  stays. Backups go to `~/.kemudi-backups` on the server, not next to the
  file (the web server would load a copy left in sites-enabled). Saving runs
  `nginx -t` / `apachectl configtest` before and after: if your change makes
  it fail, the old file goes straight back, nothing changed, and you're back
  in the editor with the error. If it was already failing before, the change
  stays and you're told. On success, **Reload now** (test & reload, with
  the usual confirm) or **Restore the backup**. A wildcard vhost shows a
  note that it serves every matching app.
- **Files** (a server tab ▸ *Files*, an app tab ▸ *Files*, or right-click a server or app): a
  file explorer tab on the server, starting in the app's folder (or home).
  Folders that need root are listed with sudo (the saved sudo password
  works). Double-click a folder to open it, a file to open it in the editor
  (diff review, conflict check, backup in `~/.kemudi-backups`, prod confirm;
  text files up to 512 KB). Right-click: **Download** (with `scp`, to
  ~/Downloads or the folder set in Settings ▸ Files; through a sudo copy when
  only root can read it; *Show in Finder*), **Download to…** (picks a folder
  with the macOS folder dialog),
  **Copy path**, **Terminal here**, **Rename…** (F2; never over an existing
  name), **Delete…** (⌘⌫; a folder with everything inside, for good; a
  folder or anything on prod needs its name typed; the top two levels like
  /etc or /opt/www and an app's own folder are refused), **Change owner…** (`sudo chown [-R]
  owner:group`, suggesting the server's users and groups: root, logins and
  web/service accounts; prod asks for the server name; links change, never
  what they point to; recorded in History), **Change permissions…**
  (read/write/execute for owner, group, others or an octal mode like 2775;
  for a folder optionally everything inside, folders and files with their
  own modes, e.g. 775 / 664; as you when you own it, else sudo). The Owner
  column shows `owner:group`. When it can't (no sudo for this user, the
  saved password refused, a read-only file system…) it says why and
  nothing else changes. **Upload** (the toolbar; right-click a folder ▸
  *Upload here…*) picks files on this Mac (several at once, starting where
  you last picked), or **drop files from Finder** onto it, to
  upload into the folder shown: it asks first, never replaces a file
  without asking, and uses sudo (owned like the folder) where needed.
  Uploads are recorded in History. **Copy / Cut** (⌘C / ⌘X or right-click)
  then **Paste** (⌘V or the toolbar's *Paste* button, in any Files tab on
  the same server; right-click a folder ▸ *Paste into*): `cp -a` (owners and
  modes kept) or `mv`, never over something that exists, with sudo where
  needed; moving never takes the top levels or an app's folder, and asks
  first. **Duplicate** makes "name copy" (then "name copy 2"…). **Find**
  (⌘F or the magnifier): by **name** (`*part*`, any case) or **contents**
  (text files, line and line number) under the folder shown, skipping
  vendor, node_modules and .git unless unticked; double-click a result to
  open it. Right-click a folder ▸ **Download as .tar.gz** (packed on the
  server, with sudo if needed; a link to a folder, like /opt/www →
  /mnt/…, brings what it points to, under the link's name, and links
  inside stay links) or **without vendor, node_modules, .git**
  (the top-level ones; `resources/views/vendor` stays). **New folder** (⇧⌘N) and **New file**
  (toolbar): made in the folder shown, never over an existing name, with
  sudo when needed (then owned like the folder); a new file opens in the
  editor. ⌫ goes up a folder.
- **Teams** (like DigitalOcean's): the switcher at the top of the sidebar
  picks the team in front, and the sidebar, Home, ⌘K and the Snippets list
  show only its servers / snippets (*All teams* shows everything, *No team*
  the servers without one). *New team…* / *Edit…* / *Delete…* from the same
  menu: a name, an ID and a colour (its initials badge, and the tab colour of
  its servers that set none). A server's Settings have a **Team** choice; a new
  server starts in the team in front. A team has its own **shared actions**:
  the Actions panel shows *All apps in <team>* and *All servers in <team>*
  next to the global shared lists (a team action with the same ID as a
  global one replaces it for that team's servers; right-click ▸ Delete for
  every app in <team> removes only the team's). **Snippets** can belong to a
  team (shown only there) or every team. Deleting a team keeps its servers,
  with no team. In servers.yaml: `teams: [{ id, name, color, actions: { app,
  server, local } }]` and `team:` on a server.
- **Workflows** (Home ▸ *Workflows*, ⌘K *Workflow: …*, or pinned to an
  app/server so they show at the top of its Actions panel): named steps
  that run one after another **in one terminal tab**, so prompts (git
  credentials, "run the migrations?") are answered right there. Steps:
  - **This Mac**: a command, optionally in a folder (`~/…` works), in your
    own shell (interactive, so your aliases work);
  - **Server**: a command on a Kemudi server, optionally in a folder and
    **as root** (directly as root, else `sudo`, else `sudo su -c` where that's
    the only passwordless way), in an interactive login bash there, so
    aliases like `deploy` work;
  - **Action**: one of an app's or server's actions, as written (actions
    that ask for values can't be steps);
  - **Pause**: waits for Enter (Ctrl+C stops the run).

  *Run* first shows the steps (click one to start there) and *Show script*
  the exact bash; a run that reaches a production server asks for its name.
  Every server it uses is checked to be reachable first. The first failing
  step stops the run (later steps don't run) and a toast offers *Run from
  step N*. Each run is in History. Built in the editor (*New* / *Edit*,
  right-click a pinned button): name, pin, steps by type, drag the handle
  (or ↑↓) to reorder; saved under `workflows:` in the config:

  ```yaml
  workflows:
    - id: deploy-shop
      name: Deploy shop
      pin: { server: shop-prod, app: shop }
      steps:
        - label: Merge main & push
          local: git pull && git merge origin/main --no-edit && git push
          dir: ~/workspace/laravel/shop-production
        - { server: shop-prod, root: true, run: deploy /opt/www/app }
        - pause: Check the site, then continue?
        - { action: clear-cache, server: shop-prod, app: shop }
  ```

  **On an AWS Auto Scaling group** (a server that connects with Session
  Manager), a server or action step runs on each of its running instances,
  looked up when the step starts (oldest first). The editor shows *On AWS
  Auto Scaling groups* when a step uses one:
  - **One after another** (the default): each instance in turn, in the run's
    terminal (prompts answered there as usual); the first failure stops it,
    and the instances after it aren't touched.
  - **All at once** (`fleet: all-at-once` on the workflow): a pane per
    instance, like *At once* below; the run goes on once all succeed.

  Session Manager doesn't hand back a command's exit code, so the command
  on the instance prints it at the end (an invisible marker) and Kemudi
  reads it from the session's output; a session that ends without one
  counts as failed. Watches and steps inside *At once* can't use an Auto
  Scaling group.

  Two more step types:
  - **At once** (`parallel:` with two or more this-Mac / server / action
    steps): when the run gets there, each opens in its own pane beside the
    run (with its own Steps view and answer box, so each can ask its own
    questions) and they run at the same time; the run goes on when all have
    passed, and stops there if any failed (the main Steps view lists them,
    with *needs an answer* when one is waiting; click one to go to its pane).
    Each branch writes its exit code into the run's private temp folder,
    also when its pane is closed or Ctrl+C'd, so the run never waits forever.
  - **Watch** (`watch:` a command, on `server` or this Mac, optional `dir`
    and `root`): opens a pane under the run (e.g. `tail -f
    storage/logs/laravel.log` or `supervisorctl tail -f horizon`) and the run
    goes straight on; it's stopped when the run ends, unless `keep: true`.

  ```yaml
      steps:
        - { watch: tail -f storage/logs/laravel.log, server: shop-prod, dir: /opt/www/app }
        - label: Deploy both
          parallel:
            - { server: shop-prod, root: true, run: deploy /opt/www/app }
            - { server: shop-prod-2, root: true, run: deploy /opt/www/app }
  ```

  A run opens in the **Steps** view (or the terminal: *Opens in* per
  workflow, `view: terminal`; switch any time with *Output* / *Steps ▸*):
  each step pending / running (timer, its last line) / ✓ with its time / ✗
  with its exit code, its own output a click away, *Run from here* on a
  failed one, *Continue* / *Stop here* on a pause, and *Stop* (Ctrl+C) for
  the run. When a step waits for input (its output stops on an unfinished
  line that reads like a question), an **answer box** shows the question:
  type and ↵ (hidden for passwords, with *Fill* from your Passwords), or
  *yes* / *no* for yes/no questions. The script marks each step with an
  invisible terminal escape (`\e]6973;…`) that the view reads.
- **The Workflows tab**: runs don't open tabs of their own; they all live in
  the pinned **Workflows** tab (with a spinner while one runs). In the
  middle, your workflows as **cards**: name, its first steps, where it's
  pinned, a PROD tag when it touches production, and **▶** (or click the
  card) to run it: the run dialog shows the steps first. A filter on top (↵
  runs the first match), **+ New workflow**, and right-click for Run, Edit or
  **Duplicate** (also a button in the workflow editor): a new workflow that
  starts as a copy, named "… (copy)", saved only when you click Add
  workflow. On the right, the **runs**, newest first: a new run appears at the
  top, open, while the cards stay put. An open run shows its steps (✓, ✗,
  time), any step's output, an answer box when it waits for input (a
  password, a yes/no), **Run from here** at a failed step, **Stop**,
  **Terminal** (its whole terminal over the cards; **◂ Workflows** goes
  back) and, when it failed, **SSH into <app>**: a shell in the app (or
  folder) of the step that failed, else where the workflow is pinned. The
  column widens while a run is open. Click a run to open or close it; hover
  for run again or ✕. **Earlier** runs come from History (when, how long, ✓
  or the step it stopped at, with From step N, run again and SSH into on
  hover). A workflow set to open in the Terminal shows its terminal instead.
  ✕ closes a run (it stays in History); closing the tab clears the finished
  ones, and a running one carries on. Runs aren't restored after a restart,
  only listed under Earlier.
- **Reorder servers**: drag a server by its row in the sidebar and drop it
  on another server (upper half: before it; lower half: after it). Its apps
  and settings go with it; comments above it in the config stay put.
- **App order**: a server's apps, in the sidebar and in its Apps section,
  are the most recently active first (its latest History row, its tab
  opened here, or a deploy / .env / composer change on the server); the
  sidebar holds its order while the pointer is over it, so a row you click
  doesn't jump away. Ones with no activity keep their order, after.
- **Move apps**: drag an app in the sidebar onto another server (its row or
  its apps) to move it there, after a confirmation. Only Kemudi's record moves, as written (comments, its own
  actions and settings); nothing on either server changes. If the other
  server already has an app with that id, it becomes `<id>-2`. Dragging is
  off while the sidebar filter or its chips are in use.
- **Discover apps** (a server tab ▸ Apps ▸ *Discover apps…*, or
  right-click a server): looks around the server (read-only) for Laravel
  apps: an `artisan` under /var/www, /opt, /srv, /home, following links
  (e.g. /opt/www → /mnt/…, Deployer's `current`; never `releases/`), and
  whatever nginx/Apache roots, Supervisor programs and cron lines point at;
  one per real folder. Each comes filled in: name (APP_NAME,
  else the folder), a free ID, path, branch and git remote (credentials left
  out), PHP version (see below), environment (only when
  APP_ENV says production, staging or QA and that differs from the server;
  `local` follows the server), its vhost and Supervisor files (pinned), and
  the domains it's served on (wildcard vhosts like `root
  /opt/www/x/$subdomain/public` included). Tick the ones you want, adjust
  names / IDs, *Add*. Apps already in Kemudi are listed as such.
- **New app** (a server tab ▸ Apps ▸ *New app…*, or right-click a
  server): sets up a Laravel app on the server and adds it to Kemudi. Kemudi
  first looks at the server (read-only): PHP versions, PHP-FPM sockets, the
  login user's public keys, how its other apps are owned, MySQL users and
  databases, Supervisor's folder, certificates. You fill in name, domain,
  APP_ENV, repository (*Check access* runs `git ls-remote` on the server with
  its own key and lists the branches; the key is shown to copy as a read-only
  deploy key, or created if there's none, with its SHA256 fingerprint (to
  spot it already on another project: on GitLab, *Enable* it there instead)
  and a button to the repository's deploy-keys page on GitHub, GitLab or
  Bitbucket), branch, path (next to the
  server's other apps), PHP, owner (like the other apps), and pick:
  - database: a **new user** (password made on the server, written only to
    the app's .env), an **existing user** (you type its password in the
    terminal; goes only to .env), or skip; the database is created
    (utf8mb4) and granted if needed. When MySQL's root needs a password,
    the terminal asks for it (never saved);
  - web: a **wildcard vhost** already on the server (`server_name
    ~^(?<sub>[^.]+).example.com` + `root /x/$sub/public`; picked for you
    when it serves the folder the server's apps live in): the app goes in
    the subdomain's folder and needs no vhost. Kemudi itself never edits how
    such a vhost picks PHP; when it spots `if ($http_host = "…") { set
    $phpversion "8.4"; }` blocks in an included file (like
    php-versions.conf), it offers *Add as a hook…*: an **after hook** for
    the server that adds a block for each new app's site (only when its PHP
    isn't the default; `nginx -t`, file put back if that fails; reload). You
    see and can change it before it's saved. Or:
  - a new nginx vhost (Kemudi's standard Laravel vhost, as in *New vhost*), with
    HTTPS from **certbot** (run last; if it fails the app still works over
    http), an **existing certificate** (one covering the domain, wildcards
    too, is picked for you) or none;
  - a Supervisor **queue worker** (`queue:work`, N processes, as the owner);
  - migrations (+ seed), the **scheduler** (`/etc/cron.d/laravel-<id>`:
    `schedule:run` every minute as the owner; skipped if a cron entry for
    the folder already runs it; a comment at the top of the owner's
    crontab says the schedulers are in `/etc/cron.d`, since `crontab -e -u
    www-data` doesn't show them), and `npm ci && npm run build` when npm is
    there;
  - **hooks**: your own shell for every new app on a server or a team
    (`new_app_before:` / `new_app_after:` in the config, edited from the
    form's *Hooks* section; written as `|-` blocks). *before* runs after the
    tool checks, before the clone; *after* runs last, in the app's folder;
    the team's first, then the server's. They're templates like actions
    (`{{ app.id }}`, `{{ app.path }}`, `{{ app.php }}`, `{{ app.url }}`,
    `{{ app.domain }}`, `{{ app.branch }}`, `{{ app.repo }}`,
    `{{ app.app_env }}`, `{{ app.owner }}`, `{{ server.* }}`; shell-quoted,
    `| raw` to opt out) and run in a subshell with `set -e`, with Kemudi's
    helpers (`$S` for sudo, `ok`/`note`/`warn`/`die`, `$DIR`, `$PHPBIN`,
    `$OWNER`). A failing hook stops the run; a re-run runs them again, so
    write them to be safe to repeat. They show in the step list and the
    script; the config check flags ones that don't render.

  The right side lists the steps; *Show script* shows the exact bash. *Set it
  up* runs that script in a terminal tab (production asks for the server
  name): check tools → clone → database → .env (from .env.example: APP_NAME,
  APP_ENV, APP_DEBUG, APP_URL, DB_*) → composer install (`--no-dev` for
  production) → chown/permissions (and git `safe.directory` when the login
  user isn't the owner) → key:generate, storage:link, migrate as the owner →
  vhost + `nginx -t` (removed again if it fails) + reload → worker +
  `supervisorctl update` (when it fails, supervisorctl's own words; when
  Supervisor isn't running at all, the error from its log) → scheduler → certbot → after hooks (before hooks
  run right after the checks). Each step skips what's already done, so
  after fixing a failure, *Open the form* (from the toast, or the server's
  *New app…*, which says *continue <name>*) and run it again: the form is
  kept on disk, through a restart too, until the app is set up or *Start
  over* clears it (it holds no secrets). History's **Re-run** on a New app
  opens its form again as it was: the script carries it as a `# form:`
  comment (runs from before that: read back from the script's settings).
  When it ends with exit 0 the app is added to Kemudi with its path, branch,
  PHP, repo, URL, vhost and worker files. The run is in History.
- **URL** (an app's Settings ▸ URL; *Detect*, and in Discover): where the app is on
  the web. APP_URL when its vhost serves that name, else the name its vhost
  serves (from a wildcard vhost too); https when that vhost has TLS. Other
  names it answers on are offered to pick. *Open ↗* opens it in the browser,
  as does right-click an app ▸ *Open site*; usable in actions as
  `{{ app.url }}`.
- **PHP version** (an app's Settings ▸ PHP ▸ *Detect*, and in Discover): what the web
  server runs the app with: its vhost's PHP-FPM socket (`php8.4-fpm.sock`),
  or for `php$phpversion-fpm.sock` the `set $phpversion …` statements (in
  the vhost or a file it includes, with `if ($http_host = "…")` per site;
  the last one that applies wins) or an nginx `map` (`hostnames` patterns
  and `default` too), for the app's domains. Else its queue workers' or
  cron's `php8.x … artisan`, else the lowest installed PHP composer.json
  allows. It warns when they disagree (workers on another PHP than the site)
  or when composer.json needs a newer PHP than it gets.
- **Logs** (a server tab ▸ *Logs*, an app tab ▸ *Logs*, right-click a server or app, or
  double-click a `.log` file in Files): a live log viewer. An app's tab lists
  its `storage/logs` (also under `current/` or `shared/` for release-style
  deploys) and the queue workers' logs from its Supervisor programs; a
  server's adds every app plus nginx/Apache, PHP-FPM, Supervisor, syslog,
  auth, kern, MySQL, Redis and Let's Encrypt. A log is shown as one family:
  `laravel.log` with its daily files (`laravel-2026-10-09.log`) and
  rotations (`error.log.1`, `syslog-20261009`; `.gz` ones left out). It
  always reads the **newest** file, so it opens on today's daily file and
  moves on to tomorrow's by itself ("Now following …"), and notices
  rotations and truncation; the second menu pins an older file. Following
  asks for what's new every 2 s (4 s through sudo) while the tab is shown,
  by byte offset, so nothing is re-sent; more than 1 MB at once is skipped
  (and says so). Root-only logs are read with sudo (the saved sudo password
  works; one sudo per read, and it stops on the first refusal so a wrong
  password isn't retried). Entries, not lines: a Laravel error with its
  stack trace is one row (time, level, message, the file:line it came
  from, or its context dimmed); click to see all of it and copy it.
  nginx error/access (status → level), PHP-FPM, `queue:work` output and
  syslog are understood too. Filter by level (All / Info+ / Warn+ /
  Errors, with counts) or text (⌘F); *Load earlier* reads the part
  before; Pause, Clear (the view only), Download and *Open folder in Files*.
- **Queues** (an app tab ▸ *Queues*, or right-click an app): queue health,
  refreshed every 15 s while shown. **Workers**: the Supervisor programs that
  run this app (state, pid, uptime; *Restart* = `supervisorctl restart
  prog:*`), or plain / systemd `queue:work` processes. **Waiting** jobs per
  queue (database queues also show delayed and running), **Failed** jobs
  (newest 200: when, job, queue, error; click for the whole exception and
  payload; *Retry*, *Forget*, *Retry all*, *Flush…*) and whether the
  **scheduler** runs (`schedule:run` cron or `schedule:work`). *Restart
  workers* is `artisan queue:restart` (they finish their job first). Laravel
  itself is asked (a short PHP script that boots the app), so any queue or
  failed-job driver works. Artisan always runs as the owner of the app's
  `storage/` (e.g. www-data), never as root, so it can't leave root-owned
  logs or cache files behind. Production asks first, and *Retry all* /
  *Flush* need the server's name typed. Recorded in History.
  Supervisor configs are found the way Supervisor finds them (its
  `[include] files =`), including subfolders like `conf.d/<site>/*.conf`.
- **Database** (an app tab ▸ *Database*): the app's own database,
  read-only. On the left its tables and views (with the database's row
  estimate; *Find a table*); click one for its rows, 100 a page, sorted by
  its primary key or by a column you click (again: descending, again: off).
  *Filter* adds conditions (=, ≠, <, >, contains, starts with, is NULL, is
  not NULL), and a picked cell's *Filter by this* adds one. Click a cell
  (arrows move) to see it whole underneath, JSON pretty-printed, with Copy
  (⌘C); long values come in full only when picked. **Edit a cell**
  (double-click it, Enter, or *Edit*; *NULL* sets no value; ⌘↵ saves): you
  see the exact UPDATE first, and production asks you to type the server's
  name. Only in a table with a primary key; the change lands only if exactly
  that one row still holds what was read (else nothing changes: read the
  page again), in its own transaction. Recorded in History. **+ Row** adds
  a row (a value, NULL, its default or Now for each column; the INSERT is
  shown first) and a picked cell's **Delete row** deletes that one row (by
  its primary key); each in its own transaction, kept only if exactly one row
  changed, production asks for the server's name, recorded in History.
  **Query**: an SQL editor (kept per app); ⌘↵ or Run runs the statement the
  cursor is in, or the selection, a page at a time; table and column names
  complete as you type (after `alias.` too). **INSERT, UPDATE and DELETE**
  are tried first and undone, to count the rows they change; you see that
  count (and a warning when an UPDATE / DELETE has no WHERE), production asks
  for the server's name, and then it runs for real in one transaction, kept
  only if it changes as many rows again. Recorded in History. No ALTER, DROP,
  TRUNCATE or CREATE; MyISAM tables are refused (a change to them can't be
  undone). **History** (every query
  you ran here, with rows / time or the error; click to run again) and
  **Saved** queries (*Save…* names the statement at the cursor; rename,
  delete) are on the right, kept per app in `db-queries.json` in the data
  folder: only the SQL, never rows. Footer: the SQL that ran, how long it
  took, *Copy SQL* and *Edit as query*.
  Nothing connects from the Mac: a short PHP script runs in the app's folder
  over ssh, as the owner of its `storage/` (like Queues), reads the app's
  database config the way Laravel does (its .env or cached config, without
  booting the app) and connects with Laravel's own connector, so the password
  never leaves the server. MySQL, MariaDB, Postgres and SQLite. Every query
  (all but a cell edit) runs in a read-only transaction (SQLite: `query_only`), so the database
  itself refuses writes; only SELECT, WITH, SHOW, DESCRIBE and EXPLAIN are
  sent, one statement at a time, no locking reads, each stopped after 10 s.
  Rows are kept only while the tab is open.
  **Export** (⤓ above the tables): an SQL dump saved straight to this Mac
  (Downloads, or a folder you pick; nothing is left on the server), of every
  table or the ones you tick (with their sizes), structure and data or
  structure only, DROP … IF EXISTS or not, gzip (on the server, so less to
  bring over) or not. Always one consistent snapshot: a single read-only
  transaction, so every table is as it was at the same moment and InnoDB
  tables aren't locked (MyISAM ones aren't covered). MySQL / MariaDB and
  SQLite are dumped by Kemudi (CREATE statements as the server gives them,
  batched INSERTs, binary as hex, times in UTC, views after the tables they
  use, DEFINER left out; no triggers, routines or events); Postgres by
  pg_dump on the server. Progress (table, rows, size) and Stop (the partial
  file is removed). Needs ssh (not AWS Session Manager servers).
- **Health** (a server tab ▸ *Health*, or right-click a server): read-only
  checks. **SSL**: every name in the nginx/Apache vhosts (not `_`, regex or
  wildcard names), checked against the certificate actually served (from
  the server itself: `openssl s_client` to 127.0.0.1:443 with the name, no
  call from this Mac): days left, expiry, issuer, the app it serves, *wrong
  cert* when it isn't for that name, *renewed on disk* when the file is newer
  than what's served (reload the web server), and what renews them (certbot
  timer / cron / acme.sh). Sites on plain HTTP (an nginx vhost with no 443
  and no certificate, names no HTTPS vhost already serves) show as *http
  only* with **Get certificate**: `certbot --nginx -d … --redirect` in a
  terminal tab, as root (production asks first; DNS must point at the
  server; *Check again* afterwards). If certbot's last run failed it says so, with
  the reason from its log (e.g. `--manual` DNS-challenge certificates,
  which can't renew unattended). **System**: OS, kernel, uptime, pending
  updates (and security ones), reboot needed, the usual services (one that
  keeps failing to start, which systemd retries so it never shows as
  failed, in red with its number of tries) and any failed unit, and the
  **Workers**: each Supervisor program's state, or that Supervisor isn't
  running; click a service for **Status / Start / Stop / Restart**
  (`systemctl`, run as an action in a tab: production asks first, Stop and
  Restart count as danger, all in History). Inspect ▸ Supervisor does the
  same for each program (click its name). Root comes as for every built-in
  that needs it: directly as root, else `sudo` (your saved password is
  offered at its prompt), else `sudo su -c …` where sudoers allows only
  `/bin/su` without a password (also used by nginx test & reload, certbot
  and Apply Supervisor changes). **Apps**: PHP and Laravel versions, APP_ENV, APP_DEBUG (red
  when on in production), and **composer audit** on request (known
  vulnerabilities in composer.lock; asks packagist from the server, as the
  app's owner, cache in /tmp/kemudi-composer-<owner>). Certificates are
  also checked in the background (see *Background checks*); a Health check
  counts as that check.
  **Let's Encrypt (certbot)** lists certbot's certificates (domains, days
  left, how they renew). One issued with a **manual DNS challenge** (e.g. a
  wildcard), which certbot's timer can't renew, gets **Renew…**: Kemudi
  starts certbot on the server (`certonly --manual --preferred-challenges
  dns --force-renewal`, same domains) with a small hook that waits at each
  challenge, shows the TXT record to add (name and value, with Copy), checks
  the domain's own nameservers with `dig` (and Google's resolver) until it's
  there, then lets certbot go on. Afterwards nginx (or Apache) is tested
  and reloaded, the hook is taken back out of the renewal config, and the
  temporary folder is removed. *Stop* cancels it and leaves the certificate
  as it was. Recorded in History.
- **Fine-tune** (a server tab ▸ *Tune*, or right-click a server): looks
  at the server (read-only: CPUs, RAM, swap, load; each PHP-FPM version's
  pools, how big their workers are and how often they hit
  `pm.max_children`; OPcache and memory_limit; MySQL's buffer pool against
  its InnoDB data and max_connections against the busiest moment, logging in
  as root or with /etc/mysql/debian.cnf; nginx; the PHP files in the apps)
  and suggests settings, each with current → suggested and why. A memory
  plan keeps room for the system and other services, keeps what PHP-FPM has
  now (half again for a version that hit its limit), grows MySQL's buffer
  pool into what's left, and shares any spare room out; limits are only
  lowered when memory is really overcommitted. Covers `pm.max_children` (and
  spares that fit), `pm.max_requests`, OPcache (`max_accelerated_files` for
  the apps' file count, memory, interned strings), `memory_limit = -1`,
  MySQL, nginx (`worker_processes`, `worker_connections`, `gzip_types`,
  `server_tokens`), a swap file when there's none, `vm.swappiness`.
  Optional ones start unticked. **Apply**: every file is backed up first;
  php.ini changes go in `conf.d/99-kemudi.ini`, MySQL's in
  `99-kemudi.cnf` (and live when MySQL allows it, else at its next
  restart), sysctl in `/etc/sysctl.d/60-kemudi.conf`; pool files and
  nginx.conf are edited in place. PHP-FPM and nginx are tested
  (`php-fpm -t`, `nginx -t`) and reloaded, or put back if the test fails.
  Production needs the server's name typed. **Undo last tuning** restores
  every file, MySQL and sysctl value and removes a swap file it made, then
  tests and reloads (backups in /root/.kemudi-tune/). Recorded in History.
- **New vhost** (an app tab ▸ Web server ▸ *New vhost*; the main button when
  no vhost serves the app): a Laravel nginx vhost (only `index.php` runs;
  any other `.php` gets a 404, so a planted file neither runs nor downloads) from a few choices:
  domains, file name, root (`<app>/public`), the PHP-FPM socket (found on the
  server, the app's PHP version picked), HTTPS (HTTP only, an existing Let's
  Encrypt certificate with an HTTP→HTTPS redirect, or certbot afterwards),
  upload limit and own log files. The config is shown live in CodeMirror and
  can be edited (*Regenerate* undoes that). Creating writes
  `sites-available/<name>` (root 644), links it into `sites-enabled` and runs
  `nginx -t`; if that fails both are removed again. An existing file is never
  replaced. Then **Reload nginx now** and, for certbot, **Get certificate**
  (`sudo certbot --nginx -d …` in a tab, as it may ask questions; DNS must
  point to the server).
- Edits follow symlinks for every file (e.g. a deployer `current/.env` →
  `shared/.env`), and backups made in the same second never collide.
- **SSH key** (a server's Settings): **Install on <host>** copies one of your public
  keys to the server with `ssh-copy-id -o RemoteCommand=none -i
  ~/.ssh/<key>.pub <host>` in a tab (it asks for the server's password once:
  the Fill chip works there; a key that's already there is skipped). Then
  **Test connection**. With no key yet, **Create a key** runs `ssh-keygen -t
  ed25519` in a tab. At an ssh password prompt in a server's tab the chip also
  offers **Use a key instead**.
- **Passwords** (Kemudi Devops ▸ **Passwords…** ⇧⌘K, Home ▸ Passwords, ⌘K):
  a list of saved passwords, each with a name, optional username and notes;
  **Generate** makes a random one and opens its options under the field
  (length 8–64, uppercase / lowercase / numbers / symbols, **New**, **Copy**,
  remembered; look-alikes I O l 0 1 left out, at least one of each kind
  chosen) with a strength bar; the same field sets a basic auth login.
  **Copy password** puts a saved one on the
  clipboard (cleared after 45 s if it's still there). Saved passwords are
  never shown again. At any password prompt in any tab (`[sudo] password
  for …:`, `user@host's password:`, `Password:`, a key passphrase…) a yellow chip
  at the terminal's top right (it glows as it appears) says who's asking and
  offers **Fill <best match>** and **Other…**; ⌘⇧P opens the picker anytime
  (without a prompt in sight it asks twice, as the password would show on
  screen). Nothing is typed on its own; Rust types it into the tab, so the
  value never reaches the web view. An entry can be the **sudo password on**
  some servers: it's suggested first at their sudo prompts and used (via
  sudo's askpass, on ssh's stdin, never a command line) when saving
  root-owned files there. Each entry has a **kind** (OS user, Database, Web
  login, Other) and can be **a login on** some servers: it's suggested first
  at password prompts in their tabs (a Database one at mysql's `Enter
  password:`). Encrypted in `vault.bin` with the one Keychain
  key; History records fills by name only.
- **Logins** (a server's Overview): how ssh reaches it (user@address · port ·
  jump · key, from ~/.ssh/config; **Edit** opens its Settings), the saved
  passwords that are logins on it or its sudo password (username, click to
  copy; **Password** copies it, cleared after 45 s; ✎ edits it in Passwords),
  **+ OS user / + Database / + Web login / + Other** to save a new one already
  linked to the server, and **Notes** for the server (free text, ⌘S saves),
  encrypted in `vault.bin` with the passwords. Never written to the server. `KEMUDI_KEYCHAIN_SERVICE=…` gives
  a test copy its own Keychain item.
- **Server monitor**: right-click a server → **Monitor** (or the Monitor
  button on its page / Home) opens a monitor tab: CPU % with a 5-minute
  sparkline and load, memory and swap, each disk (amber ≥ 80%, red ≥ 90%),
  and the top 10 processes by CPU or by memory (click a PID to copy it; right-click a process, or its ⋯, to investigate: Details, Watch it live, Process tree, Open files & connections run in a shell pane under the monitor; Trace system calls… and Stop it… type `sudo strace`/`kill` there for you to confirm with ↵). Every
  5 s while visible, over
  your own SSH (keys/agent, one shared connection via ControlMaster, socket
  in ~/.ssh/kemudi-cm-*) by a read-only script: nothing installed, no sudo.
  Linux servers only; splits like any tab (⌘D next to it opens an ssh shell).
  Thresholds (amber / red): CPU 80/90%, memory 80/90%, disk 80/90%, swap
  50/80%, 1-minute load per core 1/2; a card turns amber/red with its worst
  metric.
- **Claude (MCP)**: Kemudi is also an MCP server, so a Claude session can
  list and run your workflows ("run Deploy MyLesen Stg"). Add it once:

  ```bash
  claude mcp add kemudi -s user -- "/Applications/Kemudi Devops.app/Contents/MacOS/kemudi" --mcp
  ```

  (or the dev build: `src-tauri/target/debug/kemudi --mcp`). Tools:
  `list_workflows`, `run_workflow` (by id or name, optional `from_step`;
  waits up to 10 minutes and returns each step's result and output, else a
  run id), `get_run`, `recent_runs`. `kemudi --mcp` talks to the running
  Kemudi app through a private Unix socket in its data folder (mode 600; no
  network). Runs start in the Workflows tab like any other: you watch them,
  answer their prompts, can stop them. One that touches production needs
  your confirmation, where Settings ▸ Claude (MCP) says: **in Kemudi** (the
  default: Kemudi comes to the front with its run dialog, "Claude asked to
  run this"; type the name and Run, or Cancel, and Claude is told no) or
  **in Claude** (Claude is told which name to ask for, e.g. "Acme Prod" or
  AP, asks you in the chat and passes what you typed as `confirm`; Kemudi
  runs it only if it matches). With Kemudi closed, Claude is told to open it.
- **Maintenance mode and basic auth** (what was the Dashboard): a switch
  per app for **Laravel** (live or maintenance mode) and **basic auth** (on
  or off), on its card in the server's **Apps** section (a server's
  right-click menu ▸ Apps) and, with the details (bypass link, stopped
  workers, which vhost, notes), at the top of the app's **Overview**.
  - *Maintenance*: `artisan down` / `up` (in the app's path, or its
    `current/`), run as the owner of its `storage/`. Down can come with a
    **bypass link** (`--secret`, Laravel 8+): `<url>/<secret>` lets you in,
    in that browser; it's copied for you and shown in the app's Overview.
    Before it goes down, the dialog looks (read-only) at what keeps running:
    its Supervisor programs (a `queue:work` worker pauses by itself in
    maintenance mode; one with `--force`, or not Laravel's, keeps going),
    cron lines naming its folder (`schedule:run` skips its tasks while it's
    down; a command cron runs directly doesn't), and tasks scheduled
    `->evenInMaintenanceMode()`. Tick workers to **stop them too**
    (`supervisorctl stop`, needs sudo); going live again starts the ones
    Kemudi stopped (remembered on this Mac, shown in its Overview).
  - *Basic auth*: nginx only, put where the vhost keeps it:
    - a vhost that switches by host (`auth_basic $auth_required;` with
      `map $host $auth_required { app.example.com "Restricted Area"; default off; }`
      and a `$auth_user_file` map likewise): the app's host line is added to
      or taken out of those maps (in the file nginx uses: a variable mapped
      in two files only takes the last one loaded, and the Apps section says
      so). The host is the app's URL, else its server_name (with the
      folder put into a wildcard's `(?<name>…)`).
    - a vhost without basic auth: Kemudi's lines in each server block
      whose root is the app's (`<path>/public`, `<path>/current/public`),
      between `# kemudi:auth begin` / `end`. A vhost shared by many apps
      (`root /opt/www/$app/public`) still gets it **per app**: one block
      that turns it on with `if ($app = "crm")`.
    - a literal `auth_basic` written by hand: left alone (change it in
      Inspect).

    `nginx -t` runs first (it must already pass) and after the change; if
    it fails, every file goes back (backups in `~/.kemudi-backups`), else
    nginx is reloaded. The Apps section also says when basic auth is only in a
    location (`location /`), since other locations (`/index.php`) skip it.
  - *Logins* (htpasswd files): **Default login** (set from the Apps section's
    header; it's a Passwords entry marked *Default login for basic auth*),
    **its own** (username + password, Generate, kept in Passwords if you
    like), the one it had before, or **the same file as** one already on
    the server (e.g. a shared `/etc/nginx/.htpasswd`). New ones go in
    `/etc/nginx/kemudi-auth/<app id>`, readable by nginx's workers only.
    Passwords are hashed (apr1) on this Mac by `/usr/bin/openssl`; the
    server only gets the hash. *Change login…*
    changes it while on. Changing the default doesn't touch apps already on.
  - Root is needed for nginx: as root, passwordless sudo, or the server's
    sudo password in Passwords. Production apps ask before going down, up or
    open. Every change is in History.
- **Server setup** (Settings ▸ Server setup; also View ▸ Server Setup ⇧⌘B
  or ⌘K): what a server should
  have, as named **profiles** (`setup:` in servers.yaml, edited in the tab
  with *Edit profiles*, which starts you from a typical new-server list).
  Each server is checked against its profile: `setup: <id>` on the server,
  else `setup.default`; `setup: none` leaves it out (the tab's Profile menu
  sets it). A profile can say (anything left out isn't checked):

  ```yaml
  setup:
    default: web
    profiles:
      - id: web
        name: Laravel web server
        timezone: Asia/Kuala_Lumpur
        ntp: true                      # clock synchronised
        updates: true                  # no pending upgrades (Fix: apt upgrade)
        unattended_upgrades: true
        packages: [curl, git, unzip, nginx, supervisor, redis-server, mysql-server]
        optional_packages: [certbot, python3-certbot-nginx]   # fine either way: ○ optional, with Install
        swap: 2G                       # or true (2G); Fix: /swapfile, fstab, swappiness 10
        php: { version: "8.4", extensions: [fpm, cli, mbstring, xml, curl, mysql] }   # ppa:ondrej/php; php → 8.4
        composer: true
        mysql_secure: true             # no anonymous users, remote root, test db
        folders: [{ path: /opt/www, owner: www-data, mode: 775 }]
        users: [{ name: deploy, sudo: true, password: true }]
        firewall: { allow: ["Nginx Full"] }   # ufw; SSH is always allowed
        fail2ban: { maxretry: 3, bantime: 1h, findtime: 10m }   # or true
        auditd: true
        lynis: true
        ssh: { port: 2222, password_auth: false }   # any_port: true: any port but 22 is fine (2222: where Fix moves it)
        custom: [{ name: Node 20, check: "node -v | grep -q '^v20'", fix: "…" }]
      - id: legacy
        extends: web                   # what's set here wins; lists replace
        php: { version: "8.1", extensions: [fpm, cli, mbstring] }
  ```

  From PHP 8.5 OPcache is part of PHP itself (there's no `php8.5-opcache`),
  so `opcache` in a profile's extensions counts as there and isn't
  installed.

  The tab lists the team in front's servers, one line each (profile,
  ✓ / ✗ / ! counts); clicking one opens its own **Setup** tab (also: the
  server's right-click menu or Details ▸ Setup), a full page with each
  section (System, Packages, PHP, Database, Folders, Users, Security,
  Helpers, Firewall, SSH) as a card: every item with what was found and
  what the profile wants, a tick box (the ✗ ones ticked), **Fix** per item
  and **Fix N ticked**. **Check** (a server's, or *Check all servers*) is
  read-only, over ssh (AWS servers: each instance, through Run Command): ✓ /
  ! / ✗ / ? per item with what was found (*password logins on (set in
  /etc/ssh/sshd_config.d/50-cloud-init.conf)*, *port 22 · want 2222*,
  *missing: nginx*, *PHP 8.4.12 · not in apt: grpc*, the last Lynis
  hardening index). An optional package that isn't installed shows as ○
  *optional* (not counted as a problem, not ticked; **Install** puts it
  on). Swap's Fix makes `/swapfile` (only when there's room for it and 1G
  spare; an old one that isn't on is moved aside, never deleted; a
  `/swapfile` that's already on is left for you to resize), adds it to
  `/etc/fstab` (backed up first) and sets `vm.swappiness=10`. Settings only root can read (`sshd -T`, ufw rules,
  fail2ban's jails, MySQL) need root or sudo without a password; otherwise
  they show as ?. "Nginx Full" also counts as allowed when 80/tcp and
  443/tcp are. **Fix** (one item) and **Fix N ticked** build the steps as a
  workflow and open the run dialog (each step, *Show script*, production's
  typed name), then it runs in the Workflows tab: you watch it, answer
  prompts (sudo, a new user's password) and run again from a failed step;
  the server is checked again when it ends. apt never asks
  (`DEBIAN_FRONTEND=noninteractive`, it waits for apt's lock). SSH changes
  go in an order that can't lock you out: a key login checked first (on a
  fresh connection, not the shared one); the firewall opened for both the
  current and the new port; sshd on both ports (`00-kemudi.conf` in
  `sshd_config.d`, read first so it wins; other `Port` lines commented
  out with backups, put back if `sshd -t` refuses; Ubuntu 24.04's
  ssh.socket reloaded, or sshd run as a plain service if the socket doesn't
  pick the port up); a login on the new port; a pause for you to set
  `Port` in `~/.ssh/config` (Kemudi doesn't edit it), checked; only then
  the old port closed and passwords off; and last, checks that a key still
  gets in and a password doesn't. Setup reads sshd's port from the server itself (the
  port the server sees Kemudi's connection arrive on); when Kemudi dials
  another one (a tunnel or forward, e.g. ProxyJump to `localhost:30035` →
  the server's 22) the page says so, the firewall keeps sshd's own port
  open, and the SSH port isn't moved (that's changed where the forward
  points). *Run a Lynis audit* runs `lynis audit
  system --quick` in a terminal. Auto Scaling groups are checked only (set
  up their image instead). Passwords and app databases/certificates aren't
  part of it.
- **Helpers** (Server setup ▸ Helpers; the Health tab's Baseline section):
  git repos cloned into one folder (`/opt/www` by default, created when
  missing) and lines in root's `~/.bashrc` (e.g. an alias), checked with
  every profile (unless it says `helpers: false`). The check says whether
  each repo is there, missing, or has newer commits on its remote (asked
  with `git ls-remote`, nothing fetched), and each line is there or not. An
  `alias NAME=…` line is matched by its name: a server's own, different
  `alias NAME` is shown with what differs and kept, and two definitions are
  flagged (the last one wins). The Health tab's *Install / update* runs as
  root in the background (production asks first) and, when an alias
  differs, asks **Replace** (root's `~/.bashrc` backed up to
  `~/.bashrc.kemudi-backup-<time>` first) or **Keep mine**; Server setup's
  Fix runs the same install (keeping yours) as a workflow. Clones what's
  missing, `git pull --ff-only` what's there (local changes stop it), adds
  missing lines. Saved as one line:

  ```yaml
  baseline: { dir: /opt/www, repos: [{ name: server-tools, url: "https://github.com/acme/server-tools.git" }], bashrc: ["alias deploy='/opt/www/server-tools/deploy'"] }
  ```
- **Tab configs** (Warp-style): the **⌄** next to **+** lists them; one click
  opens a named, coloured tab whose panes each start in a folder on this Mac
  and type their commands once the prompt is ready (e.g. pull/merge/push on
  the left, `ssh app -t 'sudo su'` on the right). Same TOML format as Warp:
  yours live in `~/.config/kemudi/tab_configs/`, and Warp's
  (`~/.warp/tab_configs/`) are listed too, read-only. *New tab config…* /
  *Edit tab configs…* edit them in a form (layout presets: 1 pane, side by
  side, stacked, 3 columns, 2×3 grid); editing a Warp one saves a Kemudi copy.
  **Save as tab config…** (right-click a tab, or File ▸ Save Tab as Tab
  Config…) saves the tab as it is: its splits, each local shell in the
  folder it's in now, and each ssh pane as `ssh -t <host> 'cd <folder> &&
  exec "$SHELL" -l'` (Session Manager panes and monitors are left out).
  Kemudi's zsh and bash report their folder (OSC 7) at each prompt.
- **Tab colours**: right-click a tab for a colour (Red, Crimson, Maroon, Coral,
  Orange, Amber, Gold, Yellow, Brown, Lime, Green, Teal, Cyan, Blue, Indigo,
  Purple, Pink, Gray), rename, split or close. A server's or app's Settings have a
  *Tab colour* that new tabs for it start with (an app's wins over its
  server's); saved as `color:`.
- **SSH hosts tab** (View ▸ SSH Hosts ⇧⌘E, ⌘K, or Home ▸ SSH hosts ▸ All
  SSH hosts; a pinned tab, ⌘W closes it): every host ssh knows, in the order
  it reads them: Kemudi's (~/.ssh/config.d/kemudi.conf), your
  ~/.ssh/config, and files it includes (wildcard `Host *` blocks aren't
  listed). One row each with Address, User, Port, Key, Jump host, `+N` for
  other options (hover: LocalForward, ForwardAgent…), which file it's in,
  and the servers that use it (click one for its page). Filter by any of
  those. Per row: **Test** (a non-interactive login; the reason shows on the
  row when it fails), **ssh** (a shell tab), **Duplicate** (a new host with
  its settings), **Delete** (Kemudi's hosts; it says which servers use it).
  **Test all** tests the shown hosts four at a time. Click a row to see or
  edit it (your own hosts move into Kemudi's file when edited, as below);
  hosts from other included files stay where they are.
- **SSH hosts without editing ~/.ssh/config by hand**: in a server's Settings,
  pick an existing SSH host (Kemudi shows what it resolves to) or type a new
  name (a new server's page has **New host from an address**, which names
  it after the server) and fill in Address, User, Port, Key and Jump host.
  **Key** lists your keys in ~/.ssh with your usual one first and picked
  for a new host: the key your ssh config names most, else id_ed25519,
  id_ecdsa, id_rsa (or none: ssh-agent and ssh's defaults). New hosts go to
  `~/.ssh/config.d/kemudi.conf` (mode 600), which `~/.ssh/config` includes
  with one line added at the top (the original is backed up once to
  `~/.ssh/config.kemudi-backup`), so `ssh <name>` works in any terminal.
  A host from your own ~/.ssh/config shows its Address, User, Port, Key and
  Jump host filled in from its `Host` block; change one and save, and Kemudi
  moves that block into its own file (your config backed up first to
  `~/.ssh/config.kemudi-backup-<time>`) with the change, so `ssh <name>`
  keeps working everywhere. A block it can't move (a `Host` line naming
  several hosts, an Include in it, a host from an included file) is shown
  read-only with the reason.
  **Test connection** tries a non-interactive login and says what's wrong.
  Passwords are never stored: a password-only server asks in the terminal.
- `servers[].host` is an `~/.ssh/config` alias (or `user@host`).
- Hosts with a `RemoteCommand` in ~/.ssh/config (e.g. `sudo -i`): ssh won't
  combine it with a command, so Kemudi's read-only commands (monitor, disk
  checks, Detect, Test connection) skip it; shells and actions on a host whose
  RemoteCommand is `sudo …` run as root through `sudo -H bash -lc` instead
  (keeping the intent); with any other RemoteCommand the ssh button logs in
  plainly so it runs, and actions skip it.
- **Toolbar** (the title bar, right): check all servers now (spins while
  checks run), new terminal, SSH to host, add server, Passwords, SSH hosts,
  Settings, a search field that opens ⌘K, and the actions panel (⌘J).
  Tabs are pills in the same style: the one in front is raised (dark for a
  terminal, like the terminal under it), a coloured tab gets a soft tint,
  and a production tab a red dot.
- **Actions panel (right, ⌘J)** shows the buttons for the app or server
  selected on the left, grouped: *Only this app*, *All apps* (shared),
  *Only this server*, *All servers* (shared). Each group's **+** adds an
  action there (name, command, on the server or this Mac, danger). Shared
  actions can be hidden on one app (*Hidden here* lists them, with Show).
- **Snippets page** (View ▸ Snippets, ⇧⌘S, ⌘K, or *Manage* in the panel's
  Snippets tab): a pinned tab for managing them. It lists every snippet, with
  each one's team, a filter and a team picker. The picked one opens in a
  full-size editor: name, a big command box, team, notes. Save with ⌘S;
  Revert, Duplicate, Make action…, Copy, Insert (into the terminal you were
  last in) and Delete are there too. New and Edit, from anywhere (including
  *Save command as snippet…*), open it here. Snippets are global, not tied to
  a server: insert them into any terminal. A team only decides when one is
  listed (*Every team*: always).
- **Snippets** (the panel's second tab): commands you use often, each with a
  name and optional notes, saved to `~/.config/kemudi/snippets.yaml` (plain
  text: no passwords). Click one to see it; **Insert** types it at the prompt
  of the terminal in front without pressing ↵ (several lines go in as one
  paste), **Run** also presses ↵ (asks first in a production tab), plus Copy,
  Edit, **Duplicate** (a new snippet starting as a copy) and Delete. **Make action…** opens Add action with its name and command
  filled in, letting you pick where it goes (this app, all apps, this server,
  all servers) and optionally delete the snippet. Right-click a command in a
  terminal ▸ *Save command as snippet…*; ⌘K finds snippets by name, command or
  notes (↵ inserts).
- **This Mac** in the Actions panel: with a shell on this Mac in front, the panel
  switches to what runs there. It shows your **workflows**, and your **snippets**
  as one-click **Commands**: click types one into the shell, ⌥-click also presses
  ↵, right-click edits it. It also shows the **shared actions** (*All apps* and
  *All servers*, plus your team's), to run in that shell: `{{ app.path }}` becomes
  `.` (the folder the shell is in), with no server PHP version or branch. A
  dangerous one (◆), or ⌥-click, shows the command to check first.
- **A server's action in your local shell**: with a shell on this Mac in front
  (say your own checkout), right-click an action ▸ **Type into ‹that tab›…**. It
  shows the command, editable, and types it at that prompt, to migrate your local
  database, for example. Nothing runs on the server, so its confirmations don't
  apply. Server paths in the command (`cd {{ app.path }}`) are the server's: edit
  them first.
- **Running an action in the shell you're in**: when the tab in front is an
  idle shell on the action's server (for an app's action: that app's shell,
  e.g. its *ssh* button), the action is typed at that prompt instead of
  opening a tab (same guardrails, recorded in History like *Send to current
  tab*); the tab keeps its name and stays your shell.
- **Running an action again**: if its tab from the last run is still open
  and idle at the shell prompt, the command runs there again (typed at the
  prompt, recorded in History like *Send to current tab*), keeping the
  scrollback and whatever you did in that shell since; the tab's ✓/✗ follows
  the new run. Otherwise (still running, closed, or no shell integration) it
  opens a new tab. After an action the tab stays a live shell, also after
  commands that run an interactive `bash -lic …` (deploy aliases), and
  Ctrl+C stops just the command.
- **Right-click an action button** for Run, **Edit… (name and command)**,
  **Duplicate…** (Add action filled in with "<name> copy", its command as
  written and its danger mark, starting where the original lives; pick
  another place if you like), how much it
  asks before running, **Mark as danger** (the red ◆; for this app/server only),
  **Delete** / **Reset to the shared one** / **Hide**. Edit command changes what the button runs and
  saves it (validated first; nothing runs). When the command
  comes from the shared global `actions:` entry you choose: only this app
  (Kemudi adds an override) or everywhere.
- **servers.yaml stays out of sight**: everything is edited in the UI, and
  the app never names the file. Only if it gets broken by hand does the
  sidebar show "Settings file, line N: …" with **Open at line N** (Sublime
  Text, VS Code or PhpStorm, whichever is installed first; `editor:` in the
  file chooses).
- The **ssh** button on a server opens a shell there; on an app it opens the
  shell already `cd`'d into the app's `path`.
- An app's `branch` and `php` are optional in the sample templates: without
  them Git pull runs `git pull` on the current branch and PHP is plain `php`.
- **Environments** `prod | staging | qa | dev` (QA in teal). A server has
  one, and each app can set its own (an app's Settings ▸ Environment; default: the
  server's), e.g. a staging app on a production server. An app's actions,
  .env, cron and shell tab follow the app's; what touches the whole server
  (its ssh tab, vhosts, Supervisor, server actions, nginx/Supervisor/certbot
  built-ins) follows the server's, so a server should be at least as strict
  as its strictest app (its page says so otherwise). The sidebar tags an app
  whose environment differs; templates get `{{ app.env }}` next to
  `{{ server.env }}`.
- `env: prod | staging | qa | dev`; `vpn: none | openfortivpn | globalprotect`
  (VPN servers need `vpn_check: { host, port }`; openfortivpn needs `vpn_connect`).
- `actions.app` / `actions.server` run over SSH; `actions.local` run on this Mac.
- Per-server or per-app `actions:` lists override by `id`
  (`{ id: migrate, disabled: true }`, or a new `{ id, label, run, danger, local }`).
- Templates use `{{ server.* }}` and `{{ app.* }}` (plus `app.vars`). Undefined
  variables are errors; values are shell-quoted automatically (`| raw` to opt out).
- Any other top-level name is a **parameter**, asked for when the action runs:
  `nc -vz -w 5 {{ ip }} {{ port }}` opens a small form for `ip` and `port`, with
  the command shown live underneath, then goes through the usual preview/confirm
  rules. `{{ port | default('22') }}` or `{% if tag is defined %}` makes one
  optional. The last values are remembered per action (not ones whose name
  contains pass/secret/token/key); the palette shows `<ip>` placeholders.
  A command with a placeholder left in never runs.

Action tabs run `ssh -t <host> '<command>; …marker…; exec $SHELL -l'`, so the
tab stays a live shell afterwards and Ctrl+C stops the command, not the tab.
⌥-click runs a one-off edit: the confirm dialog opens with the command ready
to change for this run only (servers.yaml is untouched), whatever the
confirmation level; in the staging/dev dialog ⌘↵ runs and ⌥↵ types it into
the current tab.

### AWS Auto Scaling groups

A server can be an Auto Scaling group instead of one ssh host. Kemudi doesn't
store its instances: it asks the AWS CLI for the running ones each time you use
the group, and reaches each instance through Session Manager
(`aws ssm start-session`). You need the AWS CLI and `session-manager-plugin`
(`brew install awscli session-manager-plugin`); your AWS profiles (SSO
included) work as they do in a terminal. Nothing is looked up in the
background.

```yaml
servers:
  - id: shop-web
    name: Shop web
    env: staging
    asg: { name: shop-web-asg, profile: acme-staging }   # region: …, root: false
    apps:
      - { id: shop, path: /var/www/shop }
```

To add one in the app, open **Add server** and set *Connects with* to **AWS
AWS Session Manager**. Pick the AWS profile first (suggested from
`~/.aws/config`) and, if it isn't the profile's own, the region. Under Group, Kemudi lists the
groups that profile can see, with their instance counts: click one to use it.
If the field is empty, Kemudi proposes one: the only group, or the one whose
name best matches the server's. Then choose whether to run as root (`sudo`, the
default) or as Session Manager's own user, and click **Find instances** to check.

- **Shells.** The server's `all` button (also double-click, or **Shells on all
  instances**) opens one tab with a pane per instance: side by side, or in two
  rows when there are four or more. **Type in all panes** is on, so what you type
  goes to every instance. An app's shells start in the app's folder.
- **Actions.** An action on the group, or on one of its apps, runs on every
  instance at once, one pane each. Each pane shows its own ✓/✗, and History
  gets one row per instance. If the tab in front is the group's shells, idle at
  their prompts, the action is typed into all of them instead. Prompts such as
  git credentials or a migration's yes/no are answered once, for all instances,
  because Type in all panes is on. The usual confirmations still apply.
- **Fixed instances.** For instances that aren't in a group, set *Instances*
  to **Instance ids** and list them (`asg: { instances: [i-0123456789abcdef0],
  profile: acme-staging }`). Everything else works the same.
- **One instance.** Right-click ▸ **Shell on one instance…** (also **One
  instance…** on the server's Overview, and in ⌘K) lists the running instances
  with their IPs; click one to open a shell on just that instance.
- **Database port forwarding.** Right-click ▸ **Forward a database port…** (also
  **Forward DB…**, and in ⌘K) works like an `aws-db-fwdport` script. It lists
  the RDS databases and Aurora clusters the profile can see and proposes the one
  whose name fits the server (`shop-web-asg` → `shop-web-mysql`). Pick a local
  port (33060 by default). The instance is only the tunnel's hop, since any of
  them can reach the database, so the first one is used unless you change it. A tab then keeps
  `127.0.0.1:<port>` forwarded to the database
  (`AWS-StartPortForwardingSessionToRemoteHost`); close it or press Ctrl+C to
  stop. Kemudi remembers your last choices for each server.
- **Files, Logs and Inspect** work on AWS servers too, through Session Manager.
  Instances in a group are alike, so these read one instance: the oldest
  running one. Files shows which ("10.0.1.5 · changes to all 2"). Changes
  (saving a file, uploading, renaming, deleting, new files or folders,
  permissions, paste) go to **every** instance, so they stay alike. Downloads
  stream through a Session Manager session. Uploads go to each instance in small
  pieces (up to 2 MB). Logs has an instance switch, because each instance writes
  its own logs; a read is capped at 16 KB to fit Session Manager's output, and
  Load earlier fetches more. Inspect's service actions (restart a worker…) run
  on every instance, like any action. Expect about 2 seconds per step, since
  each read is an AWS API call.
- **Discover apps** works on a group too. It runs its read-only script on one of
  the instances, since a group's instances are alike, through `aws ssm
  send-command` (as root, output back without a terminal). The app form's
  Detect buttons work the same way.
- **Monitor and Queues** work too, each with an instance switch. Monitor shows
  one instance's CPU, memory, disks and processes. Queues shows one instance's
  workers; queue sizes and failed jobs are the app's own, so they're shared.
  Retrying, forgetting and flushing failed jobs, and `queue:restart`, run once.
  Restarting a Supervisor program runs on every instance.
- Health, Fine-tune and New app are per machine, so they don't appear for a
  group yet. Workflows can't run steps on a group yet,
  because Session Manager doesn't return the remote command's exit status.

## Guardrails

Each action has a confirmation level, set per action with `confirm:` or with
the toggle in its confirm dialog / right-click menu (which edits servers.yaml):

| `confirm:` | a click… |
|---|---|
| `none` | runs (⌥-click still lets you edit first) |
| `warn` | shows the full command; one click to run |
| `type` | shows the command; type a name to run: the **app**'s for an app's action (or a workflow pinned to an app), else the **server**'s. The name as shown, its id, or the initials on its badge (Back Office Prod → `bop`), in any case. Server-wide built-ins (nginx, Supervisor, certbot) ask for the server |

Without `confirm:`, the default is: prod + `danger` → `type`, prod or
`danger` → `warn`, otherwise `none`.

- **Reachability**: each server's dot is a 2 s TCP probe, every 5 minutes
  (Settings ▸ Checks), on window
  focus, and when you click the dot. Target: `vpn_check`, else `check`, else what
  `ssh -G <alias>` resolves (the first ProxyJump hop if any).
- **VPN gate**: SSH actions on a server with `vpn:` set probe first (in the UI
  and again in the backend). If it's down you get Retry / Connect VPN;
  openfortivpn's `vpn_connect` runs in a local tab so sudo can prompt.
- **Audit log**: every run (server, app, action, exact command, edited flag,
  exit code when detectable) goes to SQLite at
  `~/Library/Application Support/kemudi/audit.db` (`KEMUDI_DATA_DIR` overrides).
  ⌘Y opens History: search, filter (workflow runs or actions, env, exit, date), Re-run (through the same guardrails).

## Polish

- **Notifications**: an action that runs longer than 10 s and finishes while
  its tab isn't in front (or Kemudi isn't focused) posts a macOS notification.
- **Restore**: window size/position and open tabs come back on launch. Tabs
  reconnect only when you first look at them, and action tabs return as plain
  shells: nothing is ever re-run.
- **Flaky networks**: unless your ssh config sets its own, Kemudi's ssh gives
  up on a connect after 5 s and retries on a fresh connection (up to 8
  times), and shares one connection per host (`ControlMaster`, socket
  `~/.ssh/kemudi-cm-*`, kept 2 min after the last tab closes; keepalive every
  15 s). Once a host is connected, new panes, actions, Inspect and Monitor
  reuse it, so they open instantly. Some routes drop a share of new
  connections outright, and without this ssh would wait ~75 s and fail.
- **Reconnect**: when a shell or ssh tab's process ends (you typed `exit`, the
  connection dropped or timed out), press ↵ in it to start it again in place.
  Action tabs don't do this, since that would re-run the action.

## Command blocks

Like Warp, every command and its output form a block: right-click in a
terminal for **Copy command**, **Copy output**, **Copy command and output**,
**Select output**; ⇧⌘C / ⌥⇧⌘C copy the last command / output. Failed commands
get a red bar. This uses shell integration (OSC 133) without touching your
dotfiles: local zsh loads your own startup files through a Kemudi `ZDOTDIR`,
and remote shells start bash with a temporary rcfile that sources your
profile and deletes itself. Turn it off with `terminal: { shell_integration: false }`.

At a prompt, **click anywhere in the command you're typing** to put the cursor
there (Kemudi sends the shell ←/→ presses, so it works in zsh and bash, local
or over SSH). Clicking past the end goes to the end without accepting a grey
zsh-autosuggestion. Drag still selects text; full-screen apps (vim, htop) get
their clicks as usual.

It edits like a text field too: **⌘A** selects the command you're typing
(anywhere else, the whole terminal), and with part of the command selected,
typing or Backspace replaces it, **⌘V** pastes over it and **⌘X** cuts it.
**⌘C** copies any selection.

## Development note

`pnpm tauri dev` runs the app through `src-tauri/scripts/dev-sign-run.sh`
(set in `src-tauri/.cargo/config.toml`), which signs each dev build with
your Apple Development identity and the fixed identifier `dev.kemudi.app`.
Unsigned dev builds get a new code signature on every rebuild, so macOS
asked again for Keychain access each time; signed, *Always Allow* sticks.
`KEMUDI_SIGN_IDENTITY="…"` picks another identity, `=none` skips signing.

A second copy for testing next to your real one:
`open -n --env KEMUDI_QUIET=1 --env KEMUDI_DATA_DIR=/tmp/k --env
KEMUDI_KEYCHAIN_SERVICE=dev.kemudi.app.test "…/Kemudi Devops.app"`.
`KEMUDI_QUIET` turns off background checks and notifications (disk alerts),
`KEMUDI_DATA_DIR` keeps its History/session/vault apart, and
`KEMUDI_KEYCHAIN_SERVICE` gives it its own Keychain item (no password prompt
for the real one).

In `pnpm tauri dev`, editing a store file (`src/stores/*`) or anything it
imports reloads the whole page instead of hot-swapping it: a hot-swapped store
would be a second, empty copy that shortcuts and menus keep using (⌘W and ⌘A
would seem to stop working). Tabs come back through session restore.

## Shortcuts

| Keys | Action |
|---|---|
| ⌘K | Search everything (`pull akaun stg`, an IP, `3306`): actions, apps (URL, path, repo), servers by where they ssh to (`Hostname`, port, user from ~/.ssh/config), ssh hosts with no server (↵ opens ssh), tabs, commands, workflows (their steps' commands too), what needs attention, the last security check's findings, and past commands (3+ letters; ↵ opens History searching it); ↵ runs, ⌘↵ edits first |
| ⌘T | New local shell tab |
| ⌥⌘T | SSH to a host alias from `~/.ssh/config` |
| ⌘W | Close the pane (the tab goes with its last pane). Settings ▸ *Ask before ⌘W closes a tab* makes it ask first (↵ closes, esc keeps it) |
| ⇧⌘T | Reopen what you closed last (up to 20 back): a tab comes back with its splits and colour, a pane goes back next to its old neighbour. Shells start fresh where they were (a local shell in its last folder, ssh in its app's folder); nothing re-runs and scrollback is gone. Workflow runs aren't kept (they're in History). Also File ▸ Reopen Closed Tab and ⌘K |
| ⌘1–8, ⌘9 | Go to tab n, last tab |
| ⇧⌘[ / ⇧⌘] | Previous / next tab |
| ⌘F | Find in terminal |
| ⌘A | Select the command being typed (else everything) |
| ⌘J | Show/hide the Actions panel (it hides by itself on Home, Workflows, Snippets and History, and is back on tabs and server/app pages) |
| ⌘⇧P | Fill a saved password (picker) |
| ⇧⌘K | Passwords |
| ⇧⌘S | Snippets page: add, edit, organise (again: back where you were) |
| ⇧⌘B | Settings ▸ Server setup: profiles, helpers, each server's profile (again: back where you were) |
| ⇧⌘E | SSH hosts: every host in your ssh config, with test, edit, duplicate (again: back where you were) |
| ⌘D / ⇧⌘D | Split the pane right / down (same server and folder; an action pane gives a shell there) |
| ⇧⌘L / ⌥⇧⌘L | Split right / down with a shell on this Mac (also the terminal's and the tab's right-click menus) |
| ⇧⌘H | Home (also View ▸ Home) |
| ⌥⌘ ← → ↑ ↓ | Move between panes |
| ⌥⌘I | Type in all panes of the tab (on/off): what you type goes to every terminal pane, like Warp's synchronized inputs (and iTerm's broadcast input). The panes get a pink outline and the tab a ⌨ badge; it's off again when Kemudi restarts |
| ⇧⌘C / ⌥⇧⌘C | Copy last command / its output |
| ⌘, | Settings: a pinned tab (again: back where you were); Save in its header |
| ⌘Y | History |
| ⇧⌘R | Workflows tab (its runs; again: back). Also View ▸ Workflows, ⌘K, and *Runs* on Home's Workflows card |
| / | Focus the sidebar filter |
| double-click tab | Rename; middle-click closes; drag a tab to move it along the strip (Home stays first; ⌘1–9 follow the new order; the order, pinned tabs' places included, is kept across restarts) |
| Kemudi ▸ Environment… | PATH, ssh-agent and tools the terminals see |

## Status

- [x] M1 Scaffold + one local terminal
- [x] M2 Tabs + SSH (in the Claude Design look)
- [x] M3 Config, sidebar, actions
- [x] M4 Guardrails (prod confirmations, VPN preflight, audit log, History)
- [x] M5 ⌘K palette + polish (notifications, window + tab restore)
- [x] M6 Nginx vhost generator
- [x] Log viewer (follows the newest daily / rotated file)
- [x] Queue health (workers, waiting and failed jobs, scheduler)
- [x] File actions: copy / cut / paste, duplicate, find by name or contents, download a folder (.tar.gz)
- [x] Health checks: SSL expiry (what nginx actually serves), OS updates and reboot needed, services, disk usage (a snapshot), APP_DEBUG on production, PHP / Laravel versions, `composer audit` on demand
- [x] Server fine-tuning: suggest settings from the server's RAM / CPUs and current load (PHP-FPM `pm.*` and `memory_limit`, OPcache, MySQL `innodb_buffer_pool_size` / connections, nginx workers / `client_max_body_size`, swap, `sysctl` like `vm.swappiness`), show current vs suggested with why, apply with a backup and a test (`nginx -t`, `php-fpm -t`) and roll back
- [ ] Git-pull deploy with a preview (incoming commits, migrations, composer.lock) and one-click rollback to the previous commit
- [ ] Run a command on several servers at once (one pane each, ✓/✗ summary)
- [ ] Claude button (parked)

## Versioning and releases

Versions follow semver: `package.json`, `src-tauri/tauri.conf.json` and `src-tauri/Cargo.toml`
always carry the same version, and `CHANGELOG.md` lists what changed in each one.

```bash
pnpm release patch        # or minor, major, or an exact 1.2.3; --dry-run to preview
```

`pnpm release` bumps all three versions, adds a CHANGELOG section built from the commit
subjects since the last tag, then commits `Release vX.Y.Z`, tags it and pushes.

Pushing the tag starts `.github/workflows/release.yml`, which:

- builds a universal `.app` and `.dmg`
- signs them with the Developer ID and notarizes them
- signs the updater bundle
- publishes the GitHub release, with that CHANGELOG section as its notes, plus the
  `latest.json` that Check for Updates reads

### One-time setup

1. **Updater key.** Updates are signed with a minisign key: the private half is
   `~/.tauri/kemudi-updater.key` and the public half is in `tauri.conf.json`
   (`plugins.updater.pubkey`). Back the private key up. If it's lost, installed copies
   can't verify any future update, and people would have to download a new copy by hand.
   ```bash
   gh secret set TAURI_SIGNING_PRIVATE_KEY < ~/.tauri/kemudi-updater.key
   gh secret set TAURI_SIGNING_PRIVATE_KEY_PASSWORD --body ""
   ```
2. **Developer ID.** You need the Apple Developer Program.
   1. Create a *Developer ID Application* certificate (Xcode ▸ Settings ▸ Accounts ▸
      Manage Certificates ▸ + ▸ Developer ID Application).
   2. In Keychain Access, export it with its private key as a `.p12`, protected by a
      password.
   3. Set the secrets:
      ```bash
      base64 -i DeveloperID.p12 | gh secret set APPLE_CERTIFICATE
      gh secret set APPLE_CERTIFICATE_PASSWORD        # the .p12's password
      gh secret set APPLE_SIGNING_IDENTITY            # e.g. Developer ID Application: Your Name (TEAMID)
      ```
      `security find-identity -v -p codesigning` shows the exact identity name.
3. **Notarization.** You need an app-specific password, made at account.apple.com ▸
   Sign-In and Security ▸ App-Specific Passwords.
   ```bash
   gh secret set APPLE_ID                          # your Apple ID email
   gh secret set APPLE_PASSWORD                    # the app-specific password
   gh secret set APPLE_TEAM_ID                     # the 10-character team ID
   ```

If the Apple secrets aren't set, the workflow still builds, but the app is only
ad-hoc signed. In that case, people open it the first time with right-click ▸ Open, or by
allowing it in System Settings ▸ Privacy & Security. The updater key is always required.

## License

[MIT](LICENSE)
