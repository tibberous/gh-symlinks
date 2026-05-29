# gh-symlinks

A [gh CLI](https://cli.github.com/) extension that exposes
[`git-symlinks`](https://github.com/tibberous/git-symlinks) as a
`gh symlinks ...` subcommand.

## What is this for?

For 20 years git has refused to follow symbolic links because doing so
blindly is a security vector (a malicious commit shipping
`link → ~/.ssh/id_rsa` would exfiltrate or overwrite arbitrary files).
The objection is correct. `git-symlinks` ships a consent UX that gates
the security objection — the user sees the resolved absolute target +
file count + byte total before any commit or checkout follows a link,
and approves per-repo.

This `gh` extension is a thin wrapper so `gh symlinks ...` works as a
discoverable, installable equivalent of `git symlinks ...`. The actual
logic lives in the [git-symlinks](https://github.com/tibberous/git-symlinks)
repo — see its README + WHITEPAPER for the full architecture +
security model.

## Install

```
gh extension install tibberous/gh-symlinks
```

You also need the underlying `git-symlinks` binary on PATH. Prebuilt
Windows + Linux binaries are attached to every
[git-symlinks release](https://github.com/tibberous/git-symlinks/releases/latest);
drop one on PATH renamed to `git-symlinks` (or `git-symlinks.exe`).

Alternatively, build from source:

```
git clone https://github.com/tibberous/git-symlinks
cd git-symlinks
cmake -B build && cmake --build build         # C++ build
# or:  cd c && make                            # plain C build
```

## Use

```
cd /path/to/your/repo
gh symlinks init                # one-time per repo; installs post-checkout hook
gh symlinks add hooks           # stage a symlink; shows consent prompt
gh symlinks status              # list tracked markers + their state
gh symlinks uninstall           # remove the hook
```

When you `git clone` a repo that uses `git-symlinks`, run
`gh symlinks init` once in the clone. From there, every checkout
rebuilds symlinks where the target exists locally, else extracts the
snapshot content as a real file/dir.

## License

MIT. © 2026 Trenton Tompkins ·
[trentontompkins.com](https://trentontompkins.com) ·
[tristate.digital](https://tristate.digital)
