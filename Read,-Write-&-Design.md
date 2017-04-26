# Read section 1.4.2 of the Nagios book and document how you would test a nagios plugin on a remote host.

    Every Nagios plugin is an independent and executable that can be ran from the command line using `./.`

    An important plugin for Nagios is the `check_icmp` plugin. It checks whether another computer can be reached via ping,      and it is the only plugin to be used both as a service check and a host check. If it is not working correctly, Nagios will    not work correctly either, since the system cannot perform any service checks as long as it categorizes a host as "down."

    In order to test `check_icmp` plugin, navigate to the plugin directory:

    `cd /usr/lib64/nagios/plugins` followed by `./check_icmp -H <remote.client.ip.address>`


    # Read all of Chapter 2 and outline how you would design your object/config files for a large site. What components will you need?

    For larger organizations, there several configuration methods for more organized structure. This makes it easier to keep track of files and the locations both physically and in the directories of Nagios itself

    Inside the /etc/nagios/nagios.cfg file, there is a section like the following:

    OBJECT CONFIGURATION FILE(S)

    These are the object configuration files in which you define hosts,
    host groups, contacts, contact groups, services, etc.
    You can split your object definitions across several config files
    if you wish (as shown below), or keep them all in a single config file.

    You can specify individual object config files as shown below:

    `cfg_file=/etc/nagios/objects/commands.cfg`
    `cfg_file=/etc/nagios/objects/contacts.cfg`
    `cfg_file=/etc/nagios/objects/timeperiods.cfg`
    `cfg_file=/etc/nagios/objects/templates.cfg`

     `Definitions for monitoring the local (Linux) host`
    `cfg_file=/etc/nagios/objects/localhost.cfg`

     `Definitions for monitoring a Windows machine`
    `cfg_file=/etc/nagios/objects/windows.cfg`

    `Definitions for monitoring a router/switch`
    `cfg_file=/etc/nagios/objects/switch.cfg`

    `Definitions for monitoring a network printer`
    `cfg_file=/etc/nagios/objects/printer.cfg`


    `You can also tell Nagios to process all config files (with a .cfg extension) in a particular directory by using the   cfg_dir`
   `directive as shown below:`

    `cfg_dir=/etc/nagios/servers`
    `cfg_dir=/etc/nagios/printers`
    `cfg_dir=/etc/nagios/switches`
    `cfg_dir=/etc/nagios/routers`

    `cfg_dir=/etc/nagios/conf.d`

It allows you to specify locations for your object, host, and command definitions. You can also specify directories for types of hosts to be monitored and even locations with host subdirectories. 


