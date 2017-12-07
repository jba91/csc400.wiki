![](https://raw.githubusercontent.com/jba91/csc400/master/dia1.png)

My solution consists of the following programs:

|   Host   | Program Name    | Function                                                    |
|:---------|----------------:|:------------------------------------------------------------|
| HoneyPot | `get_ips.sh`    | Parses denials in the Firewalld log and creates input file  |
| HoneyPot | `update_db.py`  | Reads input file and loads contents into SQLite DB          |
| HoneyPot | `server.py`     | Fields socket connections from client and transfers DB file |
| Client   | `update_fw.py`  | Reads DB/creates and applies iptables deny rules            |
| Client   | `client.py`     | Fetches latest SQLite DB from HoneyPot                      |


![](https://raw.githubusercontent.com/jba91/csc400/master/dia2.png)