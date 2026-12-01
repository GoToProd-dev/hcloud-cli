# hcloud-cli

An agent skill for the [Hetzner Cloud CLI](https://github.com/hetznercloud/cli) (`hcloud`).

> This is an unofficial community skill. It is not made, endorsed, or supported by Hetzner Online GmbH.

With this skill installed, an agent can manage Hetzner Cloud infrastructure from your terminal: servers, firewalls, volumes, networks, load balancers, floating and primary IPs, snapshots and images, SSH keys, certificates, DNS zones and records, and storage boxes. It can also make raw API calls with `hcloud api`. The skill loads by itself when you mention Hetzner or hcloud. In Claude Code you can also run it directly with `/hcloud-cli:hcloud-cli`.

It ships a reference for every `hcloud` command, generated from the CLI's own `--help` output, so the agent uses real flags rather than guessing them.

## What it does

- Picks the right context (project) and confirms it before changing anything.
- Asks before deletes and other destructive commands (rebuild, hard reset, replacing firewall rules or DNS record sets). `hcloud` itself never prompts for these.
- Checks that a server type can actually be ordered in your location before recommending it, and keeps resizes on the same CPU architecture.
- Quotes prices from the API in your account's currency, not from memory.
- Uses `-o json` / `-o columns=` output for scripting, and `--hetzner-endpoint` for storage boxes.

## Requirements

- `hcloud` installed and on your `PATH`. The skill was written against v1.70.1.
- A Hetzner Cloud API token, stored with `hcloud context create <name>`. The skill never asks you to paste the token into the chat. Run the `context create` command yourself in a terminal.

## Install

The skill is in `skills/hcloud-cli/`.

**Claude Code** (as a plugin, from this repo's marketplace):

```sh
/plugin marketplace add GoToProd-dev/hcloud-cli
/plugin install hcloud-cli@gotoprod-hcloud
```

Or from a shell: `claude plugin marketplace add GoToProd-dev/hcloud-cli` then `claude plugin install hcloud-cli@gotoprod-hcloud`. It is also listed in the umbrella marketplace [GoToProd-dev/claude-plugins](https://github.com/GoToProd-dev/claude-plugins) as `hcloud-cli@gotoprod-tools`.

**Codex** (with the built-in skill installer, or by copying the folder):

```sh
$skill-installer install https://github.com/GoToProd-dev/hcloud-cli/tree/main/skills/hcloud-cli
# or
git clone https://github.com/GoToProd-dev/hcloud-cli.git /tmp/hcloud-cli
cp -r /tmp/hcloud-cli/skills/hcloud-cli ~/.codex/skills/
```

**Any agent the [`skills` CLI](https://skills.sh) supports** (Claude Code, Codex, Cursor, and others):

```sh
npx skills add GoToProd-dev/hcloud-cli
```

**Manually:** copy `skills/hcloud-cli/` into your agent's skills directory, for example `~/.claude/skills/hcloud-cli` or `.claude/skills/hcloud-cli` in a project.

## Contents

| Path | What |
| --- | --- |
| `skills/hcloud-cli/SKILL.md` | The skill the agent reads |
| `skills/hcloud-cli/references/` | One reference per `hcloud` command group, generated from `--help` |
| `skills/hcloud-cli/scripts/gen_references.py` | Regenerates the references from your installed `hcloud` |
| `.claude-plugin/` | Claude Code plugin and marketplace manifests |

## Updating the command reference

After you upgrade `hcloud`, regenerate the reference files so they match your installed version, then update the version in the `SKILL.md` frontmatter:

```sh
python3 skills/hcloud-cli/scripts/gen_references.py
```

## License

[MIT](LICENSE)
