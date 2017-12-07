###  2017-Oct-14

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

To access all the VM's 