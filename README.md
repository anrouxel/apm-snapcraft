<h1 align="center">
  APM - Agent Package Manager
  <br />
</h1>

<p align="center"><b>This is the snap for APM</b>, It is a community-maintained package to easily install APM on Ubuntu, Fedora, Debian and other major Linux distributions. It is available in the Snap Store, Ubuntu Software, and a number of other applications.</p>

<p align="center"><i>"An open-source, community-driven dependency manager for the agent supply chain."</i></p>

<p align="center">
<a href="https://snapcraft.io/apm-cli">
  <img alt="apm-cli" src="https://snapcraft.io/apm-cli/badge.svg" />
</a>
<a href="https://snapcraft.io/apm-cli">
  <img alt="apm-cli" src="https://snapcraft.io/apm-cli/trending.svg?name=0" />
</a>
</p>

## Install

```shell
snap install apm-cli
```

Allow APM to access your SSH keys:

```shell
sudo snap connect apm-cli:ssh-keys
```

Allow APM to use the system password manager:

```shell
sudo snap connect apm-cli:password-manager-service
```

Create the `apm` command as a shorter alias for `apm-cli`:

```shell
sudo snap alias apm-cli apm
```

([Don't have snapd installed?](https://snapcraft.io/docs/core/install))

<p align="center">Published for <img src="https://raw.githubusercontent.com/anythingcodes/slack-emoji-for-techies/gh-pages/emoji/tux.png" align="top" width="24" /> with :gift_heart: by anrouxel</p>

## Why APM

What a coding agent loads decides what it knows and what it can do: skills, instructions, prompts, agents, hooks, plugins and MCP servers. Today teams copy those files between repositories and hand-edit MCP config for every tool. The copies drift, nobody can say which version a repository follows, and nothing reproduces the setup on the next laptop or in CI.

**APM treats them as dependencies.** Declare them once in `apm.yml`. `apm install` writes each one in every harness's own format and records the exact commit, plus a SHA-256 hash of every file it wrote, in `apm.lock.yaml`. Think `package.json` and `package-lock.json`, or `Cargo.toml` and `Cargo.lock`, for your agents, with transitive dependency resolution included.

## Known limitations

- **Global installation is not yet supported:** The `apm install --global` command currently installs packages in the Snap data directory (`$SNAP_USER_DATA`) instead of the user's home directory.