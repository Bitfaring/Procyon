# Using Procyon

How to use Procyon day to day, how to remove it, and what it does not do yet. For installing it, see the
[README](../README.md).

## Getting around

Pick a screen in the sidebar, or use the keyboard:

| Shortcut | Action |
| --- | --- |
| `⌘1` … `⌘9` | Overview, Processes, CPU, Memory, GPU, Disk, Network, Startup, Services |
| `⌘K` | Command palette: jump to a screen, run a command, act on an app |
| `⌘F` | Find a process |
| `⌘I` | Get Info on the selected process |
| `⌘⌫` | End Task |
| `⌥⌘⌫` | Force Quit |
| `⇧⌥⌘⌫` | End Process Tree |
| `⇧⌘P` | Pause or resume updates |
| `⌘,` | Settings |

On Windows and Linux, `Ctrl` stands in for `⌘`: `Ctrl+1`…`Ctrl+9` for the screens, `Ctrl+K` for the palette,
`Ctrl+F` to find, `Ctrl+I` for Get Info, `Delete` or `Ctrl+Backspace` for End Task, `Shift+Delete` or
`Ctrl+Alt+Backspace` for Force Quit, `Ctrl+Shift+Alt+Backspace` for End Process Tree, `Ctrl+Shift+P` to pause,
`Ctrl+,` for Settings and `Ctrl+Q` to quit.

## Ending a process

Select a process in **Processes** and press `⌘⌫` (or use the **Process** menu or the ⌘K palette). Procyon asks for confirmation before
ending system processes and shows what the process does, if it knows. The kernel, `launchd` and Procyon
itself are protected and can't be ended.

## Full access

Procyon runs as your normal user. Processes owned by root show `—` with a lock icon until you click
**Unlock Full Access** (the banner on Processes, Startup or Services, or in the ⌘K palette). macOS then asks
you to allow Procyon's helper in **System Settings → General → Login Items**. You only do this once, and you
need an administrator account.

Full access lets Procyon show every process, act on other users' processes, raise priority, and manage
system services. To take it back, open **Settings → Full access**: **Turn Off Full Access** disconnects for now and
keeps the helper approved, **Remove Administrator Helper** also unregisters it from Login Items. Both are in the ⌘K
palette too.

On Windows there is no helper: **Unlock Full Access** (the banner on Processes, Startup or Services, Settings, or
the `Ctrl+K` palette) restarts Procyon as administrator through the usual User Account Control prompt. Without it,
Procyon still lists every process with its CPU, memory and disk use, but other users' command lines and open
files stay hidden, their processes can't be ended, and services and machine-wide startup entries can't be changed.

On Linux there is no helper either: Procyon reads every process's CPU and memory as your user, systemd asks for
your password (through the desktop's polkit dialog) when you start, stop or switch a system service, and
machine-wide startup entries are switched with a per-user override, as GNOME and KDE do. **Unlock Full Access**
restarts Procyon as root through `pkexec`, which lets it end other users' processes, raise priority and read
their command lines, files and disk use.

## Menu bar

Closing the window keeps Procyon running in the menu bar instead of the Dock. Choose what the menu bar
shows (CPU, memory, network, GPU, temperature, battery) in **Settings → Menu bar**. Click the menu bar item and
choose **Open Procyon** to bring the window back, or **Quit** to exit.

## Alerts

**Settings → Alerts** sends a notification when CPU, memory, memory pressure, CPU temperature, or a single
app's CPU or memory stays over a threshold for a time you choose.

## History

**History** keeps one sample a minute for 24 hours, so you can see what was slowing your Mac down earlier.
Pick a metric and a range (1, 6 or 24 hours), then click the chart or a peak to see the busiest apps at that
moment. You can turn recording off or clear it in Settings. It uses a few MB in
`~/Library/Application Support/Procyon`.

## Uninstall

On macOS:

1. If you unlocked full access, open **Settings → Full access** and click **Remove Administrator Helper**.
2. Quit Procyon and move it from Applications to the Trash, or run `brew uninstall --cask procyon`.
3. Optionally, delete its history: `~/Library/Application Support/Procyon`
   (`brew uninstall --cask --zap procyon` removes it along with the settings).

On Windows, quit Procyon (right-click its tray icon → Quit), delete the folder you unzipped it into, and
optionally delete the settings key `HKEY_CURRENT_USER\Software\Procyon`.

On Linux, quit Procyon (`Ctrl+Q`) and run `sudo apt remove procyon` if you installed the .deb. From the
tarball, delete `bin/procyon`, `share/applications/dev.procyon.Procyon.desktop`,
`share/metainfo/dev.procyon.Procyon.metainfo.xml`, `share/icons/hicolor/512x512/apps/dev.procyon.Procyon.png`
and `share/licenses/procyon` from where you unpacked it. Optionally delete `~/.config/procyon` and
`~/.local/share/procyon`.

## Known limitations

- The interface is English only.
- Not available on macOS: CPU affinity, GPU encode/decode usage, fan speeds, and closing another process's
  network connection.
- Not yet on Windows: per-app energy (Windows has no energy counters) and the menu bar style widget (the tray
  icon shows the chosen metrics in its tooltip). Per-process network and the list of apps preventing sleep need
  Full Access (administrator rights), as Windows itself requires for them.
  Temperatures come from the ACPI thermal zones (the motherboard sensors the firmware publishes, not the CPU die, which needs a kernel driver; a zone whose reading never moves is labelled as the board's) and the system drive, which not every PC exposes.
  GPU temperature is read for NVIDIA cards only (AMD and Intel: not yet).
- On Linux, per-app network counts TCP only (QUIC and other UDP traffic, much of a browser's video, has no
  per-socket counters) and only your own apps without Full Access; a new connection is counted from the moment
  Procyon finds it (within 3 seconds). Overall GPU usage on Intel is how long the GPU was awake, which reads a
  little high at light loads. The tray icon needs a desktop that hosts one (KDE, XFCE, Cinnamon, Ubuntu's
  GNOME), and the figures beside it (**Settings → Notification area**) one that shows labels (Ubuntu's GNOME;
  KDE puts them in the tooltip); on plain GNOME, **Keep running in the background** keeps Procyon sampling with
  the window closed.
  Not yet: per-app energy (RAPL is root-only).

