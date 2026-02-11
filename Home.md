# Reef
Bash compatibility layer for fish shell — paste bash, it just works.

## Roadmap
### Initial Release (Done)

* Three-tier translation: keyword wrappers → AST translation → bash passthrough
* 251/251 bash constructs passing
* reef on/off, reef display, reef history
* Auto .bashrc sourcing
* AUR package

### Arithmetic & Community Feedback (Done)

* Native (( i++ )), (( sum += n )), (( x = 10 )) translation to fish math
* Standalone (( )) detection added
* Shipped from r/fishshell feedback same day

### Optimization Pass (In Progress)

* Binary: 1.18MB → 440KB (63% reduction)
* 23 crate dependencies → 0 (clap, conch-parser, and 21 transitive crates removed)
* Release profile: opt-level z, panic abort, codegen-units 1
* Env snapshot no longer spawns bash — uses std::env directly
* Sorted SKIP_VARS with binary search (was linear scan)
* shell_escape returns Cow<str> — zero allocation for common paths
* Single-buffer stdout write in env diff (was one syscall per command)
* String::with_capacity pre-sizing across passthrough and script building
* shell_escape_for_bash rewritten with byte-level iteration (was format! + replace)
* Detect runs single byte scan for trigger characters, bails immediately for plain fish
* Brace range detection skips quoted sections (was false-positive prone)
* Bytes over chars for all ASCII operations (env vars, detect, lexer)
* Eliminated duplicate env parsing — extracted shared diff_and_print_env
* Hand-rolled arg parser replaces clap derive macros (43 lines → 23 lines)
* Found and fixed _ variable leak bug during optimization
* Zero clippy warnings

(Thank you to everyone for the feedback, and thank you well written Rust crates)

### Custom Parser (In Progress)

Replacing conch-parser with a purpose-built parser for reef's specific needs.

Why:

* conch-parser contributes a ton of bloat to the binary
* Forces preprocessor workarounds for <<<, [[ && ]], (( )), &>, brace ranges
* Generates future-incompatibility warnings
* Generic-heavy AST requires 12 type aliases

### What v0.2 looks like:

* Zero-copy AST that borrows from input (&'a str, no String allocations)
* First-class AST variants for bash-isms instead of preprocessor hacks
* Target binary: ~450KB
* Better error messages
* Full control over the parse surface

### Planned

* cargo install reef support
* Fedora/RPM packaging (Copr)
* Homebrew formula
* reef confirm mode — show translation before executing
* Nix package

## How It Works

Reef intercepts bash syntax in fish using three tiers:

* Tier 1 — Keyword Wrappers (<0.1ms): Fish functions handle export, unset, source, declare, local, readonly, shopt. Native fish speed.
* Tier 2 — AST Translation (~0.8ms): Rust binary parses bash into an AST, walks it, emits fish equivalents. Handles for/do/done, if/then/fi, arithmetic, parameter expansion, redirections.
* Tier 3 — Bash Passthrough (~2.6ms): Anything too complex runs through bash directly. Environment changes are captured and applied back to fish.

A fish_command_not_found handler catches bash that slips past the Enter key hook, running it through the same Tier 2 → Tier 3 pipeline.

If detection finds no bash syntax, reef does nothing. Native fish commands have near-zero overhead.

## Contributing

Found a bash construct that doesn't work? Open an issue — every one becomes a test case and a fix. Optimization suggestions and PRs welcome, especially on the AST translation patterns.

AI was used to help write the tests and fix my horrible comments across the codebase. I also started using it to push PKGBUILDS, I'm lazy. Code is mine.