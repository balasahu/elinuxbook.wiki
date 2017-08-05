## Introduction

Netdata is nothing but a nice daemon used to real time performance monitor of linux systems. Performance Monitor in the sense Hardware Monitoring (like Disk Usage, Memory Usage, RAID usage, LVM usage, SWAP memory Usage, Kernel performance and so on.), Network Monitoring (Eg : Bandwidth Usage, Network link up and down status, PING status and so on.), System process like number of started and stoped services and daemons and its utilization, SNMP devices and so on. We have so many tools to check all these things (eg : fdisk, ps, top, free, ping, netstat…etc.) in linux but netdata provides us all the required and mendatory features in a single place.

You can install this tool on almost all linux distros but here we are going to see how to install netdata on CentOS/Redhat Linux System. Configuration steps of netdata is so easy and doesn’t takes much time.

So let’s have look at the steps below to install and configure netdata real time performace monitor tool in linux.

### Follow the below steps to Install Netdata – Real Time Performance Monitor Tool in Linux

Step :  1 Install Required Packages

First we need to install required packages and it’s dependencies of Netdata.

Required Packages are :

autoconf , git, curl, automake, gcc, libmnl-devel, libuuid-devel, lm_sensors, make, MySQL-python, nc, pkgconfig, zlib-devel, python, python-psycopg2, PyYAML, psmisc

Refer the Sample output for install required packages.

# Install Required Packages

`[root@localhost ~]# yum -y install autoconf git curl automake gcc libmnl-devel libuuid-devel lm_sensors make MySQL-python nc pkgconfig zlib-devel python python-psycopg2 PyYAML psmisc`

[Read Complete Article](http://www.elinuxbook.com/netdata-for-real-time-performance-monitor-in-linux/)
