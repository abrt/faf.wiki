# Roadmap
Draft

## Stage 1
Before starting the implementation

* Finish design
* Agree on coding style
* Agree on commit process
* Rename the project

## Stage 2
Achieve a maintainable application with the same functionality as the former implementation

* Rework git directory structure
* Change the SPEC to follow https://github.com/abrt/faf/wiki/Packaging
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
* Create operating system plugins
* - Common superclass
* - Fedora
* - openSUSE
* Create bug tracker plugins
* - Common superclass
* - RHBZ
* - faf
* - kerneloops

## Stage 3
Push it forward, not really structured, just some ideas:
* Add more distributions
* Add more problem types
* Convince people to use it :)
* Incorporate some knowledgebase
* Cross-distro patch backporting? (uh!)