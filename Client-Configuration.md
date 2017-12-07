We installed and enabled Firewalld on the client hosts the same as the HoneyPot.

Then we installed our Python program `client.py`. This program pulls the latest `ip.db` from the HoneyPot. We run this out of cron and store the SQLite database at `/var/tmp/ip.db` .

We then execute the program `update_fw.py`. This program opens the database and for each IP listed executes:
```
ipset add blacklist IPADDR
```

The ipset feature of Firewalld allows us to block thousands of IP addresses with just one rule in iptables.
Next: [IPSet notes](ipset page)
