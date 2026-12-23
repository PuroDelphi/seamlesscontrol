# SeamlessControl technical guide

[User guide](../README.md) · [Español](TECHNICAL.es.md) · [Physical test results](TEST-RESULTS.md) · [Detailed log (Spanish)](FEASIBILITY.md) · [Test plan (Spanish)](TESTING.md) · [Local control protocol (Spanish)](IPC.md)

The [illustrated panel guide](USER-GUIDE.md) covers the ordinary UI connection and recovery flow.

On Omarchy, `plugin/SafeTextField.qml` keeps Qt's native `TextInput` read-only even while the user types. Qt 6.12's `canPaste` clipboard-change handler returns before reading `QClipboard::mimeData()` for read-only fields. Explicit Ctrl+V instead launches `packaging/read-ui-clipboard.py`, which reads at most 4 KiB of UTF-8 text from `wl-paste` with a two-second deadline and a 256 MiB child address-space limit. The helper never streams foreign selection bytes into the shell. Python 3 is part of the Omarchy environment; direct typing and the portal file picker do not depend on this helper.

The [Windows guide](WINDOWS.md) covers the tray app's use. On Windows x64, `seamlesscontrol.exe` is a Wry/WebView2 and Tao shell around `seamlesscontrold.exe`; both executables must stay together. The app starts control as a hidden child process: it receives on first launch, then restores the last saved mode (receive, connect or stopped). Closing the window leaves it in the tray; exiting from the tray ends its processes.

The receiver advertises `_seamlesscontrol._tcp.local.` with protocol version and public fingerprint through `mdns-sd`, while the app browses that service. Discovery only supplies an address: Noise XX key pinning and six-digit pairing approval remain mandatory.

The Windows nearby list retains at most 64 computers and publishes changed snapshots at most twice per second. The locked, vendored `mdns-sd` 0.21.5 source caps its cache at 1,024 storage units and received DNS TTLs at 120 seconds. It coalesces refresh timers into 50 ms slots, processes at most 32 datagrams per socket before expiry work, and revisits unread sockets without relying on another poll edge. Delayed responses are capped at 128; orphan records and removed-service tracking are cleaned up. See the [vendor patch record](../agent/vendor/mdns-sd/SEAMLESSCONTROL-PATCH.md).

Firewall buttons elevate the agent to add inbound TCP rules for control, manual sends and copied files, plus a UDP `5353` rule for mDNS. Rules are scoped to the Private profile and LocalSubnet. The interface reports an authorization request; the elevated command reports whether the rule was applied.

Windows CI builds the GUI with a static C runtime. The release workflow builds the tagged commit and attaches a ZIP containing both executables, with a SHA-256 of the ZIP as an adjacent asset. The hidden child uses an invisible clipboard owner window without depending on a visible console.

The Windows control receiver caps concurrent TCP connections at eight and closes excess connections before spawning a worker. It starts a ten-second absolute deadline as soon as a socket takes one of those slots. The initial exchange also has a per-read I/O timeout, but trickling bytes cannot extend the absolute deadline. The deadline is cancelled only after Noise completes, before a person compares the pairing code; authenticated control then uses its normal session timeouts.

The Omarchy control receiver also caps concurrent TCP connections at eight. A single absolute ten-second deadline starts when a slot is assigned and shuts down a connection whose optional pairing preface or Noise exchange has not completed; this prevents a trickle of bytes from extending a per-read timeout indefinitely. Once Noise completes, the watchdog is cancelled and the longer timeout for human six-digit code confirmation is restored. The authenticated protocol and stored trust remain unchanged.

An active Windows receiver checks its pinned peer identity and Control/Text permissions every 50 ms from a separate watcher. Trust-store read errors fail closed; a changed or revoked identity shuts down the TCP socket even if no frames arrive. The input receiver releases held keys and buttons before the connection worker exits. The Windows source checks the same state in its capture loop. Console `revoke` waits for the active-session lease to disappear and reports an error if an older running receiver does not close.

The portable file-transfer path checks the pinned key, revocation marker, live control lease and Files permission before accepting an offer and between chunks. It checks again before publishing a completed file. A leftover lease cannot authorize a revoked identity.

The one-shot file receiver also closes a new socket after ten seconds total unless Noise authentication and the encrypted file-protocol greeting have completed. Its five-second per-read timeout still applies, but a stream of small unauthenticated fragments cannot reset the total deadline. The deadline is cancelled before a verified offer waits for the user's approval. This shared file path is used by Omarchy and Windows.

This guide covers manual operation, packaging, security, and current limits. The addresses below are **fictional examples**: source `192.168.50.10`, receiver `192.168.50.20`, LAN `192.168.50.0/24`, interface `wlan0`.

## Packaging and updates

`omarchy plugin add https://github.com/PuroDelphi/seamlesscontrol.git --enable` installs the Omarchy widget. Omarchy does not run repository install hooks. The widget's **Install agent** button opens an Omarchy terminal and runs `packaging/install-agent.sh`. This installs missing `rust`, `avahi` and `wl-clipboard` packages with `omarchy pkg add`, builds the release binary, and installs it in `~/.local/bin`. The installer records only packages it installed under `~/.local/state/seamlesscontrol/installed-packages`. Avahi is enabled for mDNS discovery when needed. Four user services are installed but left disabled. Existing service files are preserved if their contents differ from the plugin copies.

During installation and updates, Cargo writes build artifacts to `$XDG_CACHE_HOME/seamlesscontrol/target` (by default `~/.cache/seamlesscontrol/target`). This keeps build output outside the directory Omarchy watches for plugin changes. You can delete this cache between builds to free space. The next build will recreate it.

The terminal fallback is:

```bash
bash ~/.config/omarchy/plugins/seamlesscontrol.control/packaging/install-agent.sh
```

To update the widget on **each** machine, run `omarchy plugin update seamlesscontrol.control --yes`, followed by `omarchy restart shell` so the panel loads the new QML. For agent code changes, stop any active session, choose **Update agent** in the panel (or use the terminal command), then restart the agent on both ends. An already running process keeps using its old binary until restarted. Pairing keys and layout are preserved.

**Remove agent** in the panel runs `uninstall-agent.sh --remove-deps` in an Omarchy terminal. It stops and removes unchanged plugin service files, preserves modified service files, removes the binary and removes only packages recorded as installed by this plugin. Pacman will refuse removals needed by other packages. Packages that predated the plugin are never recorded. The default CLI uninstall, without `--remove-deps`, leaves packages installed. Neither path deletes `~/.config/seamlesscontrol/` (identity, peers, layout). Remove a firewall rule separately before `omarchy plugin remove seamlesscontrol.control`.

## Manual connection

On the **receiver**, run these commands in separate terminals: the listener stays in the foreground.

```bash
seamlesscontrold serve-auto 47832
```

```bash
seamlesscontrold local-address 47832
```

On the **source**, discover the receiver and pair using its actual address:

```bash
seamlesscontrold discover
seamlesscontrold pair 192.168.50.20:47832
```

`serve-auto` selects an IPv4 address using the mDNS route and advertises `_seamlesscontrol._tcp` through Avahi. Discovery needs multicast mDNS; if blocked, you can keep `serve-auto` and enter its address manually, or use `serve 192.168.50.20:47832` for a fixed address. Do not start both receivers at once.

Pairing remains open until both sides approve. Compare the six-digit code **on both computers**, in the panel or with `seamlesscontrold status` in another terminal on each computer. Approve there with `seamlesscontrold approve <six-digit-code>`; `reject` cancels. The mDNS fingerprint is only a hint; the 64-character local identity is a persistent fingerprint, not the comparison code.

For a direct connection, placing the receiver on the source layout is sufficient. The receiver learns its return edge when control begins; it does not need a reverse layout. On the source, for a receiver to the right:

```bash
seamlesscontrold topology set 192.168.50.20 1 0
seamlesscontrold connect 192.168.50.20:47832
```

`connect` infers the edge from adjacent layout cells; an explicit `right`, `left`, `top`, or `bottom` argument overrides it. Return by crossing the receiver edge toward the source, pressing Escape on the physical keyboard, or running `seamlesscontrold return` on the receiver. `seamlesscontrold emergency-stop` on the receiver disconnects and pauses new input until `seamlesscontrold resume`. On the source, `pause` and `resume` toggle capture. Stop a terminal agent with Ctrl+C.

Other useful commands: `seamlesscontrold peers`, `topology`, `topology route <IP>`, `revoke <IP>`, `diagnose`, and `latency <IP:port>`. `diagnose` reports cursor, monitor rectangles and `LOCK unlocked|locked|undetermined`; run it in the graphical session. `latency` reports encrypted round trip min/p50/p95/max, excluding capture and display delay. `rotate-key` requires a stopped agent and forces remote machines to pair again.

## Firewall

The receiver's TCP port must be reachable **from the LAN only**. The panel previews the exact detected interface, subnet, receiver IP and selected port before requesting system authorization. Its script supports `show`, `allow` and `remove` with a port argument:

```bash
bash ~/.config/omarchy/plugins/seamlesscontrol.control/packaging/firewall-lan.sh show 47832
bash ~/.config/omarchy/plugins/seamlesscontrol.control/packaging/firewall-lan.sh allow 47832
bash ~/.config/omarchy/plugins/seamlesscontrol.control/packaging/firewall-lan.sh remove 47832
```

`allow` and `remove` ask for confirmation, then use Polkit in a graphical session or sudo in a terminal. The panel has already shown the rule and confirmed the click, so it passes `--yes`; system authorization is still required. The script does not enable UFW. If the receiver address or subnet later changes, inspect `sudo ufw status numbered` and remove stale rules manually.

| Purpose | Default port on the receiver | Activation |
|---|---|---|
| Control and text clipboard | TCP `47832` | Receive control |
| Manual send to a folder | TCP `47833` | Wait for a file; one offer per run |
| File copy and paste | TCP `47834` | Windows app or Omarchy widget active |
| mDNS discovery | UDP `5353` | Receiver advertised on the LAN |

The Windows discovery browser retains at most 64 nearby computers and publishes a changed snapshot at most twice per second. A local patch to the locked `mdns-sd` 0.21.5 source caps its internal received-record cache at 1,024 storage units and received DNS TTLs at 120 seconds; see [`agent/vendor/mdns-sd/SEAMLESSCONTROL-PATCH.md`](../agent/vendor/mdns-sd/SEAMLESSCONTROL-PATCH.md). This prevents unauthenticated LAN advertisements from accumulating indefinitely inside the dependency before the UI sees them. Discovery remains untrusted until the normal pairing approval.

Each TCP port needs its own rule if blocked. File approval does not open ports or start the manual receiver.

## Protocol and other features

The source captures input through the desktop portal and EIS. The receiver injects it through Hyprland virtual input. Its virtual keyboard uses the compositor's XKB keymap to update Wayland modifier state with each key event, so combinations such as Super+V can reach Hyprland as shortcuts. Network sessions use Noise XX with pinned peer keys. The receiver permits one input owner at a time and releases held keys/buttons on disconnect. Lock state is checked through Hyprland IPC; unknown or locked state blocks injection. After Escape or a remote return, a 96 pixel rearm distance keeps the edge from capturing immediately again.

When the source locks during remote control, it disables portal capture before sending network feedback. It then waits for the source to unlock before creating another capture session. The edge remains disarmed until the pointer moves away from it. This behavior also applies to mesh capture.
When monitor zones temporarily disappear during locking or display power down, the agent defers barrier installation until valid monitor geometry returns instead of exiting on a zero-size portal region.

While the source is actively controlling another computer, the Omarchy bar widget attaches a Wayland idle inhibitor to its bar surface. This keeps Omarchy's inhibitor-aware automatic idle lock from interrupting remote work; the user can still lock manually. The inhibitor drops when control returns or the widget is unloaded.

For a temporary keyboard diagnostic, start both agent processes with `SEAMLESSCONTROL_INPUT_TRACE=1`. The source reports EIS event types and whether capture is active; the Omarchy receiver reports injected key events and the number of keys still held. It does not log key codes or typed text and is off by default. Disable it after the test.

Omarchy's Wayland selection reader limits each `wl-paste` request to eight seconds and its configured byte cap. It polls the output pipe against the same absolute deadline, including when another process retains the pipe after `wl-paste` exits. The text/image watch callback has a 30-second outer deadline so a stalled stdin read or decoder cannot block later selections. The copied-file observer shares the bounded MIME reader but does not put a short deadline on packaging a legitimate large folder. A failed selection is ignored; it does not change pairing, permissions or the active control connection.

Clipboard updates carry UTF-8 text (at most 256 KiB) or a common PNG image representation (at most 32 MiB) under the peer's existing Text/Clipboard permission and an active authenticated control session. Linux reads vector-only SVG and raster MIME types (PNG, JPEG, GIF, WebP, TIFF, BMP, ICO, DDS, OpenEXR, HDR, PNM, QOI, TGA and Farbfeld) and excludes Wayland selections marked sensitive. Windows enumerates registered image formats and supported indexed and 24/32-bit DIB/DIBV5 bitmaps. SVG conversion disables data-URL and path image resolvers and builds resvg without raster-image decoding. Before parsing with usvg, it limits SVG input to 2 MiB, 4,096 XML elements, depth 64, 16 KiB of text, 256 KiB of geometry and 512 KiB of attribute values; it rejects `<use>` references, markers, CSS styling and `stroke-dasharray` before they expand retained geometry. Before rendering, it rejects filters, masks, clipping paths, patterns and image nodes, limits the expanded render tree to 4,096 nodes and depth 64, and budgets live nested isolated RGBA surfaces plus the output to 128 MiB and cumulative layers to 256 MiB; raster MIME data uses the separate bounded decoder. Non-PNG input is decoded in a separate helper process with a system-enforced 768 MiB memory limit and a ten-second wall deadline, in addition to dimension and output limits; a failed worker drops only that clipboard update. `image::Limits::max_alloc` alone is non-strict for some codecs. Input reaches the helper over stdin and bounded PNG output returns over stdout. Accepted input is converted to PNG; animations use the first frame. On Windows receipt the agent publishes both PNG and DIBV5 representations. The PNG header constrains dimensions and pixels before forwarding. A larger or unsupported image is ignored instead of interrupting control. The application protocol is `seamlesscontrol/7`, so both agents must be updated together. The experimental 2×2 mesh mode uses `seamlesscontrold mesh 47832` on the source after all receivers are paired and placed on every layout. It authenticates each destination and releases one input owner before switching to the next. Revoking a paired identity closes its retained mesh connection regardless of input ownership; queued feedback from that connection is discarded, and revoking the current owner releases capture. Mesh clipboard, rapid handoffs and network recovery still need physical multi-machine validation.

Files use a separate Noise session and receiver approval. Both ends also require a fresh local lease for an authenticated control connection with that pinned peer; pairing alone never authorizes file sharing. Ending control removes the lease and aborts pending or in-progress transfers. In the panel, start **Wait for a file** on the receiver, choose a paired destination and a file on the source, then approve the offer on the receiver. The file port (`47833` by default) needs a separate LAN firewall rule from the control port; the panel previews and authorizes it. The panel launches `seamlesscontrold choose-file en|es` or `choose-folder en|es` as a separate process; these commands ask the existing desktop portal to choose a local path and print only that path as a JSON string. They do not open a file or begin a transfer. CLI transfer equivalents are `receive-file-auto 47833 ~/Downloads` and `send-file 192.168.50.20:47833 /path/to/file`. The UI persists a per-computer limit in MiB (1 MiB to 10 GiB; default 100 MiB), passes `SEAMLESSCONTROL_MAX_FILE_BYTES` to new file-transfer processes, and enforces it on both sender and receiver. An already running file receiver must be restarted after a change. The CLI still accepts the environment variable directly. An offered name must be one path component and cannot contain a colon, which prevents Windows drive-relative paths and alternate data stream syntax from replacing the approved receive directory. Size and SHA-256 are verified before publication. Files are never overwritten. One physical file transfer between two Omarchy machines passed on 2026-10-02; see [test results](TEST-RESULTS.md).

Copied-file transfers reuse the authenticated Noise file session on TCP `47834`, leaving the one-shot manual receiver on `47833`. The Windows app and Omarchy bar widget run a clipboard-file receiver while open. Windows reads local file and folder selections from `CF_HDROP`. Omarchy reads `text/uri-list` and the `copy`/`cut` payloads of `x-special/gnome-copied-files`, `x-special/mate-copied-files`, and `x-special/nautilus-clipboard`; KDE's `application/x-kde-cutselection` marker prevents a cut from being treated as a copy. GNOME's Recent view can put a `recent://` reference in the URI list while its GNOME payload contains the actual local `file://` URI. When needed, GIO may resolve one `recent://`, `starred://`, `search://`, or `trash://` reference to a local `file://` target. Single files use the original transfer path. Multiple files or a folder are packed into one bounded SCB1 bundle with at most 256 entries, including nested entries. Remote targets, symbolic links and unsafe relative paths are rejected; the configured size limit covers the whole package. The receiver verifies the existing authenticated file offer and SHA-256, then validates the manifest and each file hash before publishing one folder reference for Paste. These formats describe compatibility, not a physical validation of every file manager. [GIO file attributes](https://docs.gtk.org/gio/file-attributes.html) document `standard::target-uri`; [CopyQ's format reference](https://github.com/hluk/CopyQ/blob/master/docs/faq.rst) describes common file-manager clipboard MIME types.

The Windows Files page accepts OS file drops as an additional source for this transfer pipeline. Wry receives Windows `CF_HDROP` paths. Omarchy instead uses file-manager Copy and Paste or its manual chooser; its QML panel does not read foreign drop URL streams because Qt materializes them before the agent can enforce limits. The sender checks its active control session, file-size limit, staging paths and symbolic links before offering. The receiver's peer Files permission, approval mode, size limit and verified staging rules remain unchanged. Neither adapter can access a drag started in a different operating system's file manager after pointer capture crosses the desktop edge; a true cross-desktop drag requires a separate native drag data bridge for Wayland and Windows.

If exactly one peer has an active control connection, the source offers the file automatically; otherwise the source UI asks for a destination. The receiver gets a topmost Windows approval dialog or an actionable Omarchy desktop notification, plus buttons in its Files view. Omarchy sends only fixed, localized notification text over the user session D-Bus: its notification service later serializes that text into subprocess arguments. The helper accepts only a bounded language selector, so filename, sender and size remain in the SeamlessControl Files panel and never enter the system notification or its persistence-process arguments. Chosen file paths from both interfaces and Windows dropped paths reach their agents over stdin. Rejection prevents content transfer. On approval, the existing file receiver checks size and SHA-256, publishes into a unique private staging directory, and only then places a local `CF_HDROP` or URI-list reference on the receiver clipboard. The user pastes in a file manager. Staging keeps separate directories for repeated names, has a quota of at least 1 GiB or four times the configured per-file limit, and removes sessions older than seven days. The receiver needs a separate private-LAN TCP `47834` rule. The text clipboard adapter ignores file-list selections to avoid replacing them with text. The manual send workflow still accepts one regular file per offer; copied-file groups travel over the existing one-offer protocol and require group-capable agents on both computers. Native virtual Shell files remain outside its scope. Physical approval and paste of files, grouped selections and nested folders succeeded in both cross-platform directions; same-OS grouped transfers still need physical checks.

In both flows, the interface decides according to **Incoming file approval**. **Ask every time** shows the offer and waits for an action; **Accept automatically** approves authenticated offers from saved peers without a dialog. Timed mode asks for each peer's first file and keeps that peer's approval for 1–1,440 minutes. Time windows do not survive a restart; expiry of an active window returns the mode to Ask every time. Key, name, size and space checks apply in all three modes.

User services installed but not enabled: `seamlesscontrol-receiver-auto.service`, `seamlesscontrol-receiver.service`, `seamlesscontrol-sender.service`, and `seamlesscontrol-mesh.service`. The auto receiver uses `47832`. Manual service environment files in `~/.config/seamlesscontrol/` can set `SEAMLESSCONTROL_LISTEN`, `SEAMLESSCONTROL_PEER`, `SEAMLESSCONTROL_EDGE`, or `SEAMLESSCONTROL_PORT`. Enable only the chosen service per machine.

## Verification and limits

### Observed connection stall on two Omarchy machines

During a panel-started connection on 2026-10-02, the receiver reported `serve connected` and an established TCP connection. The source reported `connect connecting` with the receiver already identified for several minutes. The input-capture portal had no new session events for that attempt. After ending the stuck source process and restarting the source's `xdg-desktop-portal-hyprland` user service, a fresh connection created a portal session, obtained zones, installed the edge barrier, connected to EIS, and reached working pointer capture. This supports a stalled desktop capture setup after network authentication; the exact call that hung is not proven. A prior monitor layout change may be relevant but is not proven causal.

The panel now distinguishes network retry, authenticated capture setup and ready-to-cross states. After 15 seconds in authenticated capture setup, a UI action stops the panel-started source process, restarts only the source's Hyprland portal service, and asks the user to select Connect again. It warns that other screen-sharing apps on that source may be interrupted. The panel's normal Stop action falls back from SIGINT to SIGTERM after two seconds if the agent is stuck before entering its main loop. The receiver keeps listening. This recovery was based on the observed incident; the new button still needs a live stall test.

```bash
bash tests/firewall_lan.sh
bash tests/agent_setup_packages.sh
bash tests/uninstall_agent.sh
cargo test --manifest-path agent/Cargo.toml
cargo clippy --manifest-path agent/Cargo.toml --all-targets -- -D warnings
```

Loopback pairing, discovery, file, reconnect and roaming scripts are listed in [TESTING.md](TESTING.md). Integrated capture and injection tests require a real Omarchy session without another active agent. Two physical Omarchy machines confirmed edge return, Escape, Super+V and a file transfer. The [Windows x64 app](WINDOWS.md) shares the wire protocol. Physical Windows 11 x64 tests confirmed control, edge return, keyboard shortcuts, text clipboard, grouped file transfers, permissions, lock and sleep recovery in both directions. Larger transfers, multi-machine mesh, additional monitor layouts and network conditions remain additional scenarios; the [test record](TEST-RESULTS.md) states their scope.
