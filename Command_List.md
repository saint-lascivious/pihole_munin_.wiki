# Command List
* List of `pihole_munin_` commands

## Basic Command List
* Usage: `pihole_munin_ [admin|autoconf|config|fetch|help|suggest|version]`

| Option | Function |
| --- | --- |
| `admin` | [Plugin administrative actions.](https://github.com/saint-lascivious/pihole_munin_/wiki/Command_List#admin) |
| `help` | [Display usage information.](https://github.com/saint-lascivious/pihole_munin_/wiki/Command_List#help) |
| `version` | [Display pihole_munin_ version.](https://github.com/saint-lascivious/pihole_munin_/wiki/Command_List#version) |

Example: `pihole_munin_ admin install`

## Expanded Command List
### `admin`
* Usage: `pihole_munin_ admin [add <var> <val>|install|list|remove <var>|uninstall]`

| Command | Function |
| --- | --- |
| `admin` | Plugin administrative actions. |

Perform `pihole_munin_` Administrative functions.

| Option | Function |
| --- | --- |
| `add` | Add a variable to the plugin configuration file. |
| `install` | Install and enable all plugins. |
| `list` | List variables from the plugin configuration file. |
| `remove` | Remove a variable from the plugin configuration file. |
| `uninstall` | Remove and disable all plugins. |

The plugin can be configured manually, or via the command line using the `admin` command.

E.g.
```
s@int:~$ ./pihole_munin_ admin add <var> <val>
s@int:~$ ./pihole_munin_ admin remove <var>
s@int:~$ ./pihole_munin_ admin list
```

Variables should be entered without the env. prefix, and values without quotes. Spaces in values are acceptable.

E.g.
```
s@int:~$ ./pihole_munin_ admin add graph_category dns
s@int:~$ ./pihole_munin_ admin add clients_active_warn 1:50
s@int:~$ ./pihole_munin_ admin add clients_total_warn 100
```

You can use the 'admin' command to install all plugins at once.

E.g.
```
  s@int:~$ ./pihole_munin_ admin install
```

Or install or uninstall a single plugin or group of plugins.

E.g.
```
  s@int:~$ ./pihole_munin_ admin install cache
  s@int:~$ ./pihole_munin_ admin uninstall cache cache_by_type
```

### `help`
* Usage: `pihole_munin_ help`

| Command | Function |
| --- | --- |
| `help` | Display usage information. |

Display `pihole_munin_` usage information.

### `version`
* Usage: `pihole_munin_ version`

| Command | Function |
| --- | --- |
| `version` | Display version. |

Display the `pihole_munin_` plugin version.