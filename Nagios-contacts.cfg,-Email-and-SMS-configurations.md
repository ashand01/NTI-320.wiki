    # /etc/nagios/objects/contacts.cfg



    define contact{
            contact_name                    nagiosadmin             ; Short name of user
            use                             generic-contact         ; Inherit default values from generic-contact template        (defined above)
            alias                           Nagios Admin            ; Full name of user

            email                           nagios@localhost        ; <<***** CHANGE THIS TO YOUR EMAIL ADDRESS ******
            }

    define contact {
    contact_name                            high_priority           ; Short name of user
            use                             generic-contact         ; Inherit default values from generic-contact template   (defined above)
            alias                           me high priority             ; Full name of user

            email                            *******@seattlecentral.edu         ; <<***** CHANGE THIS TO YOUR EMAIL ADDRESS ******
        pager                                   ********
        service_notification_period             24x7
    service_notification_options            w,u,c,r,f,s
    service_notification_commands           notify-service-by-email
    host_notification_period                24x7
    host_notification_options               d,u,r,f,s
    host_notification_commands              notify-service-by-email
        }

     define contact{
            contact_name                    medium_priority           ; Short name of user
            use                             generic-contact         ; Inherit default values from generic-contact template (defined above)
            alias                           me medium priority            ; Full name of user
 
            email                           *******@tmomail.net
                                                                      ; <<***** CHANGE THIS TO YOUR EMAIL ADDRESS ******
            }
    define contact{
            contact_name                    low_priority           ; Short name of user
            use                             generic-contact         ; Inherit default values from generic-contact template (defined above)
            alias                           me low priority            ; Full name of user

            email                           ********@tmomail.net        
                                                                      ; <<***** CHANGE THIS TO YOUR EMAIL ADDRESS ******
            }

    # CONTACT GROUPS

     define contactgroup{
            contactgroup_name       highpriority
            alias                   High
            members                 high_priority
            }
    define contactgroup{
            contactgroup_name       mediumpriority
            alias                   medium
            members                 medium_priority
            }
    define contactgroup{
            contactgroup_name       lowpriority
            alias                   low
            members                 low_priority
            }
    define contactgroup{
            contactgroup_name       admins
            alias                   Nagios Administrators
            members                 nagiosadmin
            }




    #  My Client machine(Ubuntu.cfg): test-a machine 



    # Define a host for the test-a machine

    define host{
            use                     linux-server            ; Name of host template to use
                                                        ; This host definition will inherit all variables that are defined
                                                        ; in (or inherited by) the linux-server host template definition.
            host_name               test-a
            alias                   test-a
            address                 10.128.0.3
            contact_groups          admins,highpriority,mediumpriority,lowpriority
            }

    ###############################################################################
    ###############################################################################
    #
    # SERVICE DEFINITIONS
    #
    ###############################################################################
    ###############################################################################

    # Define a service to "ping" the test-a machine

    define service{
            use                             generic-service         ; Name of service template to use
            host_name                       test-a
            service_description             PING
            check_command                   check_ping!100.0,20%!500.0,60%
            contact_groups                  mediumpriority
            }

    # Define a service to check HTTP on the test-a machine.
     Disable notifications for this service by default, as not all users may have HTTP enabled.

    define service{
            use                             generic-service         ; Name of service template to use
            host_name                       test-a
            service_description             HTTP
            check_command                   check_http
            notifications_enabled           0
            contact_groups                  highpriority,mediumpriority
            }

     # Define a service to check the disk space of the root partition
     on the test-a machine.  Warning if < 20% free, critical if
     < 10% free space on partition.

     define service{
            use                             generic-service         ; Name of service template to use
            host_name                       test-a
            service_description             Root Partition
            check_command                                 check_nrpe!check_disk!20%!10%!/
            contact_groups                  mediumpriority
            }

     # Define a service to check the number of currently logged in
     users on the test-a machine.  Warning if > 20 users, critical
     if > 50 users.

     define service{
            use                             generic-service         ; Name of service template to use
            host_name                       test-a
            service_description             Current Users
            check_command                                 check_nrpe!check_users!20!50
            contact_groups                  lowpriority
            }


    # Define a service to check the number of currently running processes
    on the test-1-nti-320 machine.  Warning if > 250 processes, critical if
    > 400 processes.

     define service{
            use                             generic-service         ; Name of service template to use
            host_name                       test-a
            service_description             Total Processes
            check_command                                 check_nrpe!check_procs!250!400!RSZDT
             contact_groups                  lowpriority
             }

    # Define a service to check the load on the test-a machine.

    define service{
            use                             generic-service         ; Name of service template to use
            host_name                       test-a
            service_description             Current Load
            check_command                                 check_nrpe!check_load!5.0,4.0,3.0!10.0,6.0,4.0
            contact_groups                  mediumpriority
            }

     # Define a service to check SSH on the test-a machine.
      Disable notifications for this service by default, as not all users may have SSH enabled.

      define service{
            use                             generic-service         ; Name of service template to use
            host_name                       test-a
            service_description             SSH
            check_command                                 check_ssh
            notifications_enabled                   0
            contact_groups                  highpriority
            }
 

    #To check services defined here you need to install nagios plugins and nrpe on remote host and define

    the commands in /etc/nagios/objects/commands.cfg
           command_name    check_load
           command_line    $USER1$/check_load -w $ARG1$ -c $ARG2$
           }


     # 'check_disk' command definition

     define command{
            command_name    check_disk
            command_line    $USER1$/check_disk -w $ARG1$ -c $ARG2$ -p $ARG3$
            }


    # 'check_procs' command definition

     define command{
           command_name    check_procs
           command_line    $USER1$/check_procs -w $ARG1$ -c $ARG2$ -s $ARG3$
           }


     # 'check_users' command definition

    define command{
            command_name    check_users
            command_line    $USER1$/check_users -w $ARG1$ -c $ARG2$
            }


    # SMS image 
![](http://i67.tinypic.com/29hi5x.png)



![](https://plus.google.com/photos/106734789883868429354/album/6413420932811322001/6413420933439467890?authkey=CJ2v6cLgpa2uSA)