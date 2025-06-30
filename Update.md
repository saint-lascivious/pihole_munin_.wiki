# Update

## Checking if an update is available
To check if there is an update available for `pihole_munin_`, use the `-v`, `version`, `--version` [command](https://github.com/saint-lascivious/pihole_munin_/wiki/Command_List#version).

Example:
```sh
pihole_munin_ --version
```

This command will compare the local and remote versions of `pihole_munin_` using a DNS query for a TXT record at a specially crafted domain (pihole-munin.sainternet.xyz).

---

## Checking the version manually using dig

This can be tested manually using `dig`.

Example:
```sh
dig txt pihole-munin.sainternet.xyz
```

or,

```sh
dig txt +short pihole-munin.sainternet.xyz
```

Sample output:
```sh
saint@sainternet.xyz:~$ dig txt pihole-munin.sainternet.xyz

; <<>> DiG 9.18.30-0ubuntu0.24.04.2-Ubuntu <<>> txt pihole-munin.sainternet.xyz
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 45053
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 2, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 4096
;; QUESTION SECTION:
;pihole-munin.sainternet.xyz.   IN      TXT

;; ANSWER SECTION:
pihole-munin.sainternet.xyz. 60 IN      TXT     "version: 6.1.1"

;; AUTHORITY SECTION:
sainternet.xyz.         1800    IN      NS      dns1.registrar-servers.com.
sainternet.xyz.         1800    IN      NS      dns2.registrar-servers.com.

;; Query time: 2 msec
;; SERVER: 127.0.0.1#53(127.0.0.1) (UDP)
;; WHEN: Mon Jun 30 21:31:59 NZST 2025
;; MSG SIZE  rcvd: 142
```

The version is contained in the `;; ANSWER_SECTION:` of the response.

---

## Updating pihole_munin_

To update `pihole_munin_`, simply use the `-u`, `update`, `--update` [command](https://github.com/saint-lascivious/pihole_munin_/wiki/Command_List#update).

Example:
```sh
pihole_munin_ --update
```