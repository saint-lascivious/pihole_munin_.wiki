# Command List
* List of `pihole_munin_` commands

## Basic Command List
* Usage: `pihole_munin_ <command> [<subcommand>]`

| Command         | Description                                                                               |
|-----------------|----------------------------------------------------------------------|
| `-a`, `admin`   | [Manage plugin configuration and installation.](#admin)              |
| `autoconf`      | Auto-configuration support. (Munin)                                  |
| `config`        | Output plugin configuration. (Munin)                                 |
| `fetch`         | Output plugin data. (Munin)                                          |
| `-h`, `help`    | [Show detailed help information.](#help)                             |
| `suggest`       | Munin wildcard plugin suggestion support. (Munin)                    |
| `-v`, `version` | [Display plugin version and optionally check for updates.](#version) |

**Examples:**
```sh
pihole_munin_ admin install
pihole_munin_ help admin add
pihole_munin_ version --skip-version-check
```

## Expanded Command List

### `admin`
* Usage: `pihole_munin_ admin <subcommand>`

| Command       | Description                                   |
|---------------|-----------------------------------------------|
| `-a`, `admin` | Manage plugin configuration and installation. |

Performs administrative plugin functions.

| Subcommand                                    | Description                                                 |
|-----------------------------------------------|-------------------------------------------------------------|
| `-A`, `add <var> <val>`                       | Add or update a plugin configuration variable.              |
| `-r`, `remove <var>`                          | Remove a variable from the plugin configuration file.       |
| `-l`, `list`                                  | List all configured plugin variables.                       |
| `-e`, `-i`, `enable`, `install`               | Install `pihole_munin_` and enable all plugins.             |
| `-d`, `-u`, `disable`, `uninstall` [<option>] | Disable all `pihole_munin_` plugins.                        |
| `-U`, `update`                                | Update `pihole_munin_` to the latest version.               |
| `-h`, `help [<subcommand>]`                   | Show help for the `admin` command or a specific subcommand. |

| Option                       | Description                                          |
|------------------------------|------------------------------------------------------|
| `-D`, `--dry-run`            | Show what would be done, without making any changes. |
| `-C`, `--confirm`            | Confirm the uninstallation of pihole_munin_.         |

**Examples:**
```sh
./pihole_munin_ admin add host 192.168.1.10
./pihole_munin_ admin remove host
./pihole_munin_ admin list
./pihole_munin_ admin enable
./pihole_munin_ admin disable
./pihole_munin update
./pihole_munin_ help admin add
```

Install or uninstall specific plugin(s):
```sh
./pihole_munin_ admin install cache
./pihole_munin_ admin uninstall cache cache_by_type
```

Variables should be passed without the `env.` prefix and without quotes. Spaces in values are supported:
```sh
./pihole_munin_ admin add graph_category dns
./pihole_munin_ admin add clients_active_warn 1:50
./pihole_munin_ admin add clients_total_warn 100
```

### `help`
* Usage: `pihole_munin_ help [<command>] [<subcommand>]`

Displays general or detailed help for commands and subcommands.

| Subcommand   | Description           |
|--------------|-----------------------|
| `-h`, `help` | Show help for `help`. |

**Examples:**
```sh
./pihole_munin_ help
./pihole_munin_ help admin
./pihole_munin_ help admin add
```

You can also invoke help contextually:
```sh
./pihole_munin_ admin help
./pihole_munin_ admin help add
```

### `version`
* Usage: `pihole_munin_ version [<option>]`

Displays the plugin version string. If not skipped, a check for a newer version will be performed using a remote DNS TXT record.

| Option                       | Description                          |
|------------------------------|--------------------------------------|
| `-s`, `--skip-version-check` | Skip remote version check.           |
| `-h`, `help`                 | Show help for the `version` command. |

**Examples:**
```sh
./pihole_munin_ version
./pihole_munin_ version --skip-version-check
./pihole_munin_ help version
```
