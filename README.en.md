# umbriel-config

[Русский](README.md) · English

Personal Umbriel Wayland compositor configuration managed with chezmoi.
Supported release: **Umbriel 1.0.0**.

## Structure

`.chezmoiroot` selects `home/` as the source root. `home/private_dot_config/`
maps to `~/.config`. Under it:

| Path | Purpose |
| --- | --- |
| `umbriel/config.toml` | Main configuration and relative includes |
| `umbriel/core.toml` | Session startup, environment, overview and scratchpads |
| `umbriel/input.toml` | Keyboard, pointer, touchpad gestures and focus |
| `umbriel/outputs.toml` | Output modes, placement, rotation, scaling and layout overrides |
| `umbriel/layout.toml` | Window layout, gaps and size presets |
| `umbriel/appearance.toml` | Decorations, blur and fallback colors |
| `umbriel/animations.toml` | Animation styles and timing |
| `umbriel/window-rules.toml` | Window and layer rules |
| `umbriel/keybinds/{general,windows,workspaces,desktop}.toml` | General, window, workspace and desktop shortcuts, respectively |
| `xdg-desktop-portal/umbriel-portals.conf` | Umbriel session portal backend selection |

## Requirements and deployment

Use Umbriel 1.0.0, chezmoi, Git and Bash. For the configured session and bindings,
install the components you use separately: Noctalia, Kitty, Firefox, Qalculate GTK,
btop, `wpctl`, `playerctl`, `pavucontrol` and `brightnessctl`. The portal config
selects the Umbriel and GTK backends, GNOME Keyring for secrets and Luciole with
GTK fallback for file selection. The ASUS NumberPad user service and the local
`~/.local/bin/user-status-led` helper are hardware-specific and not shipped here.

Clone the repository if needed, then run the checks from its root:

```bash
git clone https://github.com/vovanbl411/umbriel-config.git
cd umbriel-config
```

```bash
umbriel --version
umbriel config validate --json -c "$PWD/home/private_dot_config/umbriel/config.toml"

cz=(chezmoi -c /dev/null --config-format toml --source "$PWD"
    --destination "$HOME" --cache "$PWD/.git/chezmoi-cache"
    --persistent-state "$PWD/.git/chezmoi-state.boltdb")
"${cz[@]}" managed
"${cz[@]}" diff --no-pager
"${cz[@]}" apply --dry-run --verbose
```

Expect `umbriel 1.0.0`, `"valid": true` and `"diagnostics": []`. This uses a
regular Git checkout, bypasses global chezmoi settings and keeps instance state
and cache in `.git/`. After reviewing the diff, the owner can deploy in the same
shell. Apply writes managed paths and enforces private permissions on `~/.config`.
The final command validates the deployed configuration, including available
optional files.

```bash
"${cz[@]}" apply --interactive
umbriel config validate --json -c "$HOME/.config/umbriel/config.toml"
```

## Update and roll back

Edit the Git source, validate with Umbriel 1.0.0, preview, then deploy. To roll
back, revert the relevant Git commit(s) on a review branch and repeat those
checks before deployment. Removing a source entry does not delete its old live copy.

## Shortcuts and gestures

`Mod` is `Super`.

| Binding or setting | Configured behavior |
| --- | --- |
| `Mod+Shift+Slash` | Open the shortcut cheatsheet |
| `Mod+O` / four-finger swipe up | Toggle Overview |
| `Mod+Shift+O` / four-finger swipe down | Toggle Spread, showing windows from all workspaces and outputs on the initiating output |
| `Mod+Shift+F` / `Mod+Alt+F` | Toggle fullscreen / windowed fullscreen |
| `Mod+Alt+Equal` / `Mod+Alt+Minus` / `Mod+Alt+0` | Zoom output in / out / reset |
| `input.tiled_edge_resize = true` | Enable tiled-window edge resizing; this is an input setting, not a keybind |

## Noctalia, local effects and hardware

Noctalia owns `~/.config/umbriel/noctalia.toml`; chezmoi neither deploys nor
removes it. On a fresh setup, deploy the Umbriel config first. Then, in Noctalia
(which starts with this session), enable **Umbriel** under **Settings → Templates →
Compositors**. The built-in template writes `noctalia.toml`; the optional include
is already in `config.toml`. Without the generated file, Umbriel uses the base
configuration.

The `acous_audio` and `acous_audio_16` presets are optional local includes. Their
third-party definitions and shaders are not distributed or managed by chezmoi;
missing copies are fine and existing copies are preserved. Neither preset is
selected for rendering by this configuration.

Output matching uses connector names or monitor descriptions, including serial
identifiers. The modes and positions suit the owner's hardware. On another
machine, review `outputs.toml` and `window-rules.toml`, which also places some
apps on named outputs.
