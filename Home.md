# STEP BY STEP NAGIOS CORE 4.3 INSTALLATION ON REDHAT/CENTOS/FEDORA

## Introduction

In this article we are going to discuss on How to Install Nagios Core 4.3 on CentOS/Redhat. Nagios Core is a Open Source Software is a System and Network Monitoring tool developed by Worldwide Nagios Community on year 1999. It comes with wide range of features used to Monitor Servers and System Health, Networking devices like Switch, Router, Applications and so on. It’s an Cross Platform  application available for all kind of Operating Systems (Linux, Microsoft Windows, Vmware ESX).

### Features : 

* Nagios Core can be used to Monitor Server Health, Networking Devices like Switch, Routers..etc, Services, Applications..etc.
* Gives alerts of Servers and Applications Outage.
* Nagios Core capable of send alerts of any critical issues through different medium like SMS, Emails.
* Can be download Historical Reports of Network Issues and Outage’s and so many other things.
* Supports Network Protocols like HTTP, FTP, POP3, SSH…etc..
* Provides Log Files Support for each and every operations.

### Installation Steps : 

We need to install some packages and dependencies before Nagios Core Installation. So Follow the below steps to do so.

Before Installation of Nagios Core 4.3 we have to install LAMP Stack. to do so refer the below command. Here I used httpd* and php* so that all packages related httpd and php will install which is needed by nagios core.

`[root@localhost ~]# yum -y install httpd* php* mysql mysql-server   # Installing LAMP Stack`

Now start the apache service.

`[root@localhost ~]# /etc/init.d/httpd start   # Starting Apache Service`
`Starting httpd:                                            [  OK  ]`

Start the httpd service on Startup.

`[root@localhost ~]# chkconfig --level 35 httpd on   # Start httpd service on Startup`

[Read Complete Article](http://www.elinuxbook.com/nagios-core-installation-on-centos/)