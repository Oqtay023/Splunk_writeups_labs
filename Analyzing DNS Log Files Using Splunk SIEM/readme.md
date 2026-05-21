# Analyzing DNS Log Files Using Splunk SIEM

First we need to digest the DNS.log file into splunk so we can create an index from it.

After that we can start analyzing:
![Alt Text](first.png)
![Alt Text](second.png)

We currently have these fields which are not enough for further investigation that's why we create new fields:
![Alt Text](4th.png)

We select a sample data so we can choose the patterns.

![Alt Text](5th.png)
192.168.202.83 is source ip

45561 is source port

192.168.207.4 is destination ip

53 destination port

44.206.168.192.in-addr.arpa is fqdn (Fully qualified domain name)

With this we created the important fields. Now lets do some searches:
![Alt Text](6th.png)

This command allows us to see the top 5 requested domains from our internal devices.

Which gives us these results.
![Alt Text](7th.png)

This is another command which gives us the source ips in sorted way to show which ones requested the most.

10.10.117.210 requested 75943 times. Which is something that we can investigate.
![Alt Text](8th.png)

This command shows us the top 5 domains that 10.10.117.210 requested.


Querying stats.norton.com and ratings-wrs.symantec.com is suspicious. These domains are security reputation services. This behavior is associated with defensive evasion. malware checking if its C2 domains are blacklisted before making contact.

![Alt Text](9th.png)
We ran this command to see how the traffic is distributed, in order to catch hints. We can see that all traffic from 10.10.117.210 happened in the same hour and zero activity recorded before or after that. This pattern is inconsistent with normal user behavior, which typically distributes traffic across active hours.
