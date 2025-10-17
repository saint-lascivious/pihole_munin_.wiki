# Help

## Help! My graphs aren't showing up!

**Be patient:**  
Graphs are generated at five-minute intervals. If you don't see any graphs after this time, try restarting your machine and wait another five minutes.

---

### 1. Try running a plugin manually

You can run a plugin directly to see its output:

```sh
sudo munin-run pihole_cache
```

This will execute the `pihole_cache` plugin and print its results to the terminal.

---

### 3. Check the logs

If the above steps don't help, check the Munin node logs for errors:

```sh
sudo journalctl -u munin-node.service
```

---

### 4. Still stuck?

If you still can't get any graphs to display:

- [Open an issue in the issue tracker](https://github.com/saint-lascivious/pihole_munin_/issues)
- Or [contact me directly][contact] for further support.

---

## Command Reference

| Command | Description |
| ------- | ----------- |
| `admin install` | Installs and enables all supported plugins automatically. |
| `admin install --dry-run` | Shows what would be installed/enabled, without making changes. |
| `admin uninstall` | Disables all plugins and removes symlinks, but leaves the main script. |
| `admin uninstall --dry-run` | Shows what would be removed/disabled, without making changes. |
| `admin help` | Shows usage and available commands. |

---

## Help! I have a question!

If you have a question about `pihole_munin_`, please start a [discussion](https://github.com/saint-lascivious/pihole_munin_/discussions).

[contact]: Contact