# Configuration

## Example Configuration
Example configuration for `/etc/munin/plugin-conf.d/pihole_munin_`

```sh
[pihole_munin_*]
    ### AUTHENTICATION ###

    # A Pi-hole application password may be used to authenticate with the
    # Pi-hole API, this password differs from the web interface password.
    # Example:
    #   env.app_password APP_PASSWORD_HERE

    # The Pi-hole password may also, but probably shouldn't, be used.
    # Example:
    #   env.pihole_password PIHOLE_PASSWORD_HERE

    # The path at which Pi-hole's CLI password may be found.
    # If found and readable, this password will be used to authenticate with
    # the Pi-hole API if no other password is provided.
    env.cli_password /etc/pihole/cli_pw

    ### API ###

    # These variables are used to construct the base of the API URL.
    env.proto http
    env.host 127.0.0.1
    env.port 80
    env.api /api

    ### ALERTS ###

    # The following variables are used to set the alert thresholds for
    # various plugins.

    # The format for the keys is:
    #   env.<plugin>_<key>_<alert_type>

    # The plugin is the name of the plugin, e.g. cache, clients, etc.

    # The key is the name of the metric, e.g. evicted, active, etc.

    # The alert_type is either crit or warn, for critical and warning
    # alerts respectively.
    
    # The format for values is either a single value which represents
    # the maximum value before an alert is triggered, or a range of
    # values separated by a colon, where an alert will be triggered
    # if the value is outside of the specified range.

    # Only individual default values are provided here, the rest
    # are left to the user to configure if desired.

    # clients
    env.clients_active_crit 100
    env.clients_active_warn 1:50
    env.clients_total_crit 0:200
    env.clients_total_warn 100

    # domains
    env.domains_being_blocked_crit 1:5000000
    env.domains_being_blocked_warn 0:2500000

    # percent
    env.percent_percent_blocked_crit 90
    env.percent_percent_blocked_warn 1:80

    # privacy
    env.privacy_privacy_level_crit 1:3
    env.privacy_privacy_level_warn 3:3

    # queries
    env.queries_unique_domains_crit 1:20000
    env.queries_unique_domains_warn 0:10000

    # status
    env.status_blocking_status_crit 0:1
    env.status_blocking_status_warn 1:1

    ### MISCELLANEOUS ###

    # The user these plugins should run as.
    # The pihole user has access to the CLI password by default.
    user pihole

    # The graph_category value determines the category in which the
    # pihole_munin_* graphs appear in Munin's interface.
    env.graph_category dns

    # The graph_category_* values may override the default graph
    # category on a per-plugin basis.

    # The graph_title_* values determine the title of the graph in
    # Munin's interface.

    # These values are used to override the default graph titles.

    # The default graph titles are:
    #   cache: Pi-hole cache
    #   cache_by_type: Pi-hole cache by type
    #   clients: Pi-hole clients
    #   dnsmasq: Pi-hole dnsmasq
    #   domains: Pi-hole domains being blocked
    #   gravity: Pi-hole gravity database
    #   percent: Pi-hole percent blocked
    #   privacy: Pi-hole privacy level
    #   queries: Pi-hole queries
    #   queries_by_status: Pi-hole queries by status
    #   queries_by_type: Pi-hole queries by type
    #   replies: Pi-hole replies
    #   replies_by_type: Pi-hole replies by type
    #   status: Pi-hole status

    # The default graph titles may be overridden by setting the
    # graph_title_<plugin> variable to the desired title.

    # API responses are cached to reduce the number of requests made to the
    # Pi-hole API. This variable determines the time (in seconds) before
    # cached responses are considered stale.
    env.state_ttl 120

    # The *_state_ttl variables can be used to override the default
    # state_ttl value on a per-plugin basis.

    # The default state ttl may be overridden by setting the
    # <plugin>_state_ttl variable to the desired value.

    # The session_ttl variable determines the time (in seconds) before
    # cached session IDs are considered stale.
    # This variable is only used if SESSION_CACHE is set to 1.
    env.session_ttl 300
```

---

## Plugin Configuration
The plugin can be configured manually, or via the command line using the admin command.

E.g.

```sh
./pihole_munin_ admin add <var> [<val>]
./pihole_munin_ admin remove <var>
./pihole_munin_ admin list
```

Variables SHOULD be entered without the env. prefix, and values SHOULD be without encapsulating quotation.

E.g.

```sh
  ./pihole_munin_ admin add graph_category dns
  ./pihole_munin_ admin add clients_active_warn 1:50
  ./pihole_munin_ admin add clients_total_warn 100
```

Sensitive variables such as the Application or Pi-hole Passwords get special carve-outs in the admin command.

Firstly, if entered without a value, both the 'app_password' and 'pihole_password' variables trigger a prompt to enter (and confirm) the password interactively.

E.g.

```sh
./pihole_munin_ admin add app_password
./pihole_munin_ admin add pihole_password
```

Secondly, if entered with the value 'nopassword', 'none' or 'null', the 'pihole_password' is set to an empty string (internally).

E.g.

```sh
./pihole_munin_ admin add pihole_password nopassword
./pihole_munin_ admin add pihole_password none
./pihole_munin_ admin add pihole_password null
```
