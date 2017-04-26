# /etc/nagios/objects/contacts.cfg



define contact{
        contact_name                    nagiosadmin             ; Short name of user
        use                             generic-contact         ; Inherit default values from generic-contact template (defined above)
        alias                           Nagios Admin            ; Full name of user

        email                           nagios@localhost        ; <<***** CHANGE THIS TO YOUR EMAIL ADDRESS ******
        }

define contact {
contact_name                            high_priority           ; Short name of user
        use                             generic-contact         ; Inherit default values from generic-contact template (defined above)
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
