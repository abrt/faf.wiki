# Operating System Plugins

This is still being designed, RFEs are welcome.

Example:
```
name = "fedora"
nice_name = "Fedora "

def install():
    """
    Called when installing the plugin.
    Create and fill all OS-specific tables and entries here.
    """
    pass

def uninstall():
    """
    Called when uninstalling the plugin.
    Clean up and drop all OS-specific tables and entries here.
    """
    pass

def validate_ureport(ureport):
    """
    Validate the custom part of uReport. Return True/False.
    """
    pass

def save_ureport(ureport):
    """
    Save the custom part of uReport into database.
    """
    pass

def pull_releases():
    """
    Pull releases of the operating system. Update the ACTIVE/EOL status.
    """
    pass

def pull_components():
    """
    Pull components for each release of the operating system.
    """
    pass

def pull_packages():
    """
    Pull packages from the appropriate build system and save them into storage.
    """
    pass

def pull_users():
    """
    Pull users from the appropriate user database and save them into storage.
    """
    pass
```