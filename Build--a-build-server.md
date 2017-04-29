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



 # Sample Spec

    Name:    ali_spec
    Version: 1
    Release: 1%{?dist}
    Summary: student learning network

    License: GPL
    Source0: beta 

   