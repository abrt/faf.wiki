# Control Scripts
Control scripts may also be considered plugins - they are adding actions to the controller binary `faf`. Scripts are expected to use stock argument parser, which includes some default options (the script may add its own options).

```
faf <action> [options]

faf save-reports
faf create-problems
faf retrace --problemtype {binary,kerneloops,...}
faf pull-opsys-metadata --opsys {fedora,opensuse,...}
faf pull-users --opsys {fedora,opensuse,...}
faf pull-builds --opsys {fedora,opensuse,...} --opsys-version {17,18,rawhide,12.1,12.2,Factory,...}
faf pull-bugs --bugtracker {rhbz,launchpad,...}
faf report --problemtype {binary,kerneloops,...} --bugtracker {rhbz,kerneloops,...}

# generic
-v                 verbosity INFO
-vv                verbosity DEBUG
-vvv               verbosity SQL
# problem plugin
-p --problemtype problem type (must match problem plugin name)
# OS plugin
-o --opsys         operating system (must match OS plugin name)
# bug tracker plugin
-b --bugtracker    bug tracker (must match bug tracker plugin name)
```