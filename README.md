# quickscope

A lightweight tool to launch `gamescope` sessions on an isolated TTY via custom user configurations.

## Installation

Run `makepkg -sif && rm -rf src/ pkg/ *.pkg.tar.zst` in the repository root to build and install the tool while keeping your directory completely clean.

## Configuration

The application is configured post-installation via your user's configuration directory.

### Customizing the Session

Modify or create your configuration options inside `~/.config/quickscope/config`.

Inside this file, you can customize environment variables, tweak resolutions, specify TTY targets, and adjust flags passed directly into the `gamescope` instance.

### Pre and Post Hooks

The configuration script supports optional pre and post hooks to trigger custom scripts or automation commands right before the session spins up and immediately after it closes down.

This is useful for automation tasks like using `cec-client` to wake up a TV and switch to the correct HDMI input when the session starts, and sending a standby command to power the TV off once the gamescope instance exits.

---

## Credits

This project is built using logic, concepts, and techniques adapted from the steam-using-gamescope-guide (https://github.com/shahnawazshahin/steam-using-gamescope-guide) by shahnawazshahin.

## License

GPL-3.0
