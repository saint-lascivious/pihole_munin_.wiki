# Configuration

## Plugin Configuration
Example configuration for /etc/munin/plugin-conf.d/pihole_munin_

```
[pihole_munin_*]
    ### AUTHENTICATION ###

    # A Pi-hole application password may be used to authenticate with the
    # Pi-hole API, this password differs from the web interface password.
    env.app_password APP_PASSWORD_HERE

    # The Pi-hole password may also, but probably shouldn't, be used.
    env.pihole_password PIHOLE_PASSWORD_HERE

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
    # various plugins. The format is either a single value which
    # represents the maximum value before an alert is triggered, or a
    # range of values separated by a colon, where an alert will be
    # triggered if the value is outside of the specified range.

    # clients
    env.clients_active_crit 100
    env.clients_active_warn 1:50
    env.clients_total_crit 0:200
    env.clients_total_warn 100

    # domains
    env.domains_being_blocked_crit 1:5000000
    env.domains_being_blocked_warn 0:2500000

    # percent
    env.percent_blocked_crit 90
    env.percent_blocked_warn 1:80

    # privacy
    env.privacy_level_crit 1:3
    env.privacy_level_warn 3:3

    # queries
    env.queries_unique_domains_crit 1:20000
    env.queries_unique_domains_warn 0:10000

    # status
    env.status_crit 0:1
    env.status_warn 1:1

    ### MISCELLANEOUS ###

    # The user these plugins should run as.
    # The pihole user has access to the CLI password by default.
    user pihole

    # The graph_category value determines the category in which the
    # pihole_munin_* graphs appear in Munin's interface.
    env.graph_category dns

    # API responses are cached to reduce the number of requests made to the
    # Pi-hole API. This variable determines the time (in seconds) before
    # cached responses are considered stale.
    env.state_ttl 120

    # The session_ttl variable determines the time (in seconds) before
    # cached session IDs are considered stale.
    # This variable is only used if SESSION_CACHE is set to 1.
    env.session_ttl 1200
```
