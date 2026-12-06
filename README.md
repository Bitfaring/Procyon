# Procyon

A lightweight, open-source task manager for macOS, Windows and Linux. See what is using your CPU, memory, disk,
network, GPU and battery, find out what a process is, and stop the ones you don't need.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/overview-dark.png">
  <img src="docs/screenshots/overview-light.png" alt="Procyon's Overview screen">
</picture>

## Features

- **Processes**: CPU, memory, disk, network, GPU and power per process, as a list, grouped by app or as a tree.
  End, force quit, suspend and change priority.
- **Live charts**: CPU per core, memory and swap, disk, network, GPU and temperatures.
- **Startup and Services**: turn login items, launch agents and services on or off.
- **History**: the last 24 hours of every metric; click a spike to see which apps caused it.
- **Files & Ports**: listening ports, connections, open files, and who is using a file or disk.
- **Plain-language explanations** of about 110 common processes, and whether each one is safe to end.
- **Menu bar widget, alerts** and a **command palette** (`⌘K` / `Ctrl+K`), in light and dark mode.

Sampling uses about 0.5% of one core. More screenshots are in [docs/screenshots](docs/screenshots).

## Install

| Platform | Requirements | Get it |
| --- | --- | --- |
| macOS | macOS 14 or later, Apple Silicon or Intel | `brew install --cask bitfaring/tap/procyon`, or `Procyon-x.y.z.dmg` |
| Windows | Windows 10 1809 or later, 64-bit | `Procyon-x.y.z-windows-x64.zip`: unzip and run `Procyon.exe` |
| Linux | GTK 4.12+, x86-64 (Ubuntu 24.04, Fedora 39, Debian 13 or newer) | `sudo apt install ./procyon_x.y.z_amd64.deb`, or the `.tar.gz` |

Downloads are on the [Releases page](https://github.com/Bitfaring/Procyon/releases/latest), each with a `.sha256`
checksum. The macOS app is signed and notarized. The Windows build is not code-signed yet, so SmartScreen may ask
once (More info → Run anyway). To install the Linux tarball, unpack it into `~/.local`:

```sh
tar -xzf Procyon-x.y.z-linux-x86_64.tar.gz --strip-components=1 -C ~/.local
```

## Usage

Pick a screen in the sidebar, or press `⌘1`…`⌘9` (`Ctrl+1`…`Ctrl+9` on Windows and Linux). To see and manage
other users' processes and system services, click **Unlock Full Access**.

Keyboard shortcuts, full access, alerts, history, uninstalling and known limitations are covered in the
[user guide](https://github.com/Bitfaring/Procyon/blob/main/docs/usage.md).

## Building from source

| Platform | You need |
| --- | --- |
| macOS | Xcode 27 on macOS 14 or later |
| Windows | Visual Studio 2022 with the C++ workload, and GNU Make (`winget install ezwinports.make`) |
| Linux | A C++20 compiler, CMake, Ninja and GTK 4 (`make tools` prints the packages for your distribution) |

```sh
git clone https://github.com/Bitfaring/Procyon.git
cd Procyon
make run    # build the app and open it
make test   # run the tests
make help   # all targets
```

On Windows, run `make tools` once first if Visual Studio's CMake component is not installed. Repo layout, CI,
releases and how the privileged helper works are in [docs/development.md](docs/development.md).

## Contributing

Bug reports, ideas and pull requests are welcome on [GitHub Issues](https://github.com/Bitfaring/Procyon/issues).
Before opening a pull request, run `make format` and `make ci`, which runs the same checks as CI.

## License

[MIT](LICENSE). The Windows and Linux apps embed the [Inter](https://github.com/rsms/inter) and
[Nunito](https://github.com/googlefonts/nunito) typefaces ([SIL Open Font License 1.1](design/fonts/LICENSE-Inter.txt))
and icons from [Lucide](https://lucide.dev) ([ISC License](design/icons/LICENSE-Lucide.txt)).
