# Reef
Bash compatibility layer for fish shell. Paste bash, it just works.

## Roadmap

### Initial Release (Done)

* Three-tier translation: keyword wrappers to AST translation to bash passthrough
* 299/299 bash constructs passing
* reef on/off, reef display, reef history
* Auto .bashrc sourcing
* AUR package

### Arithmetic & Community Feedback (Done)
* Native (( i++ )), (( sum += n )), (( x = 10 )) translation to fish math
* Standalone (( )) detection added
* Shipped from r/fishshell feedback same day

### Optimization Pass (Done)

**Binary & Build**

* Binary: 1.18MB to 468KB (60% reduction)
* 23 crate dependencies to 0 (clap, conch-parser, and 21 transitive crates removed)
* conch-parser was flagged future-incompat by rustc. Would break on a future Rust release
* Release profile: opt-level 3 to "z", added panic = "abort", codegen-units = 1
* Release compile: 6.07s to 2.65s (56% faster)
* Edition 2024, if-let chains

**Test Coverage**

* Tests: 130 to 484 (272% increase)
* Full coverage: arithmetic (bitwise, ternary, pre/post inc/dec), parameter expansion (all 20+ forms), control flow, functions, redirections, arrays, traps, real-world patterns (pip, docker, npm, cargo, git, ssh, rsync, curl, nvm, conda, pyenv)
* Zero clippy warnings (pedantic triaged: 48 fixed, 11 deliberately allowed)

**Parser & AST (Zero-Copy)**

* Zero-copy AST with &'a str lifetimes replaces conch-parser's String-owning nodes, zero allocations during parse
* Eliminated 12 deeply-nested generic type aliases (TLCmd, TLWord, AOList, etc.)
* Eliminated 5 preprocessing rewrite passes and 6 helper functions, parser handles all constructs natively
* First-class AST variants for bash-isms (<<<, [[ && ]], (( )), &>, brace ranges) instead of preprocessor hacks

**Allocation Elimination**

* 8 chars: Vec<char> / .chars().collect() allocations eliminated, now all scanning is byte-level on &[u8]
* 32 .to_string() / .clone() calls eliminated, zero remain in translator
* Error types: ParseError(String) / Unsupported(String) to Parse(ParseError) / Unsupported(&'static str), zero-allocation errors with proper std::error::Error trait
* shell_escape returns Cow<'_, str> — zero allocation for common paths (was always-allocating s.to_string() + format!)
* shell_escape_for_bash rewritten with byte-level iteration (was format! + .replace() intermediate allocation)
* itoa() helper writes integers directly into output buffer (avoids format!("{}", n) intermediate allocation)
* String::with_capacity pre-sizing (13 call sites across passthrough, env_diff, and translator)

**Architecture Cleanup**

* Thread-local Cell<bool> + Cell<u32> replaced with explicit Ctx struct threaded through 43 emit functions
* Subshell-aware scoping: exit to return, set to set -l inside subshells
* Env snapshot no longer spawns bash, uses std::env::vars() and std::env::current_dir() directly (was Result<Self, String>, now infallible)
* Eliminated duplicate env parsing, now extracted shared diff_and_print_env (was inline-duplicated in both bash_exec and bash_exec_env_diff)
* Hand-rolled arg parser replaces clap derive macros
* ensure_bare() / ensure_dquoted() helpers extracted in ANSI-C quote emitter, reduced branch duplication
* Functions that can't fail don't return Result (check_postfix, scan_substring_part, emit_brace_range)
* Option<&T> parameters instead of &Option<T> (emit_string_op, emit_string_replace, write_fd)
* let...else for cleaner early returns, unnested or-patterns, inlined format args, i64::from() over as-casts

**Performance**

* Detect runs single byte scan for trigger characters, bails immediately for plain fish commands
* Keyword .contains() checks gated behind has_keyword_char flag, skipped entirely for simple input
* Brace range detection skips quoted sections (was false-positive prone)
* Single-quote skipping prevents false positives on strings containing bash keywords
* Sorted SKIP_VARS with binary search (was linear .contains() scan)
* Single-buffer stdout write in env diff (was one writeln! syscall per command)
* Bytes over chars for all ASCII operations (env vars, detect, lexer)
* #[inline] on hot-path functions: lexer pos/peek/peek_at/slice, parser eat_separator/at_terminator/check_postfix, translator ensure_bare/ensure_dquoted/itoa

**Bugs Found & Fixed**

* Found and fixed _ variable leak bug during optimization
* Fixed parser infinite loop on empty case arm bodies (a) ;;) - skip_separators() was eating the ;; terminator
* Fixed detection false positives on single-quoted strings containing bash keywords

(Thank you to everyone for the feedback, this is my first public facing project, so all feedback was extremely helpful, and thank you to the well-written Rust crates)

### Custom Parser (Done)

Replaced conch-parser with a purpose-built recursive-descent parser for reef's specific needs.

**Why we replaced it:**

* conch-parser contributed most of the binary bloat (5 crates, ~700KB)
* Forced preprocessor workarounds for <<<, [[ && ]], (( )), &>, brace ranges
* Generated future-incompatibility warnings from rustc
* Generic-heavy AST required 12 type aliases just to name the types

**What v0.2 delivered:**

* Zero-copy AST that borrows from input (&'a str, no String allocations)
* First-class AST variants for every bash-ism, no more preprocessor hacks
* 468KB release binary (down from 1.18MB)
* Better error messages with byte offsets ("parse error at byte 42: expected 'done'")
* Full control over the parse surface. We parse exactly what we need, nothing more
* Three clean layers: Lexer, AST, Parser
* Zero external dependencies

### Planned

* cargo install reef support
* Fedora/RPM packaging (Copr)
* Homebrew formula
* reef confirm mode — show translation before executing
* Nix package

## How It Works

Reef intercepts bash syntax in fish using three tiers:

* Tier 1 — Keyword Wrappers (<0.1ms): Fish functions handle export, unset, source, declare, local, readonly, shopt. Native fish speed.
* Tier 2 — AST Translation (~0.4ms): Rust binary parses bash into a zero-copy AST, walks it, emits fish equivalents. Handles for/do/done, if/then/fi, while/until, case/esac, arithmetic (full C-style with bitwise ops), all 20+ parameter expansion forms, process substitution, arrays, traps, redirections, functions, here-strings, brace ranges.
* Tier 3 — Bash Passthrough (~1.6ms): Anything too complex runs through bash directly. Environment changes are captured and applied back to fish.

A fish_command_not_found handler catches bash that slips past the Enter key hook, running it through the same Tier 2 → Tier 3 pipeline.

If detection finds no bash syntax, reef does nothing. Native fish commands have nearly zero overhead, detection is a single byte scan that bails on the first non-bash character.

## Contributing

Found a bash construct that doesn't work? Open an issue — every one becomes a test case and a fix. Optimization suggestions and PRs welcome, especially on the AST translation patterns.

AI was used to help write the tests and fix my horrible comments across the codebase. I also started using it to push PKGBUILDS, I'm lazy. Code is mine.