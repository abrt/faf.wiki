# Problem plugins

This is still being designed, RFEs are welcome.

Example:
```
name = "binary"
nice_name = "Crash of user-space binary"

def install():
    """
    Called when installing the plugin.
    Create and fill all problem-specific tables and entries here.
    """
    pass

def uninstall():
    """
    Called when uninstalling the plugin.
    Clean up and drop all problem-specific tables and entries here.
    """
    pass

def validate_ureport(ureport):
    """
    Validate the custom part of uReport. Return True/False.
    """
    pass

def hash_ureport(ureport):
    """
    Used for fast(!) deduplication. If ureport1 and ureport2 are equal
    then hash_ureport(ureport1) == hash_ureport(ureport2). If ureport1
    and ureport2 are not equal, then the hashes are not equal as well.
    """
    pass

def save_ureport(ureport):
    """
    Save the custom part of uReport into database.
    """
    pass

def retrace_symbols():
    """
    Retrace the symbols for the given problem type.
    """
    pass

def compare(problem1, problem2):
    """
    Compare 2 problems returning an integer in range [-100; 100]
    -100: problems are totally different, problem1 > problem2
    0: problems are equal
    100: problems are totally different, problem2 > problem1
    """
    pass

def mass_compare(problems):
    """
    Maybe? clustering is terribly slow even now, calling python
    function on each pair of problems is probably not a good idea.
    satyr & btparser are able to perform a mass compare.
    """
    pass
```