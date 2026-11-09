# Contributing to Swara

Reports, suggestions and pull requests are all welcome. Swara is young, and the most useful thing anyone can do is use it on real scores and say where it falls short.

## Reporting a problem

Open an issue with the bug report form. The form asks for the output of `:checkhealth swara`, which names the Swara and LilyPond versions and anything missing, and for the smallest `.ly` file that shows the problem. A file of five lines that reproduces a bug gets it fixed far sooner than a whole score.

A false syntax error, where Swara marks a line that LilyPond itself accepts, is a grammar bug. Those belong in [tree-sitter-lilypond](https://github.com/anirbanchakraborty-dev/tree-sitter-lilypond/issues), with the file.

## Suggesting something

Open an issue with the suggestion form, or start a discussion if the idea is still taking shape. Say what music or task the idea is for, since that decides how it should work.

Some suggestions will be declined because they conflict with what Swara must never do: lag while typing, take the keyboard focus away from the editor, have the formatter change anything but spacing, ship any text under the GPL, or fail silently. Those five are fixed.

## Sending a change

Swara is a Rust workspace with a Lua plugin. The tests CI runs are these, from the repository root:

```bash
cargo test --locked --workspace
cargo build --locked -p swara -p swara-parser
cargo xtask check-queries
nvim --clean --headless -l tests/run.lua
```

The last needs Neovim 0.12 or later. The tests that run the real LilyPond are marked ignored, so the first command skips them. With LilyPond 2.26.0 installed, `cargo test --locked --workspace -- --include-ignored` runs them too, as CI does on macOS.

Keep each pull request to one change, with a test that fails without it. Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/), such as `fix(lsp): ...` or `feat(plugin): ...`, with a body that says why.

Nothing may be copied from LilyPond, Frescobaldi, python-ly or nvim-lilypond-suite, because their licences would bind Swara. LilyPond's command descriptions are read from the installed LilyPond at run time for the same reason. Contributions are accepted under the MIT licence in [LICENSE](LICENSE).
