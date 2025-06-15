# Install

## Step One: Download
* Download pihole_munin_
```sh
curl -sSL https://github.com/saint-lascivious/pihole_munin_/raw/master/pihole_munin_ -o pihole_munin_ && chmod +x pihole_munin_
```

---

## Step Two: Install
* Install pihole_munin_
```sh
./pihole_munin_ admin install
```

To see what would be installed, if you wish to do so, you can use `--dry-run`.

```sh
./pihole_munin_ admin install --dry-run
```

[command_list]: Command_List
Refer to the [Command List][command_list] for more detail.

Alternatively, you can install manually and link this plugin to /etc/munin/plugins/ as the desired plugin(s) and restart munin-node.

E.g.
```sh
sudo mv pihole_munin_ /usr/share/munin/plugins/pihole_munin_
sudo chmod +x /usr/share/munin/plugins/pihole_munin_
```

and then,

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

and then,

```sh
sudo systemctl restart munin-node.service
```

---

## Step Three: …Wait
* Wait, around five minutes

Munin nodes run their plugins periodically, by default at 5 minute intervals past the hour.
