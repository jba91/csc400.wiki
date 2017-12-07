# Overview
My project originally was intended to compare the security of (3) different cloud providers - AWS, Azure and Digital Ocean. The Apache web server and the SSH HoneyPot Cowrie were installed on Linux VMs on each cloud provider and the data was analyzed. 

After analyzing the results and seeing all of the hostile activity thrown at the VMs, I decided to use these HoneyPots as a way to harvest hostile IP addresses. There were no DNS entries associated with these VMs. No one had any reason to access the web servers running on these hosts other than try to break into them. 

I decided to create a database of hostile IP's and distribute it to clients who would then automatically deny traffic originating from these IP addresses. The programs I wrote serve as an **Intrusion Prevention System** suitable for any host running Linux and Firewalld, which is most modern Linux systems.

![](https://raw.githubusercontent.com/jba91/csc400/master/dia1.png)


# Use Cases
There are many steps you can take to harden a system that will be on the internet - run the latest version of your operating system, regularly patch the system, use a firewall to limit remote logins except from a limited set of IP's, force users to use ssh keys (disable password authentication), disable root logins, etc.

Despite following these and other best practices, a public server is still vulnerable to attack. If you are running a public web server, for example, you must allow access to TCP ports 80 (HTTP) and 443 (HTTPS). Any weakness in your web software will be exploited. Is there a way to minimize your exposure to known hostile parties?

My project centers around a HoneyPot that does nothing but harvest hostile IP addresses. These addresses are essentially a *blacklist* that can be distributed to clients. My solution consists of a set of Python programs that automatically creates and updates this blacklist and distributes it to clients. On the client side, the firewalls are automatically updated to deny traffic from these hostile IP's.

In short, I have developed a cheap and easy way to vastly improve the security of hosts exposed to the internet.

The next page is the [architecture](https://github.com/jba91/csc400/wiki/Architecture)