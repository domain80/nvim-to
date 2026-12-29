# nvim-to

Put your Neovim on any Linux server, at the same version and with your config, in one command.

```sh
nvim-to YOUR_USER@YOUR_SERVER
```

Replace the parts in capitals with your own: the name and address you use with `ssh`.

It is one shell script. Everything you pass goes to `ssh`, so host aliases, `-i` and `-p` work:

```sh
nvim-to -i ~/.ssh/YOUR_KEY -p YOUR_PORT YOUR_USER@YOUR_SERVER
```

Run it again whenever you change your config.

## Pull a config

The other direction: bring a config to this machine, for a new computer or one you only use for a while. The source can be a git repository, a link to an archive, or a server.

```sh
nvim-to pull YOUR_NAME/YOUR_REPO
```

That is a repository on GitHub. Anything `git clone` accepts works:

```sh
nvim-to pull https://gitlab.com/YOUR_NAME/YOUR_REPO.git
nvim-to pull git@github.com:YOUR_NAME/YOUR_REPO.git
nvim-to pull https://github.com/YOUR_NAME/YOUR_REPO/tree/YOUR_BRANCH/YOUR_FOLDER
```

A link to a folder on GitHub or GitLab pulls just that folder, on that branch. Without git installed, a GitHub repository is downloaded as an archive instead.

A link to an archive (`.tar.gz`, `.tgz`, `.tar` or `.zip`) is downloaded and unpacked, like a `curl` followed by `tar`:

```sh
nvim-to pull https://example.com/YOUR_CONFIG.tar.gz
```

A server you can reach with `ssh` works too, with the same `ssh` options as pushing:

```sh
nvim-to pull YOUR_USER@YOUR_SERVER
```

It never overwrites your own config. The default is a new folder, `~/.config/nvim-from-NAME`, which you can try without touching your own:

```sh
NVIM_APPNAME=nvim-from-NAME nvim
```

Options, before the source:

- `--dir PATH` is the config folder inside the repository or archive, or on the server. Repeat it for several; each lands in its own folder. Without it, a repository or archive is searched for `init.lua` (or `init.vim`) at the top, in `.config/nvim`, then in `nvim`, so a dotfiles repository works as it is. On a server, the default is `~/.config/nvim`; `~/` in the path means the server's home.
- `--into DIR` is where to put it here.
- `--ref REF` is a branch or tag of the repository. The default is its main branch.
- `--replace` makes the pulled config your config here. Yours is renamed to `nvim.before-<date>`, not deleted. It works with one `--dir`.

```sh
nvim-to pull --dir .config/nvim YOUR_NAME/YOUR_DOTFILES
nvim-to pull --replace --ref YOUR_TAG YOUR_NAME/YOUR_REPO
nvim-to pull --dir ~/.config/nvim --dir ~/.config/nvim-work YOUR_SERVER
```

Plugins aren't copied; if the config has `lazy-lock.json`, open `nvim` and run `:Lazy restore`. `.git` is left out. Links in a server's config come down as the files they point to. Links inside a repository or archive are left out, because they could point at files on your machine.

There is a [short tutorial](https://domain80.github.io/nvim-to/), and a [plain-text guide for AI agents](https://domain80.github.io/nvim-to/llms.txt).

## Install

```sh
curl -fsSL https://github.com/domain80/nvim-to/releases/latest/download/nvim-to -o nvim-to
chmod +x nvim-to
sudo mv nvim-to /usr/local/bin/
```

If you use fish, tab completion sets itself up the first time you run `nvim-to`: the command, `pull`, its options, ssh options and your ssh hosts, each with a short hint. It writes `~/.config/fish/completions/nvim-to.fish`, says so, and keeps it up to date with new versions. A file you delete stays deleted, a file that isn't ours is left alone, and `NVIM_TO_NO_COMPLETIONS=1` turns it off. `nvim-to completions install` does it on request, and `nvim-to completions fish` prints the completions.

## What it does on the server

1. Installs the tools a config usually needs, if they are missing: git, curl, unzip, a C compiler and ripgrep. It does this only as root, with `apt` or `dnf`. Otherwise it tells you what to install and stops.
2. Installs the Neovim version you have locally, from Neovim's GitHub releases. As root it goes in `/opt` with a link in `/usr/local/bin`; for other users, in `~/.local`.
3. Copies your config to `~/.config/nvim`. A config that was already there is renamed to `nvim.before-<date>`, not deleted.
4. With [lazy.nvim](https://github.com/folke/lazy.nvim), downloads your plugins at the versions in `lazy-lock.json`. Other plugin managers do their own setup when you first open Neovim.

## Good to know

- **Your config is copied as it is**, except `.git`. If it holds API keys or other secrets, they go to the server too.
- **Edits made on the server are lost on the next run.** Change the config on your own machine, or bring the server's edits back first with `nvim-to pull`.
- Language servers and other tools your config installs by itself will be installed on the server as well.
- It needs Neovim 0.10.4 or later locally, and a server on x86_64 or arm64 with glibc. Alpine is not supported.
- If you run a nightly build locally, the server gets the current nightly.
- `NVIM_APPNAME` and `XDG_CONFIG_HOME` choose which local config is sent.

## Uninstall from a server

As root:

```sh
rm -rf /usr/local/bin/nvim /opt/nvim-linux-* ~/.config/nvim ~/.local/share/nvim ~/.local/state/nvim ~/.cache/nvim
```

For another user, Neovim is in `~/.local/bin/nvim` and `~/.local/opt` instead.

## License

[MIT](LICENSE)
