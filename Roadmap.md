# Roadmap

Draft

## Stage 1
* Finish design
* Agree on coding style
* Agree on commit process

## Stage 2
* Create control scripts
* - Create controller binary
* - `save-reports`
* - `create-problems`
* - `pull-os-metadata`
* - `pull-packages`
* - `pull-bugs`
* - `report`
* Create problem plugins
* - Common superclass
* - Binary (at the moment USERSPACE in faf, CCpp in ABRT)
* - Python
* - Kerneloops
* - Java?
* Create operating system plugins
* - Common superclass
* - Fedora
* - openSUSE
* Create bug tracker plugins
* - Common superclass
* - RHBZ
* - faf
* - kerneloops?
* - libreport?

## Stage 3
TBD, some ideas:
* Add more distributions
* Add more problem types
* Incorporate some knowledgebase
* Cross-distro patch backporting? (uh!)