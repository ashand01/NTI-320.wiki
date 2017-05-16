       [ashand01@rpm-server ~]$ history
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
        18  tree 
        19  tree ~
        20  yum -y install tree
        21  sudo yum -y install tree
        22  tree ~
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
        79  vim nrpe.spec
        80  ls -l ../BUILD
        81  cd SOURCES
        82  ls
        83  cd rmpbuild
        84  cd rpmbuild/SOURCES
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

#ExtraCredit Create repo

        250  createrepo /repos/CentOS/6/5
        251  sudo createrepo /repos/CentOS/6/5
        252  sudo createrepo --update /repos/CentOS/6/5
        253  sudo cp -arv /media/CentOS/Packages/* /repos/CentOS/6/5/
        254  sudo cp -arv /home/CentOS/Packages/* /repos/CentOS/6/5/
        255  sudo cp -arv /media/CentOS/Packages/* /repos/CentOS/6/5/
      
      




 # My Spec file 
    Name:           check_ali_plugin
    Version:        1.0
    Release:        1%{?dist}
    Summary:        this is ali's nagios nrpe plugin

    Group:          nti-320-ashand01
    License:        GPL
    URL:            http://www.github.com
    Source0:        check_ali_plugin-1.0.tar.gz

    BuildRequires:  bash
    Requires:       nagios, check_nrpe_plugin

    %description
    this is ali's nagios nrpe plugin

    %prep
    %setup -q


    %build



    %install
    rm -rf %{buildroot}

    mkdir -p %{buildroot}/usr/lib64/nagios/plugins
 
    install -m 0755 %{name} %{buildroot}/usr/lib64/nagios/plugins/%{name}

    %clean
    rm -rf %{buildroot}

    %files
    /usr/lib64/nagios/plugins/check_ali_plugin

    %post
    sudo chown nagios:nagios /usr/lib64/nagios/plugins/check_ali_plugin
    sudo chmod +x /usr/lib64/nagios/plugins/check_ali_plugin
 



   # Spec file annotation { RMP SECTIONS}

    Preamble -- The preamble section contains information about the package being built and define any dependencies to 
            the package. In general, the preamble consists of entries, one per line, that start with a tag followed by 
            a colon, and then some information.

    %prep -- In this section, we prepare the software for building process. 
         Any previous builds are removed during this process and the source file(.tar) file is expanded, etc.




#  NRPE rpm packages we are not using the Preamble or %prep sections in a spec files.
    

    %setup -- which removes any previous builds, untar the source files and changes the ownership of the files. 
	      You can also use sh scripts under %prep section to perform this action but %setup macro simplifies the 
      process by using predefined sh scripts.

    %build -- This is the section that is responsible for performing the build. Usually the %build section is an sh script.
    %install -- the %install section is also executed as sh script just like %prep and %build. This is the step that is 
            used for the installation.

    %files -- This section contains the list of files that are part of the package. 

    %clean -- This section instructs the RPM to clean up any files that are not part of the application’s normal build 
          area. 

 # CHROOT 
    is an operation that changes the apparent root directory for the current running process and their children. A program 
    that is run in such a modified environment cannot access files and commands outside that environmental directory tree. 
    This modified environment is called a chroot jail.
    Source:  https://wiki.archlinux.org/index.php/change_root
