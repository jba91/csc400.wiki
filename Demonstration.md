## HoneyPot

The HoneyPot is a Digital Ocean Droplet that is directly on the internet with a routable IP address. Once configured, you could immediately see denials in `/var/log/messages`:

```
Oct 15 15:27:26 luigi kernel: FINAL_REJECT: IN=eth0 OUT= MAC=76:db:31:2d:76:4c:cc:e1:7f:a8:17:f0:08:00 SRC=123.249.3.253 DST=67.205.131.5 LEN=40 TOS=0x00 
PREC=0x00 TTL=104 ID=256 PROTO=TCP SPT=6000 DPT=3306 WINDOW=16384 RES=0x00 SYN URGP=0 
Oct 15 15:27:57 luigi kernel: FINAL_REJECT: IN=eth0 OUT= MAC=76:db:31:2d:76:4c:cc:e1:7f:a8:17:f0:08:00 SRC=109.248.9.247 DST=67.205.131.5 LEN=40 TOS=0x00 
PREC=0x00 TTL=247 ID=36972 PROTO=TCP SPT=43192 DPT=23374 WINDOW=1024 RES=0x00 SYN URGP=0 
Oct 15 15:28:57 luigi kernel: FINAL_REJECT: IN=eth0 OUT= MAC=76:db:31:2d:76:4c:cc:e1:7f:a8:17:f0:08:00 SRC=42.51.195.229 DST=67.205.131.5 LEN=40 TOS=0x00 
PREC=0x00 TTL=101 ID=256 PROTO=TCP SPT=6000 DPT=3306 WINDOW=16384 RES=0x00 SYN URGP=0 
Oct 15 15:29:10 luigi kernel: FINAL_REJECT: IN=eth0 OUT= MAC=76:db:31:2d:76:4c:cc:e1:7f:a8:17:f0:08:00 SRC=181.214.87.3 DST=67.205.131.5 LEN=40 TOS=0x00 P
REC=0x00 TTL=245 ID=3285 PROTO=TCP SPT=58362 DPT=3399 WINDOW=1024 RES=0x00 SYN URGP=0 
Oct 15 15:31:18 luigi kernel: FINAL_REJECT: IN=eth0 OUT= MAC=76:db:31:2d:76:4c:cc:e1:7f:a8:1b:f0:08:00 SRC=185.56.82.14 DST=67.205.131.5 LEN=40 TOS=0x00 P
REC=0x00 TTL=245 ID=64663 PROTO=TCP SPT=48719 DPT=445 WINDOW=1024 RES=0x00 SYN URGP=0
```
I added the following in /etc/crontab to generate a new list of hostile IP's at 3:00AM every day:
```
00 03 * * * root /usr/local/sbin/get_ips.sh
```

Once the new list is created, I load these values into a SQLite database. If the database does not exist, it is created. Otherwise, we open the existing database and add to it.
```
15 03 * * * root /usr/local/sbin/update_db.py
```

When `/usr/local/sbin/server.py` is executed, the HoneyPot listens on TCP port 55555 for incoming connections from clients. If a client connects, the SQLite database file is tranferred to the client.

On the client side, `client.py` runs out of cron once a day and downloads the SQLite database:
```
00 06 * * * root /usr/local/sbin/client.py
```

At 6:30AM, the database file is opened and any new IP's are added to Firewalld for denial:
```
30 06 * * * root /usr/local/sbin/update_fw.py
```

On the client, to see the IP's in the blacklist:
```
# ipset list blacklist
```

Next: [Conclusion](https://github.com/jba91/csc400/wiki/Conclusion)