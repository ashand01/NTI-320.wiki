# 1-What is SNMP? How is it used by Cacti?
SNMP is the Simple Network Management Protocol. It is part of the TCP/IP networking suite and is an application layer protocol. SNMP processes the transfer of management information between devices. It helps network administrators to manage network performance, find and solve problems, and plan for growth. The Cacti Monitoring Server is capable of using SNMP versions 1, 2, and 3. Version 1 is very simple, but offers limited capabilities. Version 2 is flexible, easy to implement, and offers a variety of management options. Version 2 is recommended by the Cacti Group.

#  2-What command would you use to see all SNMP oids on a server?
OIDs or Object Identifiers uniquely identify manged objects in a Management Information Base hierarchy.
This command can be used to view the all SNMP OIDS on a server
### 
``````_snmpwalk -c public <server.ip.address> -v2c | grep oid_``````

# Cacti Graph Documentation
A-************ Install SNMP tools using the following command************

``````sudo yum install net-snmp``````

B- ************Copy snmp file and create a new one************

``````mv /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.orig``````
``````touch /etc/snmp/snmpd.conf``````

C-************Then edit an SNMP config to look like the following************

``````vim /etc/snmp/snmpd.conf``````


``````# A user 'myUser' is being defined with the community string 'myCommunity' and source network 10.138.0.0/24``````

``````com2sec myUser 10.138.0.0/24 myCommunity``````

``````# myUser is added into the group 'myGroup' and the permission of the group is defined``````

``````group    myGroup    v1         myUser``````
``````group    myGroup    v2c        myUser``````
``````view all included .1``````
``````access myGroup    ""    any    noauth     exact    all    all    none``````

D- ************Restart snmpd service, and add it to startup service list************

``````service snmpd restart``````
``````chkconfig snmpd on``````

E- ************Testing SNMP************

``````snmpwalk -c myCommunity <server.ip.address> -v2c``````