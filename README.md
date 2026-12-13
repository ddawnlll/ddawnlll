i write code. compilers, kernels, trading infra, and the tools that sit
between me and an ai agent. whatever rabbit hole i fall into that week.

based in türkiye. open to remote work or relocating (germany).

website: [ddawnlll.dawnll.duckdns.org](https://ddawnlll.dawnll.duckdns.org/) · [türkçe](https://ddawnlll.dawnll.duckdns.org/tr/) — one html file per language, no javascript.

## now

what i pushed to most recently. public repos only, updated every night.

<!-- now:start -->
- `2026-12-13` [hokka-browser](https://github.com/ddawnlll/hokka-browser) — Hokka — low-RAM web browser written in Goose with V8, Scene IR, and Semantic IR (html)
- `2026-12-13` [tishina](https://github.com/ddawnlll/tishina) — TISHINA rice — CachyOS + GNOME 51 Wayland, foot+tmux, Drift/Нигде CSS-reskinned apps, procedural Soviet-brutalist artwork. Minimum runtime noise, maximum meaning. (python)
- `2026-12-09` [ziran](https://github.com/ddawnlll/ziran) — JCode Mobile: React Native companion for JCode on a remote VPS (html)
- `2026-11-30` [ddesktop](https://github.com/ddawnlll/ddesktop) — Single-process, single-thread Wayland desktop in Goose + thin C wlroots/GPU layer (c)
- `2026-11-29` [quill-browser](https://github.com/ddawnlll/quill-browser) (python)
- `2026-11-28` [bar](https://github.com/ddawnlll/bar) — Native Wayland panel, activity monitor, and settings utility in Goose and C (c)
<!-- now:end -->

## numbers

counted by [a small python script](scripts/update.py) in this repo, not a widget.

<!-- numbers:start -->
```
last 365 days
  commits ................... 767
  pull requests ............. 435
  issues opened ............. 1,384
  code reviews .............. 15
  private contributions ..... 0

all time
  prs opened / merged ....... 435 / 334
  issues resolved ........... 962
  prs to other projects ..... 8 (5 merged)
  public repos .............. 66

contributions per month
  2026-01                           10
  2026-02                           0
  2026-03                           3
  2026-04  #                        31
  2026-05                           8
  2026-06  ######                   138
  2026-07  ######################## 555
  2026-08  ###############          348
  2026-09  ########                 177
  2026-10  ################         362
  2026-11  #######################  539
  2026-12  #####################    495

updated 2026-12-13 utc
```
<!-- numbers:end -->

## upstream

pull requests i sent to other people's projects:

<!-- upstream:start -->
- [voidssx1/gosh](https://github.com/voidssx1/gosh/pull/20) — docs: update README for command lists, case, here-docs, and limits, merged
- [voidssx1/gosh](https://github.com/voidssx1/gosh/pull/19) — feat(lexer): implement here-documents (<<EOF) and here-strings (<<<), merged
- [voidssx1/gosh](https://github.com/voidssx1/gosh/pull/18) — feat(parser): implement case ... esac statements, merged
- [voidssx1/gosh](https://github.com/voidssx1/gosh/pull/17) — feat(expansion): extend arithmetic with bitwise, comparison, logical and ternary operators, merged
- [1jehuang/jcode](https://github.com/1jehuang/jcode/pull/2132) — feat(provider): integrate Command Code via documented API and session-safe accounts, open
- [HanaokaYuzu/Gemini-API](https://github.com/HanaokaYuzu/Gemini-API/pull/347) — Discover Gemini Web extended thinking mode, open
- [routatic/proxy](https://github.com/routatic/proxy/pull/79) — fix: SSE streaming reliability — heartbeat race, idle watchdog, fast-path, e2e tests, merged
- [routatic/proxy](https://github.com/routatic/proxy/pull/78) — Fix/anthropic tool format and fallback death spiral, closed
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
