# Install

## Requirements

- [Munin](http://munin-monitoring.org/)
    `munin`, `munin-node` (not necessarily on the same host as each other)
- [Pi-hole](https://pi-hole.net/)
    Pi-hole ≥ 6.0 (not necessarily on the same host as Munin)
- [curl](https://curl.se/), [jq](https://jqlang.org/), and [mktemp](https://www.gnu.org/software/coreutils/manual/html_node/mktemp-invocation.html)
    These are used for API calls, JSON parsing, and temporary file handling.

## Automatic

1. Fetch the script:
    ```sh
    curl -sSL github.com/saint-lascivious/pihole_munin_/raw/master/pihole_munin_ -o pihole_munin_
    ```

2. Install:
    ```sh
    # Make sure the script is executable
    chmod +x pihole_munin_
    # Run the install script
    ./pihole_munin_ install
    ```
    - If desired, a custom install location can be specified with the `path` option.
    - A dry run of the installation performed with the `dry` option.
    - See `./pihole_munin_ help install` for details or the view the full command list can be viewed [here][command_list].

## Manual

1. Clone this repository
    ```sh
    git clone https://github.com/saint-lascivious/pihole_munin_.git
    ```

2. Copy `pihole_munin_` to your Munin plugins directory (usually `/usr/share/munin/plugins/`).
    ```sh
    # Navigate to the cloned directory
    cd pihole_munin_
    # Copy the plugin script to the Munin plugins directory
    cp pihole_munin_ /usr/share/munin/plugins/
    # Make sure the script is executable
    chmod +x /usr/share/munin/plugins/pihole_munin_
    ```

3. Create symlinks in `/etc/munin/plugins/` for each plugins you wish to enable

    ```sh
    ln -s /usr/share/munin/plugins/pihole_munin_ /etc/munin/plugins/pihole_munin_cache
    ln -s /usr/share/munin/plugins/pihole_munin_ /etc/munin/plugins/pihole_munin_cache_by_type
    ln -s /usr/share/munin/plugins/pihole_munin_ /etc/munin/plugins/pihole_munin_clients
    # repeat for other plugins as desired
    ```

    The list of default plugins is:
    `pihole_munin_cache`, `pihole_munin_cache_by_type`, `pihole_munin_clients`, `pihole_munin_frequency`, `pihole_munin_overview`, `pihole_munin_percent`, `pihole_munin_queries`, `pihole_munin_queries_by_status`, `pihole_munin_queries_by_type`, `pihole_munin_replies`, and `pihole_munin_replies_by_type`.

    Additional ("boring", primarily static, or requiring lower privacy levels) plugins:
    `pihole_munin_dnsmasq`, `pihole_munin_domains`, `pihole_munin_gravity`, `pihole_munin_privacy`, `pihole_munin_status`, `pihole_munin_unique`, `pihole_munin_top_clients`, `pihole_munin_top_domains`, `pihole_munin_upstreams`, and `pihole_munin_version`.

4. Restart the Munin node
    ```sh
    systemctl restart munin-node
    ```

5. …Wait
    Wait, around five minutes.

    Munin nodes run their plugins periodically, by default at 5 minute intervals past the hour.
    After the first run, you should see the new plugins in your Munin web interface.

[command_list]: Command_List
