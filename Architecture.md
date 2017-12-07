![](https://raw.githubusercontent.com/jba91/csc400/master/dia2.png)

All of the hosts in my project run CentOS 7. However, the programs I wrote will run un-modified on any Linux distribution. I first hardened the HoneyPot and then configured sshd to run on TCP port 45678 and allowed access to it only from a limited set of networks (SCSU) and individual IP's (my cable modem). Finally, I configured Firewalld to deny all other traffic and log the denials to `/var/log/messages.`

My solution consists of the following programs:

## HoneyPot
On the HoneyPot, (3) programs are installed. `get_ips.sh` is run out cron every day at 3:00AM UTC time. This shell scripts takes all of the firewall denials in `/var/log/messages` and parses them to grab only the date, time and source IP of the attackers. This information is then written to a text file.

The Python program `update_db.py` runs at 3:15AM UTC. It loads new IP's from the text file into a SQLite database.

Finally, `server.py` runs continuously and listens on TCP port 55555 for connections from clients. It uses sockets to send the SQLite database to any clients allowed to connect to this port.

|   Host   | Program Name    | Function                                                    |
|:---------|----------------:|:------------------------------------------------------------|
| HoneyPot | `get_ips.sh`    | Parses denials in the Firewalld log and creates input file  |
| HoneyPot | `update_db.py`  | Reads input file and loads contents into SQLite DB          |
| HoneyPot | `server.py`     | Fields socket connections from client and transfers DB file |

## Client

On the client side, `client.py` runs out of cron at 6:00AM daily. This Python program fetches the latest IP database. `update_fw.py` runs at 6:30AM every day and loads any new IP's into the firewall blacklist.

|   Host   | Program Name    | Function                                                    |
|:---------|----------------:|:------------------------------------------------------------|
| Client   | `client.py`     | Fetches latest SQLite DB from HoneyPot                      |
| Client   | `update_fw.py`  | Reads DB/creates and applies iptables deny rules            |

Next: [HoneyPot Configuration](https://github.com/jba91/csc400/wiki/HoneyPot)