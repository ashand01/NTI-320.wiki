1. * 1-yum install nagios
1. * 2-systemctl enable nagios
1. * 3-systemctl start nagios
1. * 4-yum install httpd
1. * 5-systemctl enable httpd
1. * 6-systemctl start httpd
1. * 7-cd /etc/httpd
1. * 8-cp nagios.conf nagios.conf.orig
1. * 9-vim nagios.conf
1. * 10-locate nagios.conf.d
1. * 11-htpasswd /etc/nagios/passwd nagiosadm
1. * 12-yum install nrpe
1. * 13-yum install nagios-plugins
1. * 14-systemctl enable nrpe
1. * 15-systemctl start nrpe
1. * 16-systemct resart nagios
1. * 17-systemctl restart nagios
1. * 18-sytemctl restart httpd
1. * 19-systemctl restart httpd
1. * 20-htpasswd -c /etc/nagios/passwd nagiosadmi
1. * 21-head /etc/nagios/nagios.cfg
1. * 22-systemctl restart nagios
1. * 23-systemctl stop nrpe
1. * 24-systemctl disable nrpe
1. * 25-systemctl stop httpd
1. * 26-systemctl stop nagios
1. * 27-yum install wget
1. * 28-/usr/sbin/nagios -v /etc/nagios/nagios.cfg

