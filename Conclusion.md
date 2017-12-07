## Lessons Learned/Challenges
* This project involved much of what I've been exposed to while studying Computer Science: IP networks, Python programming, databases, scripting, operating systems and security.
* Configuring the VM's in the cloud took a bit longer than I expected. Learning how to properly harden the machines and configure Firewalld took a fair amount of time.
* The programming part was fairly straight-forward once I had a data input file created.
* Once the VM's were created, they were immediately attacked which made me appreciate how hostile the internet is.
* Blocking thousands of IP addresses was a challenge. I initially had one iptable deny rule for each IP and this worked fine until I reached about 20,000 IP's. Then the Linux host would crash trying to add to the ruleset. This was solved after I discovered IPSet which uses a single rule to block thousands of IP's in a "set".

Overall, the programs I wrote worked fine. They provide an effective way to block known hostile IP addreses to any number of clients.