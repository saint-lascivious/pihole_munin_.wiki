# Uninstall

## Step One: Automated Uninstall (Recommended)
* Disable all plugins and clean up symlinks automatically:
```sh
./pihole_munin_ admin uninstall
```
- This command disables all plugin symlinks in `/etc/munin/plugins/` and removes plugin files, but does **not** remove the main script.
- To preview what would be removed, use:
```sh
./pihole_munin_ admin uninstall --dry-run
```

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
