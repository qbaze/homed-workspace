# homed-workspace

Per-client isolated work environments on Arch Linux: each client is a separate
`systemd-homed` user (encrypted home), mapped to an XFCE workspace of the same
name. Commands launched on a given workspace run as that dedicated user — with
working audio and without constant password prompts.

The command you actually run is `runas`:

```bash
runas firefox        # on workspace 'clientA' -> Firefox as user clientA
```

> **Scope:** XFCE + X11 + systemd-homed. This is a personal workflow packaged up,
> not a general-purpose tool. It won't work on Wayland/GNOME/KDE without changes.

## How it works

On the first command for a client, `runas` activates that client's encrypted home
with `homectl activate` (in a small terminal, so you can type the password — the
home encryption key). `enable-linger` keeps `user@UID.service` alive, so every
later command is injected via `machinectl shell` into the running user manager —
no password, working audio. The password is entered once per client per boot.

Why not `su -l`: it cannot hold a homed home reference (`su -l` fails with "Called
without reference on home taken"), so `homectl activate` is used instead. A side
effect is that the login keyring is not auto-unlocked — see **Keyring** below.

## Install

```bash
# from the AUR (once published):
#   yay -S homed-workspace-git
# locally from the repo:
makepkg -si
```

Requirement: your account is in the `wheel` group (polkit authorisation relies on
it; such a user can already `sudo su - X`, so this grants no new privilege).

The `runas` command and audio work immediately. To also tear down client sessions
automatically when you log out, install the logout hook explicitly:

```bash
sudo homed-workspace-setup            # reverse: sudo homed-workspace-setup --undo
```

This adds one `optional` `pam_exec` line to your display manager's PAM stack. The
package does **not** do this during installation — it does not modify files owned
by other packages without your explicit consent. Being `optional`, it cannot lock
you out of login.

## Security — read this

This is a **UID boundary, not a sandbox.** It protects each client's files and
profile via a separate encrypted home. However:

- **X11 does not isolate clients.** `runas` grants the client user access to your X
  server via `xhost +si:localuser:` (least-privilege, not `xhost +`) and revokes it
  on logout. While access is granted, a client process can in principle log
  keystrokes or capture other windows. If you need hard display isolation, look at
  Wayland or xpra-per-user.
- **The shared audio socket** (`/run/homed-workspace/pulse-<uid>`,
  `client.access=unrestricted`) is reachable by other local UIDs. In the "all users
  are your own accounts" model this is irrelevant; on a box with untrusted local
  users, disable audio or tunnel it per session.

## Keyring

`runas` activates the client's encrypted home but does **not** unlock its login
keyring (GNOME Keyring). Unlocking a keyring needs a password-carrying PAM login,
which neither `homectl activate` nor `machinectl shell` (authorised via polkit,
not a password) provide — so apps that store secrets in the system keyring will
prompt on first use.

Recommended approach: since the home is already encrypted (and only mounts after
the homed password), point apps at their own in-home store instead of the system
keyring — the encryption you already have is the real protection:

- Chromium/Brave: launch with `--password-store=basic` (secrets kept in the
  profile inside the encrypted home).
- Firefox: uses its own password store; optionally set a primary password.

A wired-in solution (e.g. app defaults per client) is a possible future addition.

## Workspace-change notifications (optional)

A small service pops a desktop notification with the workspace name whenever you
switch — handy since the workspace name is the client you're about to act as. It
is **event-driven** where the WM supports it (X11 via the `_NET_CURRENT_DESKTOP`
root property with `xprop -spy`; Sway via `swaymsg subscribe`) and falls back to
light polling elsewhere. All of that is hidden behind `watch_ws()` in the shared
library, so it works the same across window managers.

Opt-in, per user (no root):

```bash
systemctl --user enable --now homed-workspace-notify.service
```

Needs `libnotify` (for `notify-send`); on X11, `xorg-xprop` upgrades it from
polling to true events.

The unit is `WantedBy=default.target`, **not** `graphical-session.target`: that
target is only started by desktops integrated with the systemd user session
(GNOME does, XFCE does not), so hanging the unit off it would leave it
enabled-but-dead until started by hand. Because the user manager may start before
X — and without `DISPLAY`/`XAUTHORITY` in its environment — the service discovers
the X socket itself and exits non-zero if it cannot attach yet; `Restart=always`
then retries until the session is up.

If you prefer to push the session environment into systemd instead, add this once
to your session startup: `dbus-update-activation-environment --systemd DISPLAY XAUTHORITY`.

## Workspace overlay (optional)

A persistent, always-on-top, click-through label in a screen corner showing the
current workspace name (i.e. the client you're acting as). It sits above every
window — including client windows, since they share your X server — and passes
clicks through, so it never gets in the way. Opt-in, per user:

```bash
systemctl --user enable --now homed-workspace-overlay.service
```

Needs `python-gobject` + `gtk3`, and a running compositor for the 50% translucent
background (xfwm4's compositor is fine). Tunable via environment:
`HW_OVERLAY_CORNER` (top-right/top-left/bottom-right/bottom-left), `HW_OVERLAY_OPACITY`
(badge background, 0.0–1.0), `HW_OVERLAY_TEXT_OPACITY` (the text itself, 0.0–1.0),
`HW_OVERLAY_MARGIN` (px). It reads the workspace name from the same
`current_ws` in the shared library, so it stays in sync with everything else.

## Commands

| command | purpose |
|---|---|
| `runas <cmd>` | run `<cmd>` as the client owning the current workspace |
| `homed-workspace-new-client [-g grp] [-s shell] <name>` | provision a client account: homed home + working tree + guardrails |
| `homed-workspace-remove-client [-y] <name>` | tear down a client account: deactivate + wipe encrypted home (`homectl remove`) |
| `homed-workspace-setup [--undo]` | install/remove the logout hook (DM PAM) |
| `homed-workspace-logout` | tear down client sessions (also runs on your logout) |
| `homed-workspace-notify` | notify on workspace change (run via the `--user` service) |
| `homed-workspace-overlay` | persistent workspace-name overlay (run via the `--user` service) |
| `homed-workspace-timetrack` | per-client time tracking (timewarrior) on workspace switch (`--user` service) |
| `homed-workspace-tidy [client]` | move drifted client windows back to their workspace (`-n` to preview) |
| `homed-workspace-tray` | panel tray icon with a dropdown switcher (activate / switch / log out / tidy windows) |

## Time tracking (optional)

`homed-workspace-timetrack` clocks your time per client using
[timewarrior](https://timewarrior.net/): switch onto a client's workspace and it
runs `timew start <client>`, switch away and it stops. The data lives in **your**
`~/.timewarrior`, never in a client home, so it survives `homectl remove` and
stays private to you.

```sh
sudo pacman -S timew xprintidle xorg-xprop   # timew = timewarrior; xprintidle = idle-stop; xprop = event-driven switches
systemctl --user enable --now homed-workspace-timetrack.service
```

Switches are detected **event-driven** (`xprop -spy` on X11, via `watch_ws`) — no
polling. The only periodic work is the idle check, and only while an interval is
open; sitting on the main workspace costs nothing. The tray likewise refreshes
**event-driven**, watching the timewarrior data dir with inotify (`Gio`).

Tune via environment (unit drop-in or `~/.config/environment.d/*.conf`):
`HW_TIMETRACK_IDLE` (pause after N idle seconds on X11; `0` disables),
`HW_TIMETRACK_IGNORE` (space-separated workspaces to never track),
`HW_TIMETRACK_POLL` (idle re-check cadence while tracking, seconds — not switch
latency, which is instant).

The tray's "Time" row shows the current client and when it started; its "Time ▸"
submenu lists per-client today/month totals, Stop tracking and a summary. Bill
from timewarrior directly, e.g. `timew summary :month <client>`. "Stop tracking"
is undone on your next switch if you're still on that client's workspace — it's
for manual mode or when you're off any client workspace.

## Portability

Workspace detection and change-watching live in `/usr/lib/homed-workspace/lib.sh`
(`current_ws` / `watch_ws`), backend-switched per WM: X11 (wmctrl/xprop) today,
with Sway (swaymsg) and Hyprland (hyprctl) branches in place. Adding a WM means
filling one branch — the commands on top don't change.

## Uninstall

```bash
sudo homed-workspace-setup --undo     # remove the logout hook first
sudo pacman -R homed-workspace-git
```

## Caveats

- **homed + linger can be finicky** — after long inactivity homed may deactivate a
  home and the client will ask for its password again.

## License

MIT.
