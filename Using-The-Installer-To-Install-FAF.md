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
The script will then check the state of your system and prepare a list of steps required to make FAF work properly. You will then be presented with the list asking for confirmation to execute the actions. After confirming, the installer will take care of everything automatically. This may take from a few seconds up to several minutes based on what actions are required.<br /><br />

3. **Perform site-specific tweaks**<br />
If you have picked to set up the database engine later, you need to update `ConnectString` in `Storage` section of `/etc/faf/faf.conf`. After fixing the config file, you need to run `faf init` as `faf` user.<br /><br />
To be able to receive uReports, you need to fill the database with operating system metadata - releases and components. These are mandatory parts of uReport that must match against the data in storage.<br />
When using Fedora, `faf pull-releases -o fedora` and `faf pull-components -o fedora` will connect to Fedora services and pull the data automatically.<br />
For others you need to add the releases manually e.g. `faf releaseadd -o rhel --opsys-release 7.0 -s UNDER_DEVELOPMENT`.<br />
There are two possibilities to define components:<br />
 - Add them manually with `faf compadd`. This allows you to have a whitelist of "supported" components. uReports reported against an unsupported component will not be processed.
 - Set `CreateComponents = True` in the `uReport` section of `/etc/faf/faf.conf`. This will automatically create a new component in the storage whenever it is missing. This should however only be used in a safe environment, as spoofed uReports may easily fill the storage with fake components.<br /><br />

4. **Ready to go**<br />
If everything goes well, the FAF WebUI runs at `http://localhost/faf`. Do not forget to open firewall port so that users from the network can start sending uReports.<br /><br />
*Note:* The installer only installs a subset of FAF, you can always add the remaining features (more operating systems, new actions) by manually installing the `faf-$feature` package and running `faf init`.<br /><br />
*Note:* There is currently a problem with Django dependencies installing the WebUI on EPEL 6. We will try to fix this ASAP.