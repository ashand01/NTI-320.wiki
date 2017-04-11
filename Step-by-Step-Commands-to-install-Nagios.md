    5  yum install nagios
    6  systemctl enable nagios
    7  systemctl start nagios
    8  yum install httpd
    9  systemctl enable httpd
   10  systemctl start httpd
   11  cd /etc/httpd
   12  ls
   13  cd conf.d
   14  ls
   15  cp nagios.conf nagios.conf.orig
   16  vim nagios.conf
   17  locate nagios.conf
   18  locate nagios.conf.d
   19  htpasswd /etc/nagios/passwd nagiosadm
   20  yum install nrpe
   21   yum install nagios-plugins
   22  systemctl enable nrpe
   23  systemctl start nrpe
   24  systemct resart nagios
   25  systemctl restart nagios
   26  sytemctl restart httpd
   27  systemctl restart httpd
   28  htpasswd -c /etc/nagios/passwd nagiosadmin
   29  head /etc/nagios/nagios.cfg 
   30  systemctl restart nagios
   31  systemctl stop nrpe
   32  systemctl disable nrpe
   33  systemctl stop httpd
   34  systemctl stop nagios
   35  ps aux nagios
   36  ps -a
   37  ps aux | grep nagios
   38  ps aux | grep httpd
   39  systemctl start nagios
   40  systemctl start httpd
   41  ps aux | grep httpd
   42  ps aux | grep nagios
   43  usr/sbin/nagios -v /etc/nagios/nagios.cfg
   44  /usr/sbin/nagios -v /etc/nagios/nagios.cfg
   45  yum install nagios plugins
   46  /usr/sbin/nagios -v /etc/nagios/nagios.cfg
   47  yum install wget
   48  yum install nagios-plugins-all
   49  /usr/sbin/nagios -v /etc/nagios/nagios.cfg
   50  systemctl restart nagios
   51  yum install nagios-plugins-all
   52  systemctl restart nagios
   53  top
   54  systemctl enable nagios
   55  systemctl start nagios
   56  systemctl restart https
   57  systemctl restart httpd
   58  setenforce 0
   59  ps aux | grep nrpe
   60  systemctl start nrpe
   61  systemctl restart nagios
   62  cd /etc/nagios
   63  ls
   64  cd /etc/nagios/conf.d
   65  vim nagios.cfg
   66  cd conf.d
   67  ubuntu.cfg
   68  cd conf.d
   69  ubuntu.cfg
   70  vim ubuntu.cfg
   71  vim ubuntu.cfg
   72  /usr/sbin/nagios -v /etc/nagios/nagios.cfg
  
