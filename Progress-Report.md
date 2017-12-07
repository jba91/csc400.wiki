## 2017-Oct-22

    * the Azure vm appears to have been compromised
       *  Azure and AWS have firewalls in front of the vm's ← show console
        * see Azure firewall
   *  may have opened up access to port 45678, or httpd was comprimised? not sure
        * new Azure vm created

* looking at using Decision Tree Analysis and Regression using the honeypot logs as training data * several updates to the wiki - updated “System Setup” page with additional information

## Applying Data Science Techniques to Logs
*  [data_science_notes](https://github.com/jba91/csc400/wiki/Data_Science_Notes)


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
