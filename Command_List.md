# Command List
* List of `pihole_munin_` commands

## Basic Command List
| Command         | Description                                                          |
|-----------------|----------------------------------------------------------------------|
| `-a`, `admin`   | [Manage plugin configuration and installation.](#admin)              |
| `autoconf`      | Auto-configuration support. (Munin)                                  |
| `config`        | Output plugin configuration. (Munin)                                 |
| `fetch`         | Output plugin data. (Munin)                                          |
| `-h`, `help`    | [Show detailed help information.](#help)                             |
| `suggest`       | Munin wildcard plugin suggestion support. (Munin)                    |
| `-v`, `version` | [Display plugin version and optionally check for updates.](#version) |
| `setpassword`   | Shortcut to set the `pihole_password`.                               |

---

## Expanded Command List

### `admin`
* Usage: `pihole_munin_ admin <subcommand> [<option>]`

| Command       | Description                                   |
|---------------|-----------------------------------------------|
| `-a`, `admin` | Manage plugin configuration and installation. |

Performs administrative plugin functions.

| Subcommand                         | Description                                        |
|------------------------------------|----------------------------------------------------|
| `-A`, `add`                        | Add or update a plugin configuration variable.     |
| `-r`, `remove`                     | Remove a variable from the plugin configuration.   |
| `-l`, `list`                       | List all configured plugin variables.              |
| `-e`, `-i`, `enable`, `install`    | Install `pihole_munin_` and enable all plugins.    |
| `-d`, `-u`, `disable`, `uninstall` | Disable all plugins and uninstall `pihole_munin_`. |
| `-U`, `update`                     | Update `pihole_munin_` to the latest version.      |
| `-p`, `password`                   | Shortcut to set the `pihole_password`.             |

| Option            | Description                                              |
|-------------------|----------------------------------------------------------|
| `-C`, `--confirm` | Bypass confirmation when self-updating.                  |
| `-D`, `--dry-run` | Show what would be done, but without making any changes. |

#### `add`
* Usage: `pihole_munin_ admin add <var> [<val>]`

| Subcommand  | Description                                    |
|-------------|------------------------------------------------|
| `-A`, `add` | Add or update a plugin configuration variable. |

You will be prompted to enter the value securely if it is sensitive (e.g., password or app_password).

Variables should be passed without the `env.` prefix and without quotes. Spaces in values are supported:

Example:
```sh
./pihole_munin_ admin add host 192.168.1.10
```

#### `remove`
* Usage: `pihole_munin_ admin <var>`

| Subcommand     | Description                                      |
|----------------|--------------------------------------------------|
| `-r`, `remove` | Remove a variable from the plugin configuration. |

**Example:**
```sh
./pihole_munin_ admin remove host
```

#### `list`
* Usage: `pihole_munin_ admin list`

| Subcommand   | Description                           |
|--------------|---------------------------------------|
| `-l`, `list` | List all configured plugin variables. |

Sensitive variables (e.g., passwords) will be masked.

**Example:**
```sh
./pihole_munin_ admin list
```

#### `enable`
* Usage: `pihole_munin_ admin enable [<option>]`

| Subcommand                      | Description                                     |
|---------------------------------|-------------------------------------------------|
| `-e`, `-i`, `enable`, `install` | Install `pihole_munin_` and enable all plugins. |

| Option            | Description                                              |
|-------------------|----------------------------------------------------------|
| `-D`, `--dry-run` | Show what would be done, but without making any changes. |

**Example:**
```sh
./pihole_munin_ admin enable
```

#### `disable`
* Usage: `pihole_munin_ admin disable [<option>]`

| Subcommand                         | Description                                        |
|------------------------------------|----------------------------------------------------|
| `-d`, `-u`, `disable`, `uninstall` | Disable all plugins and uninstall `pihole_munin_`. |

This command will remove all pihole_munin_ plugins from the Munin node and delete the plugin itself.

| Option            | Description                                              |
|-------------------|----------------------------------------------------------|
| `-C`, `--confirm` | Confirm the uninstallation of `pihole_munin_`.           |
| `-D`, `--dry-run` | Show what would be done, but without making any changes. |

**Example:**
```sh
./pihole_munin_ admin disable --confirm
```

#### `update`
* Usage: `pihole_munin_ admin update [<option>]`

| Subcommand     | Description                                   |
|----------------|-----------------------------------------------|
| `-U`, `update` | Update `pihole_munin_` to the latest version. |

This command will download the latest version from the GitHub repository and replace the current script.

| Option            | Description                                              |
|-------------------|----------------------------------------------------------|
| `-C`, `--confirm` | Bypass confirmation when self-updating.                  |
| `-D`, `--dry-run` | Show what would be done, but without making any changes. |

**Example:**
```sh
./pihole_munin_ admin update --confirm
```

#### `password`
* Usage: `pihole_munin_ admin password [<password>]`

| Subcommand       | Description                            |
|------------------|----------------------------------------|
| `-p`, `password` | Shortcut to set the `pihole_password`. |

If no password is provided, you will be prompted to enter it securely.

Equivalent to:
```sh
./pihole_munin_ admin add pihole_password [<password>]
```

### `help`
* Usage: `pihole_munin_ help [<command>] [<subcommand>]`

Displays general or detailed help for commands and subcommands.

| Subcommand   | Description           |
|--------------|-----------------------|
| `-h`, `help` | Show detailed `help` information. |

**Examples:**
```sh
./pihole_munin_ help admin add
```

### `version`
* Usage: `pihole_munin_ version [<option>]`

| Command           | Description                        |
|-------------------|------------------------------------|
| `-v`, `--version` | Display the plugin version string. |

If not skipped, a check for a newer version will be performed using a remote DNS TXT record located at `pihole-munin.sainternet.xyz`.

| Option                       | Description                |
|------------------------------|----------------------------|
| `-S`, `--skip-version-check` | Skip remote version check. |

**Examples:**
```sh
./pihole_munin_ version
./pihole_munin_ version --skip-version-check
```

### `setpassword`
* Usage: `pihole_munin_ setpassword [<password>]`

| Command       | Description                            |
|---------------|----------------------------------------|
| `setpassword` | Shortcut to set the `pihole_password`. |

If no password is provided, you will be prompted to enter it securely.

Equivalent to:
```sh
./pihole_munin_ admin add pihole_password [<password>]
```
