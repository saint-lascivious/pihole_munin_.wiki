# Configuration

## Sample Config
Sample `/etc/munin/plugin-conf.d/pihole_munin_` configuration file for `pihole_munin_`:

```sh
[pihole_munin_*]
    ### AUTHENTICATION ###

    #### APPLICATION PASSWORD ####

    # A Pi-hole application password may be used to authenticate with the
    # Pi-hole API, this password differs from the web interface password.

    # Example:
    #   env.app_password APP_PASSWORD_HERE

    #### PI-HOLE PASSWORD ####

    # The Pi-hole password may also, but probably shouldn't, be used.

    # Example:
    #   env.pihole_password PIHOLE_PASSWORD_HERE

    #### CLI PASSWORD ####

    # The path at which Pi-hole's CLI password may be found.

    # If found and readable, this password will be used to authenticate
    # with the Pi-hole API if no other password is provided.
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

    # To attempt to remove ambiguity, all <key> field names are the same
    # as the labels used in the graphs, with underscores (_) instead
    # of spaces ( ). These <key> field names are case-sensitive, so
    # ensure that you use the correct case when setting the alert
    # thresholds.

    # To remove any doubt, you can click on the graph in the Munin
    # interface to see the field names used in the graph, and the
    # corresponding internal name.

    # This should always match the label used in the graph, but just
    # in case it doesn't for some reason and you want to set an alert
    # threshold or any other modification, use the internal name.

    # The format for the variables is:
    #   env.<plugin>_<key>_<alert_type>

    # The plugin is the name of the plugin, e.g. cache, clients, etc.

    # The key is the name of the metric, e.g. evicted, active, etc.

    # The alert_type is either crit or warn, for critical and warning alerts
    # respectively.

    # The format for values is either a single value which represents the
    # maximum value before an alert is triggered, or a range of values 
    # separated by a colon, where an alert will be triggered if the value
    # is outside of the specified range.

    # Only individual default values are provided here, the rest are left
    # to the user to configure if desired.

    # percent
    env.percent_percent_blocked_crit 90
    env.percent_percent_blocked_warn 1:85

    # status
    env.status_blocking_status_crit 0:1
    env.status_blocking_status_warn 1:1

    ### PLUGINS ###

    # cache: Shows Pi-hole's cache
    # cache_by_type: Shows Pi-hole's cached records by type
    # clients: Shows active and total Pi-hole clients
    # dnsmasq: Shows various Pi-hole FTLDNS dnsmasq statistics
    # domains: Shows the number of domains being blocked by Pi-hole
    # frequency: Shows Pi-hole's query frequency
    # gravity: Shows various Pi-hole gravity database statistics
    # overview: Shows an overview of Pi-hole's DNS traffic
    # percent: Shows Pi-hole's blocked query percentage
    # privacy: Shows Pi-hole's privacy level
    # queries: Shows Pi-hole's queries
    # queries_by_status: Shows Pi-hole's queries by status
    # queries_by_type: Shows Pi-hole's queries by record type
    # replies: Shows Pi-hole's replies
    # replies_by_type: Shows Pi-hole's replies by record type
    # status: Shows Pi-hole's blocking status
    # unique: Shows the number of unique domains queried by Pi-hole

    # top_clients: Shows Pi-hole's top clients by query count
    # top_domains: Shows Pi-hole's top domains by query count
    # upstreams: Shows the query counts for each of Pi-hole's upstream destinations

    # Note: The 'top_clients', 'top_domains', and 'upstreams' plugins are
    # not enabled by default due to privacy consideration and privacy level
    # restriction.

    # top_domains: Requires Pi-hole privacy level 0 ("show everything"). \
    #   Disabled at levels 1, 2, and 3.
    # top_clients: Requires Pi-hole privacy level 0 or 1 \
    #   ("hide domains"). Disabled at levels 2 and 3.
    # upstreams: Requires Pi-hole privacy level 0, 1, or 2 \
    #   ("hide domains and clients"). Disabled at level 3.

    # If your Pi-hole privacy level is set higher, these plugins will not display data.

    # You can override which plugins are enabled by setting the 'plugins' variable.

    # Invalid plugin names will be skipped with a warning.

    # Example:
    #   env.plugins cache clients queries

    # Note: This affects the 'install', 'test' and 'uninstall' commands
    # if executed via 'munin-run'.

    # This is somewhat spooky, and ideally should be avoided.

    # Specify the plugins to be installed via the command line when using the
    # 'admin' command (recommended).

    # Example:
    #   ./pihole_munin_ admin install cache clients queries

    # Or use the PLUGINS environment variable to govern the plugin list
    # when using the 'admin' command.

    # Example:
    #   PLUGINS="cache clients queries" ./pihole_munin_ admin install

    ### GRAPHS ###

    # The following variables are used to set the graphing options.

    #### GRAPH ####

    # The graph value determines wheter graphs are drawn or not.
    env.graph yes

    # The graph value may be overridden on a per-plugin basis by setting the
    # graph_<plugin> variable to the desired value (yes/no).

    #### GRAPH_ARGS ####

    # The graph_args value determines the arguments passed to Munin's
    # graphing engine.
    env.graph_args --lower-limit 0

    # The default graph arguments are:
    #   cache: --lower-limit 0
    #   cache_by_type: --lower-limit 0
    #   clients: --lower-limit 0
    #   dnsmasq: --lower-limit 0
    #   domains: --lower-limit 0
    #   frequency: --lower-limit 0
    #   gravity: --lower-limit 0
    #   overview: --lower-limit 0
    #   percent: --upper-limit 100 --lower-limit 0
    #   privacy: --upper-limit 3 --lower-limit 0
    #   queries: --lower-limit 0
    #   queries_by_status: --lower-limit 0
    #   queries_by_type: --lower-limit 0
    #   replies: --lower-limit 0
    #   replies_by_type: --lower-limit 0
    #   status: --lower-limit -1 --upper-limit 1
    #   unique: --lower-limit 0

    #   top_clients: --lower-limit 0
    #   top_domains: --lower-limit 0
    #   upstreams: --lower-limit 0

    # The default graph arguments may be overridden by setting the
    # graph_args_<plugin> variable to the desired arguments.

    #### GRAPH_CATEGORY ####

    # The graph_category value determines the category in which the
    # pihole_munin_* graphs appear in Munin's interface when drawn.
    env.graph_category dns

    # The default graph category may be overridden on a per-plugin basis
    # by setting the graph_category_<plugin> variable to the desired
    # category.

    #### GRAPH_HEIGHT ####

    # The graph_height value determines the height of the graph in Munin's
    # interface.
    env.graph_height 200

    # The graph height may be overridden on a per-plugin basis by setting the
    # graph_height_<plugin> variable to the desired height.

    #### GRAPH_INFO ####

    # The graph_info_* values determine the information displayed in the
    # graph's tooltip in Munin's interface.

    # The default graph information is:
    #   cache: This graph shows Pi-hole's cache, visit \
    #     https://docs.pi-hole.net/ftldns/dns-cache/ for more information
    #   cache_by_type: This graph shows Pi-hole's cached records by type
    #   clients: This graph shows Pi-hole's active and total clients
    #   dnsmasq: This graph shows various Pi-hole dnsmasq statistics
    #   domains: This graph shows Pi-hole's domains being blocked
    #   frequency: This graph shows Pi-hole's query frequency
    #   gravity: This graph shows Pi-hole's gravity database statistics
    #   overview: This graph shows an overview of Pi-hole's DNS traffic
    #   percent: This graph shows Pi-hole's blocked query percentage
    #   privacy: This graph shows Pi-hole's privacy level, visit \
    #     https://docs.pi-hole.net/ftldns/privacylevels/ for more information
    #   queries: This graph shows Pi-hole's queries
    #   queries_by_status: This graph shows Pi-hole's queries by status
    #   queries_by_type: This graph shows Pi-hole's queries by record type
    #   replies: This graph shows Pi-hole's replies
    #   replies_by_type: This graph shows Pi-hole's replies by record type
    #   status: This graph shows Pi-hole's blocking status
    #   unique: This graph shows the number of unique domains queried

    #   top_clients: This graph shows Pi-hole's top clients by query count
    #   top_domains: This graph shows Pi-hole's top domains by query count
    #   upstreams: This graph shows the query counts for each of Pi-hole's \
    #     upstream destinations

    # The default graph information may be overidden by setting the
    # graph_info_<plugin> variable to the desired information.

    #### GRAPH_SCALE ####

    # The graph_scale value determines whether the graph is scaled to fit the
    # data in Munin's interface.
    env.graph_scale no

    # The graph scaling may be overridden on a per-plugin basis by setting
    # the graph_scale_<plugin> variable to the desired value (yes/no).

    #### GRAPH_TITLE ####

    # The graph_title_* values determine the title of the graph in Munin's
    # interface.

    # The default graph titles are:
    #   cache: Pi-hole cache
    #   cache_by_type: Pi-hole cache by type
    #   clients: Pi-hole clients
    #   dnsmasq: Pi-hole dnsmasq
    #   domains: Pi-hole domains being blocked
    #   frequency: Pi-hole query frequency
    #   gravity: Pi-hole gravity database
    #   overview: Pi-hole overview
    #   percent: Pi-hole percent blocked
    #   privacy: Pi-hole privacy level
    #   queries: Pi-hole queries
    #   queries_by_status: Pi-hole queries by status
    #   queries_by_type: Pi-hole queries by type
    #   replies: Pi-hole replies
    #   replies_by_type: Pi-hole replies by type
    #   status: Pi-hole status
    #   unique: Pi-hole unique domains

    #   top_clients: Pi-hole top clients
    #   top_domains: Pi-hole top domains
    #   upstreams: Pi-hole upstream DNS servers

    # The default graph titles may be overridden by setting the
    # graph_title_<plugin> variable to the desired title.

    #### GRAPH_TOTAL ####

    # The graph_total_* variables determines whether a total line is drawn in
    # the graph's legend in Munin's interface.

    # Attribute: graph_total
    # Value: string
    # Type: optional
    # Description: If set, summarizes all the data sources' values and
    #   reports the results in an extra row in the legend beneath the graph.
    #   The value you set here is used as label for that line.
    #   Note that, since Munin version 2.1, using the special undef keyword
    #   disables it (to override in munin.conf).

    # The format for the variables is:
    #   env.graph_total_<plugin>

    # Plugins: cache_by_type, queries, queries_by_status, queries_by_type
    # replies and replies_by_type

    # The format for the values is a string containing the label to be
    # displayed in the graph's legend in Munin's interface.
    # E.g. "total", "sum", "all", etc.

    #### GRAPH_VLABEL ####

    # The graph_vlabel_* values determine the vertical label of the graph
    # in Munin's interface.

    # The default graph vertical labels are:
    #   cache: resource records / second
    #   cache_by_type: resource records / second
    #   clients: clients
    #   dnsmasq: count
    #   domains: domains being blocked
    #   frequency: queries / second
    #   gravity: count
    #   overview: queries in (-) | replies out (+) / second
    #   percent: percent blocked
    #   privacy: show all / 1 / 2 / anonymous
    #   queries: queries / second
    #   queries_by_status: queries / second
    #   queries_by_type: queries / second
    #   replies: replies / second
    #   replies_by_type: replies / second
    #   status: unknown / disabled / enabled
    #   unique: unique domains

    #   top_clients: queries / second
    #   top_domains: queries / second
    #   upstreams: queries / second

    # The default graph vertical labels may be overridden by setting the
    # graph_vlabel_<plugin> variable to the desired label.

    #### GRAPH_WIDTH ####

    # The graph_width value determines the width of the graph in Munin's
    # interface.
    env.graph_width 400

    # The graph width may be overridden on a per-plugin basis by setting the
    # graph_width_<plugin> variable to the desired width.

    #### GRAPH_ZERO ####

    # The graph_zero value determines whether or not graphs with multiple
    # fields should graph key value pairs with a value of zero.
    env.graph_zero yes

    # Attribute: graph_zero
    # Value: yes|no
    # Type: optional
    # Description: If set to yes, graphs with multiple fields will graph
    #   key value pairs with a value of zero. This is useful for graphs
    #   with multiple fields where some fields may not have data for a
    #   given time period, as it ensures that the graph will still show
    #   the zero value for those fields, rather than leaving a gap in the
    #   graph. If set to no, those fields will not be graphed at all.

    # Graph zeroing may be overridden on a per-plugin basis by setting
    # the graph_zero_<plugin> variable to the desired value (yes/no).

    # The format for the variables is:
    #   env.graph_zero_<plugin>

    # Plugins: cache, cache_by_type, dnsmasq, gravity, overview,
    # queries, queries_by_status, queries_by_type, replies and
    # replies_by_type

    # The format for the values is either yes or no.

    ### FIELDS ###

    # The following variables determine how graphed fields are displayed in
    # Munin's interface.

    #### FIELDNAME.COLOUR ####

    # Attribute: {fieldname}.colour
    # Value: Hexadecimal colour code
    # Type: optional
    # Description: Custom specification of colour for drawing curve.
    #   Available since 1.2.5 and 1.3.3.
    # Default: Selected by order sequence from Munin standard colour set

    # The format for the variables is:
    #   env.<plugin>_<key>_colour

    # The plugin is the name of the plugin, e.g. cache, clients, etc.

    # The key is the name of the metric, e.g. evicted, active, etc.

    # The format for the values is three or six hexadecimal digits
    # with or without a leading hash (#) character.
    # E.g. #FF0000, 00FF00, 0000FF, #F00, F0F, 0F0, 0F00FF, etc.

    #### FIELDNAME.DRAW ####

    # Attribute: {fieldname}.draw
    # Value: AREA, LINE, LINE[n], STACK, AREASTACK, LINESTACK, LINESTACK[n]
    # Type: optional
    # Description: Determines how the data points are displayed in the graph.
    #   The LINE takes an optional width suffix, commonly LINE1, LINE2, etc…

    # The *STACK values are specific to munin and makes the first a LINE,
    # LINE[n] or AREA datasource, and the rest as STACK.
    # Default: LINE1 since Munin version 2.0.

    # The format for the variables is:
    #   env.<plugin>_<key>_draw

    # The format for the values is the draw style to be used.
    # E.g. LINE1, LINE2, AREA, STACK, etc.

    #### FIELDNAME.GRAPH ####

    # Attribute: {fieldname}.graph
    # Value: yes|no
    # Type: optional
    # Description: Determines if the data source should be visible in
    #   the generated graph.
    # Default: yes

    # The format for the variables is:
    #   env.<plugin>_<key>_graph

    # The format for the values is either yes or no.

    #### FIELDNAME.INFO ####

    # Attribute: {fieldname}.info
    # Value: html text
    # Type: optional
    # Description: Explanation on the data source in this field. The Info is
    #   displayed in the field description table on the detail web page of
    #   the graph.

    # The format for the variables is:
    #   env.<plugin>_<key>_info

    # The format for the values is a string containing the information to be
    # displayed in the graph's tooltip in Munin's interface.

    #### FIELDNAME.LABEL ####

    # Attribute: {fieldname}.label
    # Value: anything except # and \
    # Type: required
    # Description: The label used in the legend for the graph on the HTML
    #   page.

    # The format for the variables is:
    #   env.<plugin>_<key>_label

    # The format for the values is a string containing the label to be
    # displayed in the graph's legend in Munin's interface.
    # The label can contain any special characters except hash (#) or
    # or forward slash (\).

    #### FIELDNAME.MAX ####

    # Attribute: {fieldname}.max
    # Value: numerical of same data type as the field it belongs to.
    # Type: optional
    # Description: Sets a maximum value. If the fetched value is above "max",
    #   it will be discarded.

    # The format for the variables is:
    #   env.<plugin>_<key>_max

    # The format for the values is a numerical value.

    #### FIELDNAME.MIN ####

    # Attribute: {fieldname}.min
    # Value: numerical of same data type as the field it belongs to.
    # Type: optional
    # Description: Sets a minimum value. If the fetched value is below "min",
    #   it will be discarded.

    # The format for the variables is:
    #   env.<plugin>_<key>_min

    # The format for the values is a numerical value.

    #### FIELDNAME.TYPE ####

    # Attribute: {fieldname}.type
    # Value: GAUGE|COUNTER|DERIVE|ABSOLUTE
    # Type: optional
    # Description: Sets the RRD Data Source Type for this field.
    #   The values must be written in capitals. The type used may
    #   introduce restrictions for {fieldname.value}.
    # Default: GAUGE or DERIVE, depending on the plugin.

    # The default type is GAUGE for most plugins, but DERIVE for plugins
    # that deal with counters, such as replies, queries, etc.

    # The type of the field determines how the data is interpreted
    # by Munin's graphing engine. The type may be one of the following:
    #   GAUGE: A value that can go up and down, e.g. temperature, disk
    #   usage, etc.
    #   COUNTER: A value that only goes up, e.g. number of requests, bytes
    #   sent, etc.
    #   DERIVE: A value that can go up and down, but is derived from a
    #   counter, e.g. network traffic, etc.
    #   ABSOLUTE: A value that is an absolute number, e.g. number of users.

    # The format for the variables is:
    #   env.<plugin>_<key>_type

    # The format for the values is the type of graph to be used.
    # E.g. GAUGE, DERIVE, COUNTER, ABSOLUTE, etc.

    ### MISCELLANEOUS ###

    #### USER AND GROUP ####

    # The user these plugins should run as.
    # The pihole user has access to the CLI password by default.
    user pihole

    # The group these plugins should run as.
    # The pihole group has access to the CLI password by default.
    group pihole

    #### STATEFULNESS ####

    # API responses are cached to reduce the number of requests made to the
    # Pi-hole API. This variable determines the time (in seconds) before
    # cached responses are considered stale.
    env.state_ttl 240

    # The *_state_ttl variables can be used to override the default state_ttl
    # value on a per-plugin basis.

    # The default state ttl may be overridden by setting the
    # <plugin>_state_ttl variable to the desired value.

    # The session_ttl variable determines the time (in seconds) before cached
    # session IDs are considered stale.

    # This variable is only used if session_cache is set to 1 (default 0).
    env.session_ttl 300

    # Persistent session caching is disabled by default, but can be enabled
    # by setting the session_cache variable to 1.
    env.session_cache 0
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
