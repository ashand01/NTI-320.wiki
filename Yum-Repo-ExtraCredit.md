# This is my RPM server

    ashand01@rpm-server ~]$ history 
    1  sudo yum install rpm-build
    2  sudo yum install redhat-rpm-config
    3  mkdir -p ~/rpmbuild/{BUILD,RPMS,SOURCES,SPECS,SRPMS}
    4  echo '%_topdir %(echo $HOME)/rpmbuild' > ~/.rpmmacros
    5  sudo yum install mak e
    6  sudo yum install make
    7  yum install gcc
    8  rpm -qlp ./path/to/test.rpm
    9  sudo rpm -qlp ./path/to/test.rpm
    10  sudo yum -y install yum-utils
    11  history
    12  sudo su
    13  yum -y install net-tools
    14  sudo yum -y install net-tools
    15  ifconfig
    16  telnet 
    17  sudo yum install telenet
    
   
    23  sudo yum -y install rpm-build make gcc git       
    24  cd /root
    25  cd rpmbuild/
    26  ls -i
    27  cd sources
    28  cd SOURCES
    29  ls
    30  ls -i
    31  git clone https://github.com/NagiosEnterprises/nrpe.git      
    32  git clone https://github.com/NagiosEnterprises/nagioscore.git  
    33  ls
    34  cd nrpe
    35  ls 
    36  ls -l
    37  vim nrpe.spec.in
    38  cd..
    39  cd ..
    40  ls
    41  cd nagioscore
    42  ls -l
    43  vim nagios.spec
    44  cd ..
    45  tar -czvf nrpe-3.1.tar.gz /root/rpmbuild/SOURCES/nrpe 
    46  sudo 
    47  cd ..
    48  cd.
    49  cd ..
    50  pwd
    51  sudo 
    52  sudo tar -czvf nrpe-3.1.tar.gz rpmbuild/SOURCES/nrpe 
    53  sudo tar -czvf nagioscore-4.3.1.tar.gz rpmbuild/SOURCES/nagioscore 
    54  sudo yum -y install yum-utils rpmbuild
    55  sudo yumdownloader --source nrpe
    56  sudo yumdownloader --source nagios
    57  ls
    58  rpm --showrc | grep topdir
    59  ls
    60  rpm -ivh ./nrpe-2.15-7.el7.src.rpm 
    61  ls
    62  ls -l
    63  ls 
    64  cd rpmbuild/SOURCES
    65  LS
    66  ls
    67  cd..
    68  cd ..
    69  rpm -ivh ./nagios-4.2.4-2.el7.src.rpm 
    70  cd rpmbuild/SOURCES
    71  lsd
    72  ls
    73  cd nrpe
    74  ls
    75  cd ..
    76  ls
    77  cd SPECS
    78  ls
    79  vim nrpe.spec
    80  ls -l ../BUILD
    81  cd SOURCES
    82  ls
    83  cd rmpbuild
    84  cd rpmbuild/SOURCES
    85  cd..
    86  cd ..
    87  cd rpmbuild/SOURCES
    88  ls
    89  cd nrpe-3.1
    90  cd ..
    91  ls -l
    92  cd rpmbuild/SOURCES
    93  cd SOURCES
    94  ls
    95  cd nrpe
    96  ls -l
    97  ./configure
    98  sudo yum install -y openssl-devel
    99  ./configure --with-ssl=/usr/bin/openssl --with-ssl-lib=/usr/lib/x86_64-linux-gnu
    100  vim configure
    101  make all
    102  make install 
    103  ls -l
    104  cd docs
    105  ls
    106  cat NRPE.pdf
    107  1;2c1;2c1;2c1;2c
    108  ls
    109  grep nagios /etc/passwd
    110  ls
    111  cd ..
    112  sudo make install
    113  useradd nagios
    114  sudo useradd nagios
    115  sudo make install
    116  systemctl start nrped
    117  systemctl start nrpedsudo 
    118  sudo sudop fjfjgffgjfgjgjgjgffgghggjkljkljkljkl
    119  ls
    120  cd SOURCES
    121  cd rpmbuild/SOURCES
    122  ls
    123  cd nrpe
    124  ls
    125  sudo systemctl start nrpe
    126  sudo setenforce 0
    127  sudo systemctl start nrpe
    128   systemctl start nrpe
    129  sudo setenforce 0
    130   systemctl start nrpe
    131  sudo setenforce 0
    132   systemctl start nrpe
    133  sudo setenforce 0
    134  sudo systemctl start nrpe
    135  ps aux | grep nrpe
    136  find  /usr/local/ -n nrpe.cfg
    137  find  /usr/local/ -name nrpe.cfg
    138  ls -l /usr/local/nagios/
    139  systemctl status nrpe
    140  sudo yum -y install nrpe
    141  sudo systemctl start nrpe
    142  sudo yum- y remove nrpe
    143  cp -f /etc/nagios/nrpe.cfg /usr/local/nagios/etc/nrpe.cf
    144  cp -f /etc/nagios/nrpe.cfg /usr/local/nagios/etc/nrpe.cfg
    145  cd /usr/local/nagios/
    146  cd libexec
    147  ls
    148  pwd
    149  sudo yum install nagios-plugins-all
    150  pwd
    151  cd /usr/local/nagios/libexec
    152  ls
    153  cd /usr/lib64/nagios/plugins
    154  ls
    155  vim /etc/nrpe.cfg
    156  vim /etc/nagios/nrpe.cfg
    157  sudo vim /etc/nagios/nrpe.cfg
    158  vim configure.cfg
    159  history
    160  vim check_cool_plugin
    161  yum list rpm
    162  yum list rpm8
    163  yum list rpm*
    164  tree
    165  tree rpmbuild/BUILDROOT
    166  tree
    167  ls
    168  cd rpmbuild
    169  ls
    170  cd SOURCES
    171  ls
    172  sudo / -name template.spec
    173  sudo find / -name template.spec
    174  cp /usr/share/vim/vimfiles/template.spec rpmbuild /SOURCES
    175  ls
    176  cd rpmbuild
    177  ls
    178  cp /usr/share/vim/vimfiles/template.spec rpmbuild/SOURCES
    179  cp /usr/shmplate.spec SOURCES
    180  pwd
    181  cd SOURCES
    182  ls -l
    183  cat template.spec
    184  ls 
    185  cp check_ali_plugin check_ali_plugin-1.0
    186  sudo cp check_ali_plugin check_ali_plugin-1.0
    187  tar czvf check_ali_plugin-1.0.tar.gz check_ali_plugin-1.0
    188  ls
    189  cd ../SPECS
    190  ls
    191  cp ../SOURCES/template.spec .
    192  ls
    193  cp template.spec check_ali_plugin.spec
    194  sudo vim check_ali_plugin.spec
    195  cd ..
    196  sudo rpmbuild -bb SPECS/check_ali_plugin.spec
    197  sudo vim check_ali_plugin.spec
    198  sudo vim SPECS/check_ali_plugin.spec
    199  sudo rpmbuild -bb SPECS/check_ali_plugin.spec
    200  rpmbuild -bb SPECS/check_ali_plugin.spec
    201  tree SOURCES
    202  ls SOURCES
    203  sudo vim SPECS/check_ali_plugin.spec
    204  rpmbuild -bb SPECS/check_ali_plugin.spec
    205  cd BUILDROOT
    206  ls
    207  tree 
    208  cd ..
    209  rpmbuild -bb SPECS/check_ali_plugin.spec
    210  cd BUILDROOT
    211  tree
    212  cd ..
    213  sudo vim SPECS/check_ali_plugin.spec
    214  sudo yum -y install rpmlint
    215  rpmlint check_ali_plugin
    216  rpmlint check_ali_plugin.spec
    217  ls
    218  sudo vim SPECS/check_ali_plugin.spec
    219  ls
    220  cd SOURCES
    221  tar -f check_ali_plugin-1.0.tar.gz 
    222  tar -tvf check_ali_plugin-1.0.tar.gz 
    223  cd ..
    224  ls
    225  rpmbuild -bb SPECS/check_ali_plugin.spec
    226  ls RPMS
    227  ls RPMS/x86_64/
    228  rpmbuild -bb SPECS/check_ali_plugin.spec
    229  sudo vim SPECS/check_ali_plugin.spec
    230  rpmbuild -bb SPECS/check_ali_plugin.spec
    231  sudo vim SPECS/check_ali_plugin.spec
    232  rpmbuild -bb SPECS/check_ali_plugin.spec
    233  cd RPMS/x86_64/
    234  yum localinstall check_ali_plugin-1.0-1.el7.centos.x86_64.rpm 
    235  sudo yum localinstall check_ali_plugin-1.0-1.el7.centos.x86_64.rpm
    236  cd ..
    237  cd ~
    238  cd /nrpe
    239  cd etc
    240  cd /etc
    241  ls
    242  cd nagios
    243  ls
    244  cat nrpe.cfg
    245  yum install createrepo
    246  sudo yum install createrepo
    247  sudo mkdir -p /repos/CentOS/6/5/Packages
    248  ls
    249  ls -l
    250  createrepo /repos/CentOS/6/5
    251  sudo createrepo /repos/CentOS/6/5
    252  sudo createrepo --update /repos/CentOS/6/5
    253  sudo cp -arv /media/CentOS/Packages/* /repos/CentOS/6/5/
    254  sudo cp -arv /home/CentOS/Packages/* /repos/CentOS/6/5/
    255  sudo cp -arv /media/CentOS/Packages/* /repos/CentOS/6/5/
    256  ls
    257  pwd
    258  ls -l
    259  history 
    260  sudo su
    261  ls
    262  cd rpmbuild
    263  ls
    264  cd RPMS
    265  ls
    266  cd x86_64/
    267  ls
    268  scp yum-repo-a:/home/ashand01
    269  scp check_ali_plugin-1.0-1.el7.centos.x86_64.rpm ashand01@yum-repo-a:/home/ashand01
    270  scp check_ali_plugin-1.0-1.el7.centos.x86_64.rpm ashand01@yumrepo-server:/home/ashand01
    271  ls
    272  pwd
    273  cd ..
    274  ls
    275  cd ..
    276  ls
    277  pwd
    278  scp check_ali_plugin-1.0-1.el7.centos.x86_64.rpm ashand01@yumrepo-server:/home/ashand01
    279  scp /RPMS/x86-64/ check_ali_plugin-1.0-1.el7.centos.x86_64.rpm ashand01@yumrepo-server:/home/ashand01
    280  scp rpmbuild/RPMS/x86-64/ check_ali_plugin-1.0-1.el7.centos.x86_64.rpm ashand01@yumrepo-server:/home/ashand01
    281  scp rpmbuild/RPMS/x86-64/check_ali_plugin-1.0-1.el7.centos.x86_64.rpm ashand01@yumrepo-server:/home/ashand01
    282  scp rpmbuild/RPMS/x86_64/check_ali_plugin-1.0-1.el7.centos.x86_64.rpm ashand01@yumrepo-server:/home/ashand01
    283  scp /RPMS/x86_64/check_ali_plugin-1.0-1.el7.centos.x86_64.rpm ashand01@yumrepo-server:/home/ashand01
    284  sudo yum -y install gcutils
    285  sudo yum -y install gcutil
    286  scp /RPMS/x86_64/check_ali_plugin-1.0-1.el7.centos.x86_64.rpm ashand01@yumrepo-server:/home/ashand01
    287  cd rmpbuild
    288  cd rpmbuilds
    289  home/ashand01/rpmbuild/RPMS/x86_64
    290  pwd
    291  ls
    292  cd rmpbuild
    293  cd rpmbuild
    294  ls
    295  cd RPMS
    296  ls
    297  cd x86_64/
    298  pwd
    299  cd ..
    300  pwd
    301  cd ..
    302  pwd
    303  scp /RPMS/x86_64/check_ali_plugin-1.0-1.el7.centos.x86_64.rpm ashand01@yumrepo-server:/home/ashand01
    304  cd ashand01
    305  pwd
    306  cd /etc
    307  cd ssh/sshd_config
    308  ls -l
    309  cd ssh
    310  ls
    311  vim ssh_config
    312  sudo vim ssh_config
    313  cd ashand01
    314  cd ..
    315  pwd
    316  cd shand01
    317  pw
    318  cd 
    319  pwd
    320  scp rpmbuild/RPMS/x86_64/check_ali_plugin-1.0-1.el7.centos.x86_64.rpm ashand01@yumrepo-server:/home/ashand01
    321  sudo vim ssh_config
    322  cd /etc/
    323  sudo vim ssh_config
    324  cd ssh
    325  ls
    326  sudo vim ssh_config
    327  cd
    328  pwd
    329  scp rpmbuild/RPMS/x86_64/check_ali_plugin-1.0-1.el7.centos.x86_64.rpm ashand01@yumrepo-server:/home/ashand01
    330  cd /etc/ssh
    331  ls
    332  sudo vim ssh_config
    333  cd
    334  service sshd reload
    335  pwd
    336  cd /etc/ssh
    337  ls
    338  sudo vim ssh_config
    339  cd
    340  scp rpmbuild/RPMS/x86_64/check_ali_plugin-1.0-1.el7.centos.x86_64.rpm ashand01@yumrepo-server:/home/ashand01
    341  sudo vim ssh_config
    342  cd /etc/ssh
    343  ls
    344  sudo vim ssh_config
    345   service sshd reload
    346  sudo vim ssh_config
    347  cd /etc/
    348  ls
    349  cd ssh
    350  sudo vim ssh_config
    351  cd
    352  scp rpmbuild/RPMS/x86_64/check_ali_plugin-1.0-1.el7.centos.x86_64.rpm ashand01@yumrepo-server:/home/ashand01
    353  sudo vim ssh_config
    354  cd /etc/ssh
    355  sudo vim ssh_config
    356  cd
    357  systemct restart ssh
    358  systemctl restart ssh
    359  cp rpmbuild/RPMS/x86_64/check_ali_plugin-1.0-1.el7.centos.x86_64.rpm ashand01@yumrepo-server:/home/ashand01
    360  /etc/ssh/ssh_config: line 1: Bad configuration option: o#
    361  /etc/ssh/ssh_config: terminating, 1 bad configuration options
    362* 
    363  sudo systemctl restart ssh
    364  sudo service sshd reload
    365  sudo systemctl restart sshd
    366  cp rpmbuild/RPMS/x86_64/check_ali_plugin-1.0-1.el7.centos.x86_64.rpm ashand01@yumrepo-server:/home/ashand01
    367  cd 
    368  cp rpmbuild/RPMS/x86_64/check_ali_plugin-1.0-1.el7.centos.x86_64.rpm ashand01@yumrepo-server:/home/ashand01
    369  scp rpmbuild/RPMS/x86_64/check_ali_plugin-1.0-1.el7.centos.x86_64.rpm ashand01@yumrepo-server:/home/ashand01
    370  scp / rpmbuild/RPMS/x86_64/check_ali_plugin-1.0-1.el7.centos.x86_64.rpm ashand01@yumrepo-server:/home/ashand01
    371  scp rpmbuild/RPMS/x86_64/check_ali_plugin-1.0-1.el7.centos.x86_64.rpm ashand01@yumrepo-server:/home/ashand01
    372  sudo su
    373  ls
    374  cd
    375  ls
    376  sudo su
    377  ls
    378  history 


# This is my Yum-Repo Server

    1  yum install createrepo
    2  mkdir -p /repos/CentOS/6/5/Packages
    3  createrepo /repos/CentOS/6/5
    4  createrepo --update /repos/CentOS/6/5
    5  cp -arv /media/CentOS/Packages/* /repos/CentOS/6/5/
    6  yum install httpd
    7  ln -s /var/www/html/CentOS /repos/CentOS
    8  yum install vsftpd
    9  ln -s /var/ftp/public/CentOS /repos/CentOS
    10  cd /etc/yum.repos.d
    11  nano local.repo
    12  vim repos.d
    13  history
    14  cp -arv /media/CentOS/Packages/* /repos/CentOS/6/5/
    15  cd 
    16  cd shand01
    17  clear
    18  cd \
    19  cd ./
    20  createrepo /repos/CentOS/6/5
    21  cp -arv /media/CentOS/Packages/* /repos/CentOS/6/5/
    22  createrepo /media/CentOS/packages
    23  ls
    24  cp -arv /media/CentOS/Packages/* /repos/CentOS/7/0/x86_64/
    25  cp -arv /media/CentOS/Packages* /repos/CentOS/7/0/x86_64/
    26  ls
    27  history
    28  cp -arv /root/CentOS/Packages/* /repos/CentOS/6/5/
    29  cd /etc/
    30  ;s
    31  ls
    32  cp -arv /repos/CentOS/6/5/
    33  cp -arv /rpm/CentOS/Packages/* /repos/CentOS/6/5/
    34  cp -arv /rpm/CentOS/Packages/* /repos/CentOS/6/5/
    35  cd nagios
    36  cd ..
    37  sudo su
    38  cp -arv /rpm/CentOS/7/os/x86_64/Packages/* /repos/CentOS/6/5/
    39  cp -arv /rpm/CentOS/7/x86_64/Packages/* /repos/CentOS/6/5/
    40  cp -arv /rpm/CentOS/7/x86_64/Packages/* /repos/CentOS/7/x86_64
    41  cd nagios
    42  history
    43  cp -arv /media/CentOS/Packages/* /repos/CentOS/6/5/"
    44  cp -arv /media/CentOS/Packages/* /repos/CentOS/6/5/
    45  ping 127.0.0.1
    46  mkdir /repos
    47  mkdir /repos
    48  mkdir -p /repos/centos/7/extras/x86_64/packages/
    49  createrepo /repos/centos/7/extras/x86_64/packages/
    50  ls -l/repos/centos/7/extras/x86_64/packages
    51  ls -l /repos/centos/7/extras/x86_64/packages
    52  ls -l /repos/centos/7/extras/x86_64/packag
    53  pwd
    54  pwd
    55  ls
    56  createrepo --update /repos/centos/7/extras/x86_64/packages
    57  yum install httpd
    58  systemctl enable httpd
    59  systemctl start httpd
    60  vim file /etc/httpd/conf.d/welcome.conf.
    61   vim /etc/httpd/conf.d/welcome.conf.
    62  cd /etc
    63  vim welcome.conf
    64  ls
    65   vim /etc/httpd/conf.d/welcome.conf
    66   vim /etc/httpd/conf.d/welcome.conf
    67  systemctl restart httpd
    68  in -s /repos/centos /var/www/html/centos
    69  ln -s /repos/centos /var/www/html/centos
    70  systemctl restart httpd
    71  history 
    [root@yumrepo-server etc]# 

# Screenshot for my Apache Server 

![](http://i65.tinypic.com/20ijofl.png)


# Package Installed 

     [root@httpd-a ashand01]# yum install check_ali_plugin
     Loaded plugins: fastestmirror
     nti-320                                            | 2.9 kB     00:00     
     nti-320/primary_db                                   | 1.6 kB   00:00     
     Loading mirror speeds from cached hostfile
     * base: mirror.team-cymru.org
     * epel: ftp.osuosl.org
     * extras: repos-tx.psychz.net
     * updates: mirror.eboundhost.com
     Resolving Dependencies
     --> Running transaction check
     ---> Package check_ali_plugin.x86_64 0:1.0-1.el7.centos will be installed
     --> Finished Dependency Resolution

    Dependencies Resolved

     ==========================================================================
     Package              Arch       Version                Repository   Size
     ==========================================================================
     Installing:
     check_ali_plugin     x86_64     1.0-1.el7.centos       nti-320     2.5 k

    Transaction Summary
    ==========================================================================
    Install  1 Package

    Total download size: 2.5 k
    Installed size: 50  
    Is this ok [y/d/N]: y
    Downloading packages:
    check_ali_plugin-1.0-1.el7.centos.x86_64.rpm         | 2.5 kB   00:00     
    Running transaction check
    Running transaction test
    Transaction test succeeded
    Running transaction
    Installing : check_ali_plugin-1.0-1.el7.centos.x86_64               1/1 
    Verifying  : check_ali_plugin-1.0-1.el7.centos.x86_64               1/1 

    Installed:
    check_ali_plugin.x86_64 0:1.0-1.el7.centos                              

    Complete!
    [root@httpd-a ashand01]# 