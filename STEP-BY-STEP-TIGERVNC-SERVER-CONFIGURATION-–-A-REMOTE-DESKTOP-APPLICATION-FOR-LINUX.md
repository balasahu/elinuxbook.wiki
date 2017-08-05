## Introduction

In this article we are going to discuss on How to configure TigerVNC Server in RHEL/CentOS/Fedora. VNC stands for Virtual Network Computing is a open source application used to share the desktop remotely in GUI (Graphical User Interface) format. It uses RFB (Remote Frame Buffer) protocol to transfer data over network. TigerVNC Server is a independent application comes for all kinds of operating systems i.e Windows, Linux, MacOS. VNC was first invented on year 1998 at AT&T lab in Cambridge. Usually the port number of TigerVNC Server is 5901, 5902 but we can customize the port Number. In TigerVNC Server also we need a Server to instalkl Server application and a client from where we can take remote of VNC Server. From client side we have tool called VNC Viewer. Here also we have one disadvantage in TigerVNC Server is it used RFB protocol to transfer data over network which is completely not secure but better then telnet. Like telnet TigerVNC Server not transfers data plain in text format. But we can implement extra security layer for VNC Server.

So Let’s have a look at configuration steps of TigerVNC Server in RHEL/CentOS/Fedora Linux.

### Follow the below steps to configure TigerVNC Server (Remote Desktop Application for Linux)

Server Side :

IP Address – 192.168.0.105

First configure the Ethernet Card, Here in my practice Lab its eth0 and IP address is 192.168.0.105 as shown on the output below.

`[root@localhost ~]# ifconfig eth0   # Check the IP Address`

[Read Complete Article](http://www.elinuxbook.com/tigervnc-server-configuration-remote-desktop-application-for-linux/)