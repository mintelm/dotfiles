@README.md

- Machine-specific things go in the machine-local files listed in the README, not in the repo.
- Do not install with `brew install` or `nix profile install`: brew packages outside
  `nix/system/darwin.nix` are removed on the next rebuild.
- `~/.config/git/config` is read-only. Write git settings to `~/.gitconfig_local`.
