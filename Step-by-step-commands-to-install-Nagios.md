1. * yum install nagios
1. * systemctl enable nagios
1. * systemctl start nagios
1. * yum install httpd
1. * systemctl enable httpd
1. * systemctl start httpd
1. * cd /etc/httpd
1. * cp nagios.conf nagios.conf.orig
1. * vim nagios.conf
1. * locate nagios.conf.d
1. * htpasswd /etc/nagios/passwd nagiosadm
1. * yum install nrpe
1. * yum install nagios-plugins
1. * systemctl enable nrpe
1. * systemctl start nrpe
1. * systemct resart nagios
1. * systemctl restart nagios
1. * sytemctl restart httpd
1. * systemctl restart httpd
1. * htpasswd -c /etc/nagios/passwd nagiosadmi
1. * head /etc/nagios/nagios.cfg
1. * systemctl restart nagios
1. * systemctl stop nrpe
1. * systemctl disable nrpe
1. * systemctl stop httpd
1. * systemctl stop nagios
1. * yum install wget
1. * /usr/sbin/nagios -v /etc/nagios/nagios.cfg

