

#### **What is DLL hijacking**

When a Program tries to load a dll but cant find it.


#### **Target**

Program: fax service

Dll: ualapi

#### **Vulnerability**

Name: [CVE-2020-1048](https://windows-internals.com/printdemon-cve-2020-1048/)

What does it do: Allow arbitrarily write to any location on the disk

How:  Since the printer port can be a file location instead of a actual port
(This is made posibile because sometimes u need to write to PDF )

Privilege: Since the print spooler service create a shadow job in case of unexpected error happens so it can recover from it, the privilege of the print spooler is the priv of the acual user but this is not the case for the shadow job since it takes the system privs since there is no user attached to it.


#### **Exploitation Steps**



##### Foothold using evil winrm

![](pics/Pasted%20image%2020250919133340.png)

##### Setting up ps-empire
![](pics/Pasted%20image%2020250919134015.png)

##### Setting up stager

![](pics/Pasted%20image%2020250919134144.png)

##### Migrating to a stable procces

Name: explorer

```
(Empire: CVYN7Z13) > psinject http explorer

```

##### Check the release

If the release date is older than  Windows 10 Build 2004 its vuln to printdemon

Steps:
1. `usemodule privesc/printdemon`  
2. `set LauncherCode <Base64 Encoded Launcher>`
3. `execute`


![](pics/Pasted%20image%2020250926165624.png)


![](pics/Pasted%20image%2020250926165718.png)


#### **We need restart**
As mentioned in the intro in order for our print job to have privileges to write to `System32`, we need to restart the Print Spooler service. This is a protected process, so the simplest thing to do is restart the machine. Upon restart, our malicious DLL will get written to `System32`. Our script is then written into the registry and will trigger the Fax service to initiate a `SYSTEM` level agent to call back to our Empire server.

#### **Now we have system privs**
![](pics/Pasted%20image%2020250926165844.png)


#### **Progress**
![](pics/Pasted%20image%2020250926170032.png)

![](pics/Pasted%20image%2020250926170226.png)