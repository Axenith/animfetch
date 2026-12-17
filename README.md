<h1 align="center">animfetch 🧊</h1>
<div align="center">

An animated system fetch you can work inside. The art stays pinned at the top of
the screen while your prompt and command output scroll below it. Linux and
macOS.


[![version](https://img.shields.io/github/v/release/Andrew-Velox/animfetch?color=5cd5fb&style=flat-square)](https://github.com/Andrew-Velox/animfetch/releases)
[![stars](https://img.shields.io/github/stars/Andrew-Velox/animfetch?label=stars&color=5cd5fb&style=flat-square)](https://github.com/Andrew-Velox/animfetch)
[![license](https://img.shields.io/github/license/Andrew-Velox/animfetch?color=5cd5fb&style=flat-square)](LICENSE)
[![platform](https://img.shields.io/badge/platform-Linux%20%7C%20macOS-5cd5fb?style=flat-square)](https://github.com/Andrew-Velox/animfetch)
[![issues](https://img.shields.io/github/issues/Andrew-Velox/animfetch?color=5cd5fb&style=flat-square)](https://github.com/Andrew-Velox/animfetch/issues)<!-- loc-start -->
<!-- ![Lines of Rust](https://img.shields.io/badge/lines_of_Rust-4307-orange?style=flat-square) -->

<!-- loc-end -->

</div>

https://github.com/user-attachments/assets/daf9703f-69a7-4042-9893-5ba3943dcefd

## Animations

Plain animations take the colours of your theme. Coloured ones bring their own.

| | |
|---|---|
| Plain | `blackhole`, `butterfly`, `cat-run`, `cat-tail`, `chicken-run`, `deer-run`, `dolphin-swim`, `earth`, `fox-run`, `girl-dance`, `horse-run`, `icosahedron`, `rabbit-run`, `saturn`, `squirrel-run`, `suba-cat`, `tree`, `yin-yang` |
| Coloured | `bat`, `bird`, `boxing`, `coelho`, `conejito`, `dragon`, `fire`, `fire2`, `gojo-dance`, `gojo-dance2`, `mew`, `morty-dance`, `osaka-spin`, `pikachu`, `rabbit-sit`, `rocket` |
| Grown | `bonsai`, `maple`: see [Bonsai](docs/DOCUMENTATION.md#bonsai) |

To see them move, run `animfetch animation`: it lists them by kind and previews each one live as you move through the list.

Pick one with `-a <name>`, or set the default with `--set <name>`.

## Install

Arch Linux:

```sh
paru -S animfetch-bin      # or animfetch-git to build from source
```
Nix / NixOS:

Run without installing:

```sh
nix run github:Andrew-Velox/animfetch
```

Or add animfetch to your own `flake.nix`:

```nix
{
  inputs.animfetch.url = "github:Andrew-Velox/animfetch";
}
```

Then add it to your NixOS packages:

```nix
environment.systemPackages = [
  inputs.animfetch.packages.${pkgs.stdenv.hostPlatform.system}.default
];
```

or with Home Manager:

```nix
home.packages = [
  inputs.animfetch.packages.${pkgs.stdenv.hostPlatform.system}.default
];
```

Any Linux or macOS, prebuilt binary, no Rust needed:

```sh
curl -fsSL https://raw.githubusercontent.com/Andrew-Velox/animfetch/main/install.sh | sh
```

Goes to `~/.local/bin`, or `/usr/local/bin` as root; `ANIMFETCH_BINDIR`
overrides. Tarballs are on the [releases page][releases]. macOS support is
new; if something looks off there, please open an issue.

From source, with Rust 1.88 or newer:

```sh
cargo install --locked --git https://github.com/Andrew-Velox/animfetch
```

[releases]: https://github.com/Andrew-Velox/animfetch/releases/latest

## Usage

```sh
animfetch --pin      # pin above your own shell, keep animating in background
animfetch --play     # animate in place for a few seconds, then exit
animfetch --once     # print one static frame and exit
animfetch            # interactive: animfetch owns the prompt
```

`--pin` is the one you want. It sets a scroll region so the top rows never
scroll, then detaches and paints them while your own shell runs underneath with
its history, completion and aliases intact. Undo with `animfetch --unpin`.

```sh
animfetch -a cat-tail        # different animation, this run only
animfetch --style quad       # half (default), quad, ramp, or raw
animfetch --no-color         # everything in shades of grey
```

Piping the output, or `NO_COLOR=1`, drops to the static path automatically.

### In your shell startup

`~/.bashrc` or `~/.zshrc`:

```sh
[[ $- == *i* ]] && command -v animfetch >/dev/null && animfetch --pin
```

`~/.config/fish/config.fish`:

```fish
status is-interactive; and type -q animfetch; and animfetch --pin
```

The guards keep it out of scripts and `scp`, which break on unexpected output.
Never use bare `animfetch` here, since it waits for input.

## More

Everything else is in the **[full documentation](docs/DOCUMENTATION.md)**:

- [Usage options](docs/DOCUMENTATION.md#usage) and [keeping your scrollback in kitty](docs/DOCUMENTATION.md#keeping-your-scrollback-kitty) (optional, needs a few kitty settings)
- [Bonsai and maple](docs/DOCUMENTATION.md#bonsai)
- [Themes](docs/DOCUMENTATION.md#themes) and [presets](docs/DOCUMENTATION.md#presets)
- [Styles and layouts](docs/DOCUMENTATION.md#styles-and-layouts) and [choosing an animation](docs/DOCUMENTATION.md#choosing-an-animation)
- [Borders](docs/DOCUMENTATION.md#borders)
- [Configuration](docs/DOCUMENTATION.md#configuration): info styles, renaming and replacing rows

## Stargazers ⭐

![Stargazers](.github/assets/stargazers.svg)


## Credits

Some animations are redrawn as ASCII from [RunCat][runcat] by
[kyome22][kyome], used under the Apache License 2.0.

[runcat]: https://github.com/kyome22/menubar_runcat
[kyome]: https://github.com/kyome22


<hr>

