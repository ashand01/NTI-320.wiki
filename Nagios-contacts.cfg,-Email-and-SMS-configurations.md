# /etc/nagios/objects/contacts.cfg


`# CONTACTS.CFG - SAMPLE CONTACT/CONTACTGROUP DEFINITIONS`
`#`
`#`
`# NOTES: This config file provides you with some example contact and contact`
`#        group definitions that you can reference in host and service`
`#        definitions.`
`#       `
`#        You don't need to keep these definitions in a separate file from your`
`#        other object definitions.  This has been done just to make things`
`#        easier to understand.`
`#`
`###############################################################################`



`###############################################################################`
`###############################################################################`
`#`
`# CONTACTS`
`#`
`###############################################################################`
`###############################################################################`

`# Just one contact defined by default - the Nagios admin (that's you)`
`# This contact definition inherits a lot of default values from the 'generic-contact' `
`# template which is defined elsewhere.`

`define contact{`
        `contact_name                    nagiosadmin             ; Short name of user`
        `use                             generic-contact         ; Inherit default values from generic-contact template (defined above)`
        `alias                           Nagios Admin            ; Full name of user`

        `email                           nagios@localhost        ; <<***** CHANGE THIS TO YOUR EMAIL ADDRESS ******`
        `}`

`define contact {`
`contact_name                            high_priority           ; Short name of user`
        `use                             generic-contact         ; Inherit default values from generic-contact template (defined above)`
        `alias                           me high priority             ; Full name of user`

        `email                            ******@seattlecentral.edu         ; <<***** CHANGE THIS TO YOUR EMAIL ADDRESS ******`
        `pager                                   206-778-4098`
        `service_notification_period             24x7`
    `service_notification_options            w,u,c,r,f,s`
    `service_notification_commands           notify-service-by-email`
    `host_notification_period                24x7`
    `host_notification_options               d,u,r,f,s`
    `host_notification_commands              notify-service-by-email`
        `}`

`define contact{`
        `contact_name                    medium_priority           ; Short name of user`
        `use                             generic-contact         ; Inherit default values from generic-contact template (defined above)`
        `alias                           me medium priority            ; Full name of user`

        `email                           *********@tmomail.net`
                                                                      `; <<***** CHANGE THIS TO YOUR EMAIL ADDRESS ******`
        `}`
`define contact{`
        `contact_name                    low_priority           ; Short name of user`
        `use                             generic-contact         ; Inherit default values from generic-contact template (defined above)`
        `alias                           me low priority            ; Full name of user`

        `email                           *********@tmomail.net        `
                                                                      `; <<***** CHANGE THIS TO YOUR EMAIL ADDRESS ******`
        `}`
`###############################################################################`
`###############################################################################`
`#`
`# CONTACT GROUPS`
`#`
`###############################################################################`
`###############################################################################`

`# We only have one contact in this simple configuration file, so there is`
`# no need to create more than one contact group.`

`define contactgroup{`
        `contactgroup_name       highpriority`
        `alias                   High`
        `members                 high_priority`
        `}`
`define contactgroup{`
        `contactgroup_name       mediumpriority`
        `alias                   medium`
        `members                 medium_priority`
        `}`
`define contactgroup{`
        `contactgroup_name       lowpriority`
        `alias                   low`
        `members                 low_priority`
        `}`
`define contactgroup{`
        `contactgroup_name       admins`
        `alias                   Nagios Administrators`
        `members                 nagiosadmin`
        `}`


