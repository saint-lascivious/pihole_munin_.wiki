# Command List
* List of `pihole_munin_` commands

## Basic Command List
| Command         | Description                                                          |
|-----------------|----------------------------------------------------------------------|
| `-a`, `admin`   | [Manage plugin configuration and installation.](#admin)              |
| `autoconf`      | Check if the plugin can be useful on this host.                      |
| `config`        | Generate the plugin configuration.                                   |
| `fetch`         | Fetch and format the data for Munin to process.                      |
| `-h`, `help`    | [Show detailed help information.](#help)                             |
| `setpassword`   | Shortcut to set the `pihole_password`.                               |
| `suggest`       | List available plugins.                                              |
| `-v`, `version` | [Display plugin version and optionally check for updates.](#version) |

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
| `-d`, `-u`, `disable`, `uninstall` | Disable all plugins and uninstall `pihole_munin_`. |
| `-e`, `-i`, `enable`, `install`    | Install `pihole_munin_` and enable all plugins.    |
| `-l`, `list`                       | List all configured plugin variables.              |
| `-p`, `password`                   | Set the `pihole_password`.                         |
| `-r`, `remove`                     | Remove a variable from the plugin configuration.   |
| `-U`, `update`                     | Update `pihole_munin_` to the latest version.      |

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

#### `remove`
* Usage: `pihole_munin_ admin <var>`

| Subcommand     | Description                                      |
|----------------|--------------------------------------------------|
| `-r`, `remove` | Remove a variable from the plugin configuration. |

**Example:**
```sh
./pihole_munin_ admin remove host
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

| Subcommand       | Description                |
|------------------|----------------------------|
| `-p`, `password` | Set the `pihole_password`. |

If no password is provided, you will be prompted to enter it securely.

Equivalent to:
```sh
./pihole_munin_ admin add pihole_password [<password>]
```

### `autoconf`
* Usage: `pihole_munin_ autoconf`

| Command    | Description                                     |
|------------|-------------------------------------------------|
| `autoconf` | Check if the plugin can be useful on this host. |

A plugin with a capabilities=autoconf magic marker will first be invoked with autoconf as the sole argument.

### `config`
* Usage: `pihole_munin_ config`

| Command  | Description                        |
|----------|------------------------------------|
| `config` | Generate the plugin configuration. |

The config output describes the plugin and the graph it creates.

The full set of attributes you can use is found in the [config reference](https://guide.munin-monitoring.org/en/master/reference/plugin).

### `fetch`
* Usage: `pihole_munin_ fetch`

| Command | Description                                     |
|---------|-------------------------------------------------|
| `fetch` | Fetch and format the data for Munin to process. |

When the node receives a fetch command for a plugin, the plugin is invoked without any arguments on the command line and is expected to emit one or more `field.value` attribute values.

### `help`
* Usage: `pihole_munin_ help [<command>] [<subcommand>]`

Displays general or detailed help for commands and subcommands.

| Subcommand   | Description                       |
|--------------|-----------------------------------|
| `-h`, `help` | Show detailed `help` information. |

**Examples:**
```sh
./pihole_munin_ help admin add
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

### `suggest`
* Usage: `pihole_munin_ suggest`

| Command   | Description             |
|-----------|-------------------------|
| `suggest` | List available plugins. |

Munin creates one graph per plugin.

To create many graphs from one plugin, you can write a wildcard plugin. These plugins take one or more bits of configuration from the file name it is run as.

### `test`
* Usage: `pihole_munin_ test [<option>]`

| Command                | Description                     |
|------------------------|---------------------------------|
| `-t`, `--test-plugins` | Test all pihole_munin_ plugins. |

This will run the config and fetch commands for each plugin, and report any errors encountered during the process.

| Option            | Description                                              |
|-------------------|----------------------------------------------------------|
| `-D`, `--dry-run` | Show what would be done, but without making any changes. |
| `-V`, `--verbose` | Show detailed output for each plugin during the test.    |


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
