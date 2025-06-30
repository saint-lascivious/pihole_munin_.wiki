# Help

## Help! My graphs aren't showing up!
[contact]: Contact
* Be patient

Graphs should be generated at five minute intervals. If you still do not see graphs after this time, try restarting the machine and waiting a further five minutes.

* Check the output of `pihole_munin_ --test`

Example:
```sh
pihole_munin_ --test --verbose
```
This may help illuminate any problems that may exist in the plugin environment and verify any modification(s) theretowards.

* Try to run a plugin manually

Example:
```sh
sudo munin-run pihole_cache
```

This will run the `pihole_cache` plugin and output the results to the terminal.

* If all else fails

If you still can not get any graphs to display, open an issue in the `pihole_munin_` [issue tracker](https://github.com/saint-lascivious/pihole_munin_/issues) and/or [contact me][contact] for further support.

---

## Help! I have a question!
If you have a question about `pihole_munin_`, start a [discussion](https://github.com/saint-lascivious/pihole_munin_/discussions).
