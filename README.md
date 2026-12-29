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

## Pull a config from a server

The other direction: copy a config from a server to this machine.

```sh
nvim-to pull YOUR_USER@YOUR_SERVER
```

It never overwrites your own config. The default is a new folder, `~/.config/nvim-from-YOUR_SERVER`, which you can try without touching your own:

```sh
NVIM_APPNAME=nvim-from-YOUR_SERVER nvim
```

Options, before the `ssh` options and the host:

- `--dir PATH` is a config directory on the server. Repeat it for several; each lands in its own folder. Without it, the server's own Neovim config is pulled (`~/.config/nvim`). `~/` in the path means the server's home.
- `--into DIR` is where to put it here.
- `--replace` makes the pulled config your config here. Yours is renamed to `nvim.before-<date>`, not deleted. It works with one `--dir`.

```sh
nvim-to pull --dir ~/.config/nvim --dir ~/.config/nvim-work YOUR_SERVER
nvim-to pull --replace -p YOUR_PORT YOUR_USER@YOUR_SERVER
```

Plugins aren't copied; if the config has `lazy-lock.json`, open `nvim` and run `:Lazy restore`. `.git` is left out, and links in the server's config come down as the files they point to.

There is a [short tutorial](https://domain80.github.io/nvim-to/), and a [plain-text guide for AI agents](https://domain80.github.io/nvim-to/llms.txt).

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/domain80/nvim-to/main/nvim-to -o nvim-to
chmod +x nvim-to
sudo mv nvim-to /usr/local/bin/
```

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
