## This is a draft

FAF includes an installer that helps to set up the stack as easily as possible. Unfortunately the installer is strongly focused on Fedora and its derivates and is unlikely to work with other distributions. In order to install FAF you need to:<br /><br />

1. **Get the installer itself**<br />
There are pre-built packages for Fedora and EPEL:<br />
[Fedora 19](http://mtoman.fedorapeople.org/faf/fedora/19/abrt-server-0.9.beta3-1.fc19.noarch.rpm)<br />
[Fedora 20](http://mtoman.fedorapeople.org/faf/fedora/20/abrt-server-0.9.beta3-1.fc20.noarch.rpm)<br />
[Fedora rawhide](http://mtoman.fedorapeople.org/faf/fedora/rawhide/abrt-server-0.9.beta3-1.fc21.noarch.rpm)<br />
[EPEL 6](http://mtoman.fedorapeople.org/faf/epel/6/abrt-server-0.9.beta3-1.el6.noarch.rpm)<br />
[EPEL 7](http://mtoman.fedorapeople.org/faf/epel/7/abrt-server-0.9.beta3-1.el7.noarch.rpm)<br /><br />
Others may get the installer directly from git: https://github.com/abrt/faf/blob/new/src/bin/abrt-server-install<br />
The only dependency not included in minimal install is `yum-utils`.<br /><br />

2. **Run the installer**<br />
Run `abrt-server-install` as root. First of all you will be asked to pick a database engine to use. At this moment *PostgreSQL* is recommended. Picking PostgreSQL will install the `postgresql-server` package and start the server, with FAF connecting to its UNIX socket. *SQLite* is useful for debugging, but it lacks a variety of features (such as foreign keys or parallel access) and is hardly usable in production. FAF unfortunately does not work with MySQL or MariaDB at the moment because of their limitations. If you wish to set up a custom database engine (e.g. an external PostgreSQL instance or a completely different one), you can pick *Set up later* and update the configuration file manually after the installation has finished.<br /><br />
The script will then check the state of your system and prepare a list of steps required to make FAF work properly. You will then be presented with the list asking for confirmation to execute the actions. After confirming, the installer will take care of everything automatically. This may take from a few seconds up to several minutes based on what actions are required.