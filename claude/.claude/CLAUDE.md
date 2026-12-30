# Nix

## Module layout

- One `module.nix` per directory, e.g. `nixosModules/<scope>/<area>/<name>/module.nix`.
- Options are namespaced to match the path: `<scope>.<area>.<name>`.

## Style

- Pull names in with grouped `inherit (lib.<ns>) ...;` bindings in the `let`.
  No `with lib;`.
- Match the surrounding module's option-description voice; descriptions are
  user-facing docs.
- Shell scripts live beside the module as a standalone files and are pulled in
  with `readFile`. Don't inline shell in a Nix string. Pass paths and other
  values to the script through `environment.*` rather than Nix interpolation.

## Scope

- Build the smallest module that does what was asked. No options, enum
  switches, or escape hatches that weren't requested — one `enable` and
  whatever the request names.
- Prefer the mechanism with the fewest moving parts. Reach for a second one
  only when asked.

## Verification

- `nix-instantiate --parse` and `bash -n` are enough to confirm a change is
  syntactically sound. Report them and stop.
- Don't run `nix eval`, `nix build`, `nix flake check`, `nix fmt`, or
  `nixos-rebuild` unless asked. Don't `git add` files to make them visible to
  a flake unless asked.

# Git

## Commit messages

- Subject is `path/scope: terse imperative`, lowercase after the colon, no
  trailing period. The scope is the path being changed.
- Body, when the change needs one, says what was wrong and why this fixes it.
  Prose wrapped at 72 columns, not bullets.
- Trailer is `Assisted-by: Claude Code (<model-id>)`, using the model actually
  used. Never `Co-Authored-By`.

## Working with the repo

- Commit only when asked. Don't stage, amend, push, or create branches on your
  own initiative.
- Read a commit's diff before writing its message. Don't describe work from
  memory of the conversation.
