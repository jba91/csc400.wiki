We installed and enabled Firewalld on the client hosts the same as the HoneyPot.

The Python program `client.py` pulls the latest `ip.db` from the HoneyPot. This out of cron and stores the SQLite database at `/var/tmp/ip.db` .

We then execute the program `update_fw.py`. This program opens the database and for each IP listed executes:
```
ipset add blacklist IPADDR
```

The ipset feature of Firewalld allows us to block thousands of IP addresses with just one rule in iptables.

Next: [IPSet notes](https://github.com/jba91/csc400/wiki/IPSet)
