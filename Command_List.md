# Command List

# pihole_munin_ Command List

This document provides a comprehensive list of commands available in the `pihole_munin_` plugin, including but not limited to their usage, options, and description.

| Command                      | Description                                                          |
|------------------------------|----------------------------------------------------------------------|
| `-a`, `admin`, `--admin`     | [Manage plugin configuration and installation.](#admin)              |
| `autoconf`                   | [Check if the plugin can be useful on this host.](#autoconf)         |
| `config`                     | [Generate the plugin configuration.](#config)                        |
| `fetch`                      | [Fetch and format the data for Munin to process.](#fetch)            |
| `-h`, `help`, `--help`       | [Show detailed help information.](#help)                             |
| `setpassword`                | [Shortcut to set the `pihole_password`.](#setpassword)               |
| `suggest`                    | [List available plugins.](#suggest)                                  |
| `-v`, `version`, `--version` | [Display plugin version and optionally check for updates.](#version) |

---

### `admin`
* Usage: `pihole_munin_ admin <subcommand> [<option>]`

| Command                  | Description                                   |
|--------------------------|-----------------------------------------------|
| `-a`, `admin`, `--admin` | Manage plugin configuration and installation. |

Performs administrative plugin functions.

| Subcommand                       | Description                                                      |
|----------------------------------|------------------------------------------------------------------|
| `-A`, `add`, `--add`             | [Add or update a plugin configuration variable.](#add)           |
| `-i`, `install`, `--install`     | [Install `pihole_munin_` and enable all plugins.](#install)      |
| `-l`, `list`, `--list`           | [List all configured plugin variables.](#list)                   |
| `-p`, `password`, `--password`   | [Set the `pihole_password`.](#password)                          |
| `-r`, `remove`, `--remove`       | [Remove a variable from the plugin configuration.](#remove)      |
| `-u`, `uninstall`, `--uninstall` | [Disable all plugins and uninstall `pihole_munin_`.](#uninstall) |
| `-U`, `update`, `--update`       | [Update `pihole_munin_` to the latest version.](#update)         |

| Option                       | Description                                          |
|------------------------------|------------------------------------------------------|
| `-D`, `dry`, `--dry-run`     | Show what would be done, without making any changes. |

#### `add`
* Usage: `pihole_munin_ admin add <var> [<val>]`

| Subcommand           | Description                                    |
|----------------------|------------------------------------------------|
| `-A`, `add`, `--add` | Add or update a plugin configuration variable. |

You will be prompted to enter the value securely if it is sensitive (e.g., password or app_password).

Variables should be passed without the `env.` prefix and without quotes. Spaces in values are supported:

Example:
```sh
./pihole_munin_ admin add host 192.168.1.10
```

#### `install`
* Usage: `pihole_munin_ admin install [<option>]`

| Subcommand                   | Description                                     |
|------------------------------|-------------------------------------------------|
| `-i`, `install`, `--install` | Install `pihole_munin_` and enable all plugins. |

| Option                           | Description                                                                    |
|----------------------------------|--------------------------------------------------------------------------------|
| `-D`, `dry`, `--dry-run`         | Show what would be done, without making any changes.                           |
| `-P`, `path`, `--plugins-path`   | Specify a custom path for `pihole_munin_`. (default: /usr/share/munin/plugins) |

**Example:**
```sh
./pihole_munin_ admin install --dry-run
./pihole_munin_ admin install --plugins-path /usr/local/share/munin/plugins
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

| Subcommand                 | Description                                      |
|----------------------------|--------------------------------------------------|
| `-r`, `remove`, `--remove` | Remove a variable from the plugin configuration. |

**Example:**
```sh
./pihole_munin_ admin remove host
```

#### `uninstall`
* Usage: `pihole_munin_ admin disable [<option>]`

| Subcommand                       | Description                                        |
|----------------------------------|----------------------------------------------------|
| `-u`, `uninstall`, `--uninstall` | Disable all plugins and uninstall `pihole_munin_`. |

This command will remove all pihole_munin_ plugins from the Munin node and delete the plugin itself.

| Option                           | Description                                                                    |
|----------------------------------|--------------------------------------------------------------------------------|
| `-D`, `dry`, `--dry-run`         | Show what would be done, without making any changes.                           |
| `-P`, `path`, `--plugins-path`   | Specify a custom path for `pihole_munin_`. (default: /usr/share/munin/plugins) |

**Example:**
```sh
./pihole_munin_ admin uninstall --dry-run
./pihole_munin_ admin uninstall --plugins-path /usr/local/share/munin/plugins
```

#### `update`
* Usage: `pihole_munin_ admin update [<option>]`

| Subcommand                 | Description                                   |
|----------------------------|-----------------------------------------------|
| `-U`, `update`, `--update` | Update `pihole_munin_` to the latest version. |

This command will download the latest version from the GitHub repository and replace the current script.

| Option                       | Description                                          |
|------------------------------|------------------------------------------------------|
| `-D`, `dry`, `--dry-run`     | Show what would be done, without making any changes. |

**Example:**
```sh
./pihole_munin_ admin update --dry-run
```

#### `password`
* Usage: `pihole_munin_ admin password [<password>]`

| Subcommand                     | Description                |
|--------------------------------|----------------------------|
| `-p`, `password`, `--password` | Set the `pihole_password`. |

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

| Subcommand             | Description                       |
|-----------`------------|-----------------------------------|
| `-h`, `help`, `--help` | Show detailed `help` information. |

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

**Equivalent to:**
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

Test all `pihole_munin_` plugins.

| Command                        | Description                     |
|--------------------------------|---------------------------------|
| `-t`, `test`, `--test-plugins` | Test all pihole_munin_ plugins. |

This will run the config and fetch commands for each plugin, and report any errors encountered during the process.

| Option                       | Description                                          |
|------------------------------|------------------------------------------------------|
| `-D`, `dry`, `--dry-run`     | Show what would be done, without making any changes. |
| `-T`, `trace`, `--trace`     | Show detailed plugin output during the test.         |
| `-V`, `verbose`, `--verbose` | Show plugin output during the test.                  |

Note: `--trace` implies `--verbose` and passes `--debug` to `munin-run`.

**Examples:**
```sh
./pihole_munin_ test --dry-run
./pihole_munin_ test --trace
./pihole_munin_ test --verbose
```

### `version`
* Usage: `pihole_munin_ version [<option>]`

| Command                      | Description                        |
|------------------------------|------------------------------------|
| `-v`, `version`, `--version` | Display the plugin version string. |

If not skipped, a check for a newer version will be performed using a remote DNS TXT record located at `pihole-munin.sainternet.xyz`.

| Option                               | Description                |
|--------------------------------------|----------------------------|
| `-S`, `skip`, `--skip-version-check` | Skip remote version check. |

**Examples:**
```sh
./pihole_munin_ version
./pihole_munin_ version --skip-version-check
```
