--Task 4 —Setup and Use a Firewall (Windows Firewall)

This repository contains my work for Cyber Security Internship – Task 4, where I configured and tested firewall rules using Windows Defender Firewall with Advanced Security.
The objective of this task is to understand how Windows Firewall filters network traffic and how to add, block, and remove rules.

--Objective

Configure and test firewall rules in Windows Firewall to allow or block traffic on specific ports.

--Tools Used

1.Windows 11

2.Windows Defender Firewall with Advanced Security

3.Command Prompt (optional)

--Steps Performed (Windows Firewall)
1️⃣ Opened Windows Firewall

Opened Control Panel → Windows Defender Firewall

Clicked on Advanced Settings to access inbound and outbound rules.

2️⃣ Viewed Existing Firewall Rules

Examined both Inbound Rules and Outbound Rules to understand current traffic permissions.

3️⃣ Created Rule to Block Port 23 (Telnet)

Went to Inbound Rules → New Rule

Selected Port

Chose TCP → Specific local port: 23

Action: Block the connection

Applied the rule to Domain, Private, Public

Named it: Block Telnet (Port 23)

4️⃣ Tested the Firewall Rule

Attempted to access/connect on port 23 to verify that the firewall successfully blocked the traffic.

Confirmed that the rule was working.

5️⃣ Removed the Test Block Rule

After testing, I deleted the custom rule to restore the firewall to its original state.

Right-click → Delete

6️⃣ Documented Everything

Took screenshots of:

Inbound rule created

Blocking settings

Testing results

Added screenshots 


--What I Learned

This task helped me understand:

How Windows Firewall works

How to create, edit, and delete rules

Importance of blocking insecure ports like Telnet (23)

Difference between inbound and outbound filtering

Basic network traffic control and security practice