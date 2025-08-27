# Uninstall

## Step One: Automated Uninstall (Recommended)
* Disable all plugins and clean up symlinks automatically:
    ```sh
        ./pihole_munin_ admin uninstall
    ```
    - If a custom path was specified with the `path` option during the install, it must be specified again here.
    - A dry run of the uninstallation performed with the `dry` option.
    - See `./pihole_munin_ help install` for details or the view the full command list can be viewed [here][command_list].


---

### Manual Uninstall
* Remove symlinks manually:
    ```sh
    sudo rm /etc/munin/plugins/pihole_munin_*
    ```
* Optionally remove the main plugin script:
    ```sh
    sudo rm /usr/share/munin/plugins/pihole_munin_
    ```
* Restart munin-node:
    ```sh
    sudo systemctl restart munin-node.service
    ```

---

## Step Two: …
* …There isn't one

    That's it.

[command_list]: Command_List
