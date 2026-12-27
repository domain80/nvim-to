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
- **Edits made on the server are lost on the next run.** Change the config on your own machine.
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
