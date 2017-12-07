# Overview
My Project originally was intended to compare the security of (3) different cloud providers - AWS, Azure and Digital Ocean. A web server(Apache) and also a SecureShell Honeypot (Cowrie) were installed on a Linux VM on each cloud provider and the data was analyzed. 

After analyzing the results and seeing all of the hostile activity thrown at the VM's, I decided to use these HoneyPots as a way to harvest hostile IP addresses. After all, there were no DNS entries associated with these VM's. No one had any reason to access the Web Servers running on these hosts other than try to break into them. 

I changed the firewall configuration to block and log all inbound connections(except for me ssh'ing to port 45678 and administer the machines from a single IP - my cable modem. ) The IP addresses were then placed in a text file and made available to clients. 

A python server using sockets was created to share the file to clients. Another Python client program was created to fetch the IP list from the server/HoneyPot.

The clients then added new IP addresses to a local SQLite DB that fed into their own Firewalld configuration. Connections from these IP's would be immediately denied.

# Use Cases

If you created a web server, ports 80 and 443 would necessarily be allowed through the firewall so the world could access your site. Instead of allowing known hostile IP addresses to continually probe and try to break into your site, you could install the Python client program and dynamically block known hostile IP addresses.

You could create several HoneyPot servers on different providers that did nothing but harvest these known attacking IP addresses and then feed those IP's to your web servers. This would add another layer of protection to your web services. It will also cut down on the amount of work the servers do. Instead of processing these requests, Firewalld blocks them before the Apache does not have to do any work servicing the request.

In short, this is a cheap and easy way to improve the security of web services.

# Table of Contents
[Progress Report](https://github.com/jba91/csc400/wiki/Progress-Report)