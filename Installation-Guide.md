# Installation Guide (draft)

This guide will walk you through the installation of FAF assuming you need no special tweaks and you do not need to change default paths.<br /><br />
The guide will focus on Fedora operating system as it is the only one supported at the moment. Every command will also be prepended with `sudo -u faf` so that it is clear that they should be executed with both user and group `faf`. It may work with other credentials as well, but executing as `faf` will prevent future permisson problems.<br /><br />

1. **Switch SELinux to permissive mode**<br />
At the moment there is no way for FAF to work properly with SELinux in enforcing mode.<br /><br />
2. **Set up a database**<br />
FAF requires a working relational database such as MySQL or PostgreSQL. If not already done, set up a database for FAF and install the appropriate python connector package (e.g. `MySQL-python` or `python-psycopg2`).<br />
Refer to https://github.com/abrt/faf/wiki/Storage for more information.<br /><br />
3. **Install FAF**<br />
The preferred way of installing FAF is from packages. At the moment only RPM is supported. There are pre-built packages available for Fedora 18, Fedora 19 and EPEL 6: `http://somerepo/`. These were tested on the appropriate systems.<br /><br />
Other systems may also work, but have not been tested. These can build the packages directly from the git repository:
`$ git clone git://github.com/abrt/faf && cd faf && git checkout new && ./autogen.sh && ./configure && make rpm`<br /><br />
`$ make install` from git may work, but has not been tested either.<br /><br />
4. **Configure FAF**<br />
Open `/etc/faf/faf.conf` and edit `ConnectString` option within `Storage` section to reflect your actual database connection details. The connect string follows RFC1738 format: `driver://user:password@host/database`.<br /><br />
5. **Initialize FAF**<br />
The majority of FAF is controlled by the script `faf` followed by the name of action. The `faf` script should always be executed with both user and group `faf`.<br /><br />
The action `init` is designed to create all required tables, fill them by pre-defined constants and enable all installed plugins. Become `faf` user and execute `faf init` command. One of the ways to do this is to use `sudo` command:<br />
`$ sudo -u faf faf init`<br /><br />
6. **Add repository definitions**<br />
In order to process reports, FAF needs to have access to the packages reports are filed against. FAF gets these packages from standard package repositories. You need to define the repositories that FAF should use. The `repoadd` and `repoimport` actions are handling this.<br /><br />
7. **Pull data from remote services**<br />
First you need to download operating system releases. There is `pull-releases` action which serves this purpose:<br />
`$ sudo -u faf faf pull-releases -o fedora`<br /><br />
Then you need to download components for the releases. This is handled by `pull-components` action. You can specify the operating system with `-o` and the release with `--opsys-release`. If none of these are included, the script will iterate through all available operating systems and releases and download the components for each of them.
`$ sudo -u faf faf pull-components -o fedora --opsys-release 18 --opsys-release 19 --opsys-release rawhide`<br /><br />
