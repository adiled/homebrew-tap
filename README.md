# homebrew-tap

Homebrew tap for `@adiled`'s open-source CLIs.

## Install

```sh
brew tap adiled/tap
brew install adiled/tap/<project>
```

## Available formulae

*(None yet. Formulae land here as their respective projects hit their T2 coordinated launch checklist.)*

| Project | Formula | Status |
|---|---|---|
| `clwnd` | `Formula/clwnd.rb` | not yet shipped |
| `ccft` | `Formula/ccft.rb` | not yet shipped (macOS-only project) |
| `iksir` | `Formula/iksir.rb` | not yet shipped |
| `orch` | `Formula/orch.rb` | not yet shipped |
| `orchd` | `Formula/orchd.rb` | not yet shipped (Linux-only until launchd platform lands) |

## Distribution context

This tap is part of the `@adiled` distribution infrastructure. Per-project distribution dossiers live in [`adiled/distribution`](https://github.com/adiled/distribution).

Each formula is added when the originating project's launch checklist gets to the Homebrew step. Until then, the table above lists the projects that are slated for inclusion. The tap's value is in being one of the install paths a T2-launch user expects to find, so existing here as an empty-but-ready surface is part of the readiness posture.

## Submitting a formula

The tap is maintained by `@adiled`. Outside contributions for projects already on the slated list above are welcome via PR. Add the formula under `Formula/`, follow the standard Homebrew formula conventions, and reference the originating project's tagged release.

## License

The tap repository structure is MIT. Formulae carry the licenses of the projects they install.
