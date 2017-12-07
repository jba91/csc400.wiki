## Notes while developing the Dynamic Firewall

## 2017-Nov-26

* improved the get_ips.sh shell script


## 2017-Nov-24

* started to codeusing a SQLite database instead of a text file to hold the IP data
* clients can fetch the database and then decide themselves how to use the list of IP addresses - use the entire list, only use the last 30 days worth of data, etc
*configured /etc/logrotate.conf to rotate /var/log/messages yearly instead of weekly (for testing)
*transferring the file using sockets in Python successfully, may try to incorporate some kind of encryption for the file
*the server program that shares the IP list is multithreaded now - can handle more than one connection at a time
*I attempted to create a Python program that would simulate connections from random IP's but for some reason Firewalld on the HoneyPot would not log the denials - maybe it somehow knows they packets have spoofed source IP's? I wanted to simulate the internet traffic on my own VM's but will just use the Digital Ocean VM for testing since I could not make this work.

## 2017-Nov-15
   * created the shell script that gathers up all the hostile IP addresses from the firewalld log
*  writes Month/Day/Time/IP address to /tmp/hostile_ip_list.txt
*  shell script get_ips.sh
*  created the Python server program that shares the list of hostile IP addresses
*  this program runs on the HoneyPot host which gathers the hostile IP's
*  the server listens on TCP port 55555
*  clients connect using another Python program which downloads the file


## 2017-Nov-09

* met with Dr. Antonios on the status of the project
* discussed the analysis of the HTTP logs from AWStats
*    discussed client software to automatically blacklist IP's harvest from the honeypot
*    figure out how to extract the IP's from the firewall denials in /var/log/messages and store them in a SQLite database - create a Python script
*    [SQLite](https://www.sqlite.org/) does not require a database server, stored the db in a file
*    transfer this db file to the client machine(s)
*    create a development environment using Virtualbox so I can test the Python programs
*    create test HoneyPot vm
*    create test client vm


## 2017-Nov-01

   *  After running the VM's for about a month, I stopped collecting data. I believe I have enough web server and firewall logs to make some conclusions.
   *  Running cowrie proved to be a problem as the cowrie daemon died on a few occasions - I am assuming because of the activity performed by people logging into the honeypot. Also, the Azure VM appears to have been compromised. I am assuming it was done through cowrie as there is nothing else open to internet, only cowrie on port 22 Apache on port 80. Apache only serves up a simple HTML page so it is unlikely that was exploited. The Azure VM was the one compromised - when I checked the Azure console, it showed that the VM transferred 80GB worth of data over the last 8 hours! Also, I was unable to ssh into the server. I immediately shut it down and rebuilt it from scratch. At that point, I disabled cowrie on the other VM's as well and decided to just use the data captured up until that point.
* Some important differences between how the cloud providers configure their VMs:
* Digital Ocean has no packer filtering layer in front of the VM It is up to you to secure the host. The host also has a routeable IP address. In our case, 67.205.131.5.
* Azure also gives you a routable IP address (40.71.181.69) but provides a filtering layer between your vm and the internet.
        * The AWS VM is accessed via a routable IP (54.210.92.8) but the actual VM has a non-routable IP addresses (172.31.30.231) with some kind of NAT (Network Address Translation) layer that protects your host. Interestingly, the AWS VM received more than double the HTTP traffic as the other two providers. This suggests that AWS IP's are a greater target than Digital Ocean or Azure.

### Change to my original mission

*    After closely investigating the logs from the Cowrie honeypots, web server and firewall, I've decided to develop a solution for dynamically blocking hostile IP addresses. Since the honeypots are not advertised anywhere, any traffic to them can assumed to be hostile. That is, anyone trying to ssh into any of these VM's is trolling for a machine to break into.
* I have started writing a Python program that will monitor Firewalld rejections on a honeypot and communicate the offending IP's to a client. I am limiting myself to Linux clients only.
* A linux host running the Python client will be notified of a denial on the honeypot and then dynamically add a rule in its own Firewalld configuration to proactively block that IP.

 * Analyze the Firewall logs
 * work on a python program
 * How can we authenticate the clients?
 * Use SSL for encrypted sessions?
 * Use Python sockets for the communication between client and server?



## 2017-Oct-24

*  Cowrie crashed on Digital Ocean and AWS
*  analyzing logs


## 2017-Oct-22

    *the Azure vm appears to have been compromised
       *Azure and AWS have firewalls in front of the vm's ← show console
        *see Azure firewall
   * may have opened up access to port 45678, or httpd was comprimised? not sure
        *new Azure vm created

* looking at using Decision Tree Analysis and Regression using the honeypot logs as training data * several updates to the wiki - updated “System Setup” page with additional information

##  2017-Oct-14

Response to Feedback

If you've recently received specific feedback about some aspect of your project, provide details of how you've addressed it. Leave blank otherwise.

“You missed our meeting on Wednesday so I want to provide you with some comments your revised proposal by email. As I understand it, the goal of your project is to aid cloud developers at evaluating the security of each of the common cloud vendors (Azure, Amazon, Google, etc.). Your approach is to set up a honeypot on each vendor and collect statistics about frequency of attacks.

The implicit assumption that your proposal seems to make is that if vendor A got 100 attacks, while vendor B got 200, the conclusion is that B is less secure. The problem I see is that collecting data from each honeypot does not allow one to make a statement about each cloud vendor’s security. Evaluating the security of a platform is a much more complex problem that needs to take into consideration security practices within cloud vendor, among other things.”

Hello Prof. Antonios,

I have revised my proposal (see attached). Also, please see http://csc400.aliwalas.com:8080 where I will be keeping detailed notes of the project.

Your points are valid. However, I will not be looking only at the frequency of attacks but also the type of attacks and also their source. When creating the honeypots, I immediately noticed that two of the providers use non-routable IP's on the actual viirtual machines that I created:

Digital Ocean

`[jba@luigi ~]$ ifconfig eth0 | grep "inet "
        inet 67.205.131.5  netmask 255.255.240.0  broadcast 67.205.143.255`

 Microsoft Azure

`[jba@toad ~]$ ifconfig eth0 | grep "inet "`
        `inet 10.0.0.5  netmask 255.255.255.0  broadcast 10.0.0.255`

AWS

`[jba@ip-172-31-30-231 ~]$ ifconfig eth0 | grep "inet "`
        `inet 172.31.30.231  netmask 255.255.240.0  broadcast 172.31.31.255`

To access all the VM's (see http://csc400.aliwalas.com:8080/doku.php?id=access), each provider gave me a routable IP adress. The fact that the AWS and Azure virtual machines use a non-routable IP address implies that they use some sort of NAT/proxy in between the VM and the internet which may provide some sort of filtering to protect the VM's. Or possibly, that filtering is a service that can be activated for an additional fee. The Digital Ocean VM, on the other hand, is accessed through a routable IP address. That suggests that this VM is “naked” on the internet. It is possible that when the analysis is complete, my Digital Ocean VM will see more attacks from other Digital Ocean IP's since it is on a routable network range.

I am hoping that you see the value in my experiment. I have already gathered several days worth of logs on 2 of my VM's and will start analyzing the results this week. Even if all the results are about equal (which I doubt they will be), I think the exercise is still valuable since the conclusion will be that VM's on any of the providers require the same level of hardening.
Specific Tasks Completed

List and discuss specific tasks you've completed or made progress on since the last update (one-on-one meeting or online report). Be as detailed as possible.

This week I started building the AWS honeypot and am just about complete. The D.O. and Azure honeypots have been collecting data for several days now. I know have a good build process for installing CentOS, hardening ssh, installing my ssh keys, installing the Cowrie honeypot, and configuring firewalld. All of these are detailed at http://csc400.aliwalas.com:8080 .

Short Term Tasks

List and discuss specific tasks that you plan to complete in the short term (next 1-2 weeks).

My goals this week are to investigate the best ways to analyze the three sets of logs I am collecting:

    the ssh honeypot logs from Cowrie
    httpd logs
    firewalld denials

I need to figure out how to graphically represent the data to simplify comparing the three providers.

## Stumbling Blocks

## Discuss any stumbling blocks you are currently facing with respect to meeting short-term project objectives.

   * I am planning to use Python to parse and graph the output. I do have to analyze the logs to see how to group the various attacks and make them graphable. I will probably try to make a text report first.
* Currently using a shell script to extract the firewalls denials, this seems much easier than doing the same in Python but I will try converting the shell script to Python using sockets in Python to transfer the IP list, this is not encrypted

## Describe progress

## Which currently best describes your progress towards meeting project milestones?

This project required a lot of time to create an environment that was able to collect data. I had to purchase accounts at each provider, create the VM's, install the honeypot software, configure the web server and firewall to log output. Now that I am mostly done with that and have it all documented, I am in a good position to start actually analyzing the data captured.
