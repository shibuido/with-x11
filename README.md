# with-x11

> Run a command in your live X11 session — even from a tmux pane that has no idea X11 exists.

## The scenario

You SSH'd into your workstation, started tmux, did some work, detached.

Later you sit down at the keyboard. You attach the tmux session and want
to open a GUI app from that pane — `xdg-open` a PDF, pipe something into
`xclip`, watch a render in `vlc`.

It fails. `DISPLAY` is empty. Your tmux server was born before X11 was.

    $ xdg-open report.pdf
    xdg-open: no method available for opening 'report.pdf'

`with-x11` finds your live X11 session and lends it to the command:

    $ with-x11 xdg-open report.pdf              # opens in your real desktop
    $ some-pipeline | with-x11 xclip -selection clipboard
    $ with-x11 vlc rendered.mp4

## Also good for

* piping shell output into `xclip` / `xsel` from a remote tmux
* `xdg-open`-ing a freshly generated file from a build script
* cron / systemd user units that want to `notify-send` you
* `sudo -u you` shells that lost your `DISPLAY` and `XAUTHORITY`
* containers / chroots with the X socket bind-mounted in
* a second display — VNC, Xpra, `:1` while `:0` is the physical screen

## Usage

    with-x11 <command> [args...]   # run command with X11 env injected
    with-x11                       # print export lines (eval-friendly)
    source with-x11                # inject into current shell
    eval "$(with-x11)"             # same, alternative

## One-shot vs. persistent

    with-x11 cmd            # one-shot — only `cmd` sees X11
    source with-x11         # persistent — every later command in *this* shell sees X11
    eval "$(with-x11)"      # same as sourcing, works in any POSIX-ish shell

Reach for `source` when you're about to run several GUI things in the same tmux pane.
Reach for direct invocation when it's a single command and you don't want to pollute the shell.

## Install

    curl -fsSL https://raw.githubusercontent.com/shibuido/with-x11/main/with-x11 \
      -o ~/.local/bin/with-x11 && chmod +x ~/.local/bin/with-x11

Or clone the repo and put it on your `PATH`:

    git clone git@github.com:shibuido/with-x11.git
    export PATH="$PWD/with-x11:$PATH"

## How it finds your display

In order, until one works:

1. `WITH_X11_DISPLAY` / `WITH_X11_XAUTHORITY` env overrides
2. Current shell's `DISPLAY` / `XAUTHORITY` (if already set)
3. `tmux show-env` (in case tmux knows)
4. `loginctl` — your active graphical session
5. `ps` scan of your own processes
6. `/tmp/.X11-unix/` socket + `~/.Xauthority` fallback

Verified with `xdpyinfo` when available.

## Environment

| Var                   | Effect                                       |
|-----------------------|----------------------------------------------|
| `WITH_X11_DISPLAY`    | Force a specific display, skip detection     |
| `WITH_X11_XAUTHORITY` | Force a specific xauth file, skip detection  |

## Dependencies

bash 4+, coreutils. Optional: `xdpyinfo` (verify), `loginctl` (better detection), `tmux` (tmux env lookup).

## License

MIT — part of [shibuido](https://github.com/shibuido).
