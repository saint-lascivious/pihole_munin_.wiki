# Help

## Help! My graphs aren't showing up!

**Be patient:**  
Graphs are generated at five-minute intervals. If you don't see any graphs after this time, try restarting your machine and wait another five minutes.

---

### 1. Check plugin test output

Run the built-in test command to check for plugin or environment issues:

```sh
pihole_munin_ --test --verbose
```

- Use `--verbose` for detailed output.
- For even more detail, use `--trace` (implies `--verbose` and passes `--debug` to `munin-run`):

  ```sh
  pihole_munin_ --test --trace
  ```

  **Verbosity progression:**
  - Default: Only plugin names and success/failure.
  - `--verbose`: Shows detailed output for each plugin's `config` and `fetch` commands.
  - `--trace`: All of the above, plus Munin's internal debug output for each plugin.

---

### 2. Try running a plugin manually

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
| `admin test` | Validates and lists all available plugins for your system. |
| `admin help` | Shows usage and available commands. |

---

## Help! I have a question!

If you have a question about `pihole_munin_`, please start a [discussion](https://github.com/saint-lascivious/pihole_munin_/discussions).

[contact]: Contact