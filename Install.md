# Install

## Step One: Download
* Download pihole_munin_
```sh
curl -sSL https://github.com/saint-lascivious/pihole_munin_/raw/master/pihole_munin_ -o pihole_munin_ && chmod +x pihole_munin_
```

---

## Step Two: Install (Recommended)
* Install and validate all supported plugins automatically:
```sh
./pihole_munin_ admin install
```
- This command will detect, validate, and enable all supported plugins for your system.
- You can see what would be installed (without making changes) using `--dry-run`:
```sh
./pihole_munin_ admin install --dry-run
```
- To test which plugins are available and working, use:
```sh
./pihole_munin_ admin test
```
- For more details on commands and options, see the [Command List][command_list].

---

## Step Two (Manual/Advanced)
Alternatively, you can manually install and link plugins:
```sh
sudo mv pihole_munin_ /usr/share/munin/plugins/pihole_munin_
sudo chmod +x /usr/share/munin/plugins/pihole_munin_
```
Then link the validated plugins (see `admin test` output for supported plugins):
```sh
sudo ln -s /usr/share/munin/plugins/pihole_munin_ /etc/munin/plugins/pihole_munin_cache
sudo ln -s /usr/share/munin/plugins/pihole_munin_ /etc/munin/plugins/pihole_munin_cache_by_type
sudo ln -s /usr/share/munin/plugins/pihole_munin_ /etc/munin/plugins/pihole_munin_clients
sudo ln -s /usr/share/munin/plugins/pihole_munin_ /etc/munin/plugins/pihole_munin_dnsmasq
sudo ln -s /usr/share/munin/plugins/pihole_munin_ /etc/munin/plugins/pihole_munin_domains
sudo ln -s /usr/share/munin/plugins/pihole_munin_ /etc/munin/plugins/pihole_munin_gravity
sudo ln -s /usr/share/munin/plugins/pihole_munin_ /etc/munin/plugins/pihole_munin_percent
sudo ln -s /usr/share/munin/plugins/pihole_munin_ /etc/munin/plugins/pihole_munin_privacy
sudo ln -s /usr/share/munin/plugins/pihole_munin_ /etc/munin/plugins/pihole_munin_queries
sudo ln -s /usr/share/munin/plugins/pihole_munin_ /etc/munin/plugins/pihole_munin_queries_by_status
sudo ln -s /usr/share/munin/plugins/pihole_munin_ /etc/munin/plugins/pihole_munin_queries_by_type
sudo ln -s /usr/share/munin/plugins/pihole_munin_ /etc/munin/plugins/pihole_munin_replies
sudo ln -s /usr/share/munin/plugins/pihole_munin_ /etc/munin/plugins/pihole_munin_replies_by_type
sudo ln -s /usr/share/munin/plugins/pihole_munin_ /etc/munin/plugins/pihole_munin_status
```
Restart munin-node:
```sh
sudo systemctl restart munin-node.service
```

---

## Step Three: …Wait
* Wait, around five minutes

Munin nodes run their plugins periodically, by default at 5 minute intervals past the hour.

[command_list]: Command_List