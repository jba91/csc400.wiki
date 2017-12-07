![](https://raw.githubusercontent.com/jba91/csc400/master/dia2.png)

All of the hosts in my project run CentOS 7. However, the programs I wrote will run un-modified on any Linux distribution. I first hardened the HoneyPot and then configured sshd to run on TCP port 45678 and allowed access to it only from a limited set of networks (SCSU) and individual IP's (my cable modem). Finally, I configured Firewalld to deny all other traffic and log the denials to `/var/log/messages.`


My solution consists of the following programs:

On the HoneyPot, (3) programs are installed. `get_ips.sh` is run out cron every day at 3:00AM UTC time. This shell script grabs all of the firewall

The Python program `update_db.py` runs at 3:15AM UTC and

|   Host   | Program Name    | Function                                                    |
|:---------|----------------:|:------------------------------------------------------------|
| HoneyPot | `get_ips.sh`    | Parses denials in the Firewalld log and creates input file  |
| HoneyPot | `update_db.py`  | Reads input file and loads contents into SQLite DB          |
| HoneyPot | `server.py`     | Fields socket connections from client and transfers DB file |


|   Host   | Program Name    | Function                                                    |
|:---------|----------------:|:------------------------------------------------------------|
| Client   | `update_fw.py`  | Reads DB/creates and applies iptables deny rules            |
| Client   | `client.py`     | Fetches latest SQLite DB from HoneyPot                      |


