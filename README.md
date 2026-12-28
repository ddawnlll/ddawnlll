i write code. compilers, kernels, trading infra, and the tools that sit
between me and an ai agent. whatever rabbit hole i fall into that week.

based in türkiye. open to remote work or relocating (germany).

website: [ddawnlll.dawnll.duckdns.org](https://ddawnlll.dawnll.duckdns.org/) · [türkçe](https://ddawnlll.dawnll.duckdns.org/tr/) — one html file per language, no javascript.

## now

what i pushed to most recently. public repos only, updated every night.

<!-- now:start -->
- `2026-12-28` [trade](https://github.com/ddawnlll/trade) — Binance USDT-M perpetuals research & read-only paper-trading engine (Python >=3.12, PyTorch). Zero live orders, zero API keys, sealed final slice. Phases 0-12 audited research with verified backtest parity. (python)
- `2026-12-28` [hokka-browser](https://github.com/ddawnlll/hokka-browser) — Hokka — low-RAM web browser written in Goose with V8, Scene IR, and Semantic IR (html)
- `2026-12-24` [dolmetscher](https://github.com/ddawnlll/dolmetscher) — Real-time German-to-Turkish subtitle overlay for Discord calls on Windows (swift)
- `2026-12-23` [pi-visualize](https://github.com/ddawnlll/pi-visualize) — Rich terminal and browser visualizations for Pi and Pi-Bolt: charts, tables, progress, Mermaid, D2, LaTeX, SVG/HTML, images, artifacts, streaming fences. (typescript)
- `2026-12-23` [pi-vgui](https://github.com/ddawnlll/pi-vgui) — Olive green and gold, straight out of 2004. A VGUI-inspired theme for the Pi coding agent.
- `2026-12-23` [pi-vgui-ember](https://github.com/ddawnlll/pi-vgui-ember) — Olive green and gold, straight out of 2004. A VGUI-inspired theme for the Pi coding agent.
<!-- now:end -->

## numbers

counted by [a small python script](scripts/update.py) in this repo, not a widget.

<!-- numbers:start -->
```
last 365 days
  commits ................... 815
  pull requests ............. 485
  issues opened ............. 1,430
  code reviews .............. 15
  private contributions ..... 0

all time
  prs opened / merged ....... 485 / 351
  issues resolved ........... 982
  prs to other projects ..... 17 (5 merged)
  public repos .............. 76

contributions per month
  2026-01                           10
  2026-02                           0
  2026-03                           3
  2026-04  #                        31
  2026-05                           8
  2026-06  #####                    138
  2026-07  #####################    555
  2026-08  #############            348
  2026-09  #######                  177
  2026-10  #############            362
  2026-11  ####################     539
  2026-12  ######################## 649

updated 2026-12-28 utc
```
<!-- numbers:end -->

## upstream

pull requests i sent to other people's projects:

<!-- upstream:start -->
- [johmaru/win32-goose](https://github.com/johmaru/win32-goose/pull/11) — feat: integrate core Win32 lanes (async_io, process_sec, system_admin, input_dev, print_font, shell_ole, crypto), open
- [johmaru/win32-goose](https://github.com/johmaru/win32-goose/pull/10) — feat(crypto): BCrypt hash/random, DPAPI, cert stores, Credential Manager, open
- [johmaru/win32-goose](https://github.com/johmaru/win32-goose/pull/9) — feat(shell_ole): OLE drop target, shell assoc/cmdline, UI Automation, IME, open
- [johmaru/win32-goose](https://github.com/johmaru/win32-goose/pull/8) — feat(print_font): printers, fonts, compatible DCs + BitBlt/PatBlt, open
- [johmaru/win32-goose](https://github.com/johmaru/win32-goose/pull/7) — feat(input_dev): low-level hooks, SendInput, raw/HID/touch/Bluetooth/camera enumeration, open
- [johmaru/win32-goose](https://github.com/johmaru/win32-goose/pull/6) — feat(system_admin): SCM, event log, locale/timezone/version, Task Scheduler & WMI, open
- [johmaru/win32-goose](https://github.com/johmaru/win32-goose/pull/5) — feat(process_sec): process memory/debug, jobs, tokens, ACL owner, open
- [johmaru/win32-goose](https://github.com/johmaru/win32-goose/pull/4) — feat(async_io): sleeper threads, IOCP, overlapped file I/O, open
- [johmaru/win32-goose](https://github.com/johmaru/win32-goose/pull/3) — ci: Windows Actions workflow (Goose v2026.6 build + test suite), open
- [voidssx1/gosh](https://github.com/voidssx1/gosh/pull/20) — docs: update README for command lists, case, here-docs, and limits, merged
<!-- upstream:end -->

## things i built

low level

- [hhcc](https://codeberg.org/dawn_ll/hhcc) — holy holy c compiler. python + llvmlite.
- [hapl](https://codeberg.org/dawn_ll/hapl) — a language where every computational entity is semantically related. [vscode extension](https://github.com/ddawnlll/hapl-vscode).
- [risc-v kernel tutorials](https://codeberg.org/dawn_ll/riscv-kernel-development-tutorials) — riscv64 kernel development, written up and on video.
- [templede](https://codeberg.org/dawn_ll/templede) — a wayland desktop environment.
- [qc2-linux](https://codeberg.org/dawn_ll/quadcast2-linux-driver) — usb backlight driver for the quadcast 2 microphone.
- [raycord](https://github.com/ddawnlll/raycord) — p2p desktop chat. rust, raylib, tokio. ed25519 identity per peer, udp lan discovery, gossip sync over tcp.

agent tooling

- [praxis](https://github.com/ddawnlll/praxis) — checks whether an ai coding agent actually finished the task. evidence-gated. [docs](https://praxis-docs-site.netlify.app).
- [hephaestus](https://github.com/ddawnlll/hephaestus) — improvement loop for any codebase, built on praxis, with an explorer / red team council.
- [my-claude](https://github.com/ddawnlll/my-claude) — claude agent client in go, opencode compatible.

trading

- [v7-engine](https://github.com/ddawnlll/v7-engine) — quant engine: simulation, alpha discovery, rl policy critic, execution. strict domain boundaries.
- [quant-edge-lab](https://github.com/ddawnlll/quant-edge-lab) — research lab for finding (or not finding) an edge.

web and other

- [designforge](https://github.com/ddawnlll/designforge) — url in, redesign blueprint out.
- [gebzefiber2](https://github.com/ddawnlll/gebzefiber2) — site for a fiber-optic repair business. a real client. [live](https://ddawnlll.github.io/gebzefiber2/).
- [my-term](https://github.com/ddawnlll/my-term) — kitty, oh my zsh, starship.

## languages

rust, zig, c, go, typescript, python, c3. depends on the task and my mood.

turkish (native), english (fluent), german (conversational).

## contact

email yusufalikaraca23@gmail.com · matrix @dawn_ll:matrix.org · discord ninetyninetyeight
· [youtube](https://youtube.com/@xfxpositions) · [codeberg](https://codeberg.org/dawn_ll/)

## a note

all repositories are maintained by me. ai tools were used for auxiliary
tasks like makefiles, documentation and code completion where appropriate.
