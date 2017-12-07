# Overview
My project originally was intended to compare the security of (3) different cloud providers - AWS, Azure and Digital Ocean. The Apache web server and the SSH HoneyPot Cowrie were installed on Linux VM's on each cloud provider and the data was analyzed. 

After analyzing the results and seeing all of the hostile activity thrown at the VM's, I decided to use these HoneyPots as a way to harvest hostile IP addresses. There were no DNS entries associated with these VM's. No one had any reason to access the web servers running on these hosts other than try to break into them. 

I decided to create a database of hostile IP's and distribute it to clients who would then automatically deny traffic originating from these IP addresses. The programs I wrote serve as an **Intrusion Prevention System** suitable for any host running Linux and Firewalld (which is most modern Linux systems).

# Use Cases
There are many steps you can take to harden a system that will be on the internet - run the latest version of your operating system, regularly patch the system, use a firewall to limit remote logins except from a limited set of IP's, force users to use ssh keys (disable password authentication), disable root logins,...

Despite following these and other best practices, a public server is still vulnerable to attack. If you are running a public web server, for example, you must allow access to TCP ports 80 (HTTP) and 443 (HTTPS). Any weakness in your web software will be exploited. Is there a way to minimize your exposure to known hostile parties?

My project centers around creating a HoneyPot that does nothing but harvest hostile IP addresses. These addresses are then distributed to clients who 

If you created a web server, ports 80 and 443 would necessarily be allowed through the firewall so the world could access your site. Instead of allowing known hostile IP addresses to continually probe and try to break into your site, you could install the Python client program and dynamically block known hostile IP addresses.

You could create several HoneyPot servers on different providers that did nothing but harvest these known attacking IP addresses and then feed those IP's to your web servers. This would add another layer of protection to your web services. It will also cut down on the amount of work the servers do. Instead of processing these requests, Firewalld blocks them before the Apache does not have to do any work servicing the request.

In short, this is a cheap and easy way to improve the security of web services.

# Table of Contents
[Progress Report](https://github.com/jba91/csc400/wiki/Progress-Report)