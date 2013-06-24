# Repository Plugins

Every Repository Plugin must subclass `pyfaf.repos.Repo` class directly. The file containing the class should be placed into `$PYTHONDIR/pyfaf/repos/` directory, its name should not start with an underscore `_` and it should have `.py` extension. This will trigger an automatic import and register the plugin.

Each plugin should override the following methods:
- `__init__(self, *args, **kwargs)` - At least call `super` to initialize the superclass. This gives you the benefit of unified logging with `self.log_debug`, `self.log_info`, `self.log_warn` and `self.log_error`.<br /><br />
- `list_packages(self, architectures)` - Get all the packages from the repository that are built for any architecture specified in `architectures`. Return a list of dictionaries:
```
{
  "url": "http://localhost/fafrepo/glibc-2.16-31.fc18.x86_64.rpm", # URL to download from
  "type": "rpm",                                                   # package type - rpm/deb/tgz/...
  "name": "glibc",                                                 # package name
  "version": "2.16",                                               # upstream version
  "release": "31.fc18",                                            # downstream version
  "arch": "x86_64",                                                # architecture
  "base_package_name": "glibc",                                    # source package name (a.k.a. component)
  "filename": "glibc-2.16-31.fc18.x86_64.rpm",                     # file name
  "epoch": "0",                                                    # if necessary
}
```

All registered repository types are loaded into a dictionary `pyfaf.repos.repo_types` where the lowercased class name is used as key and and the actual plugin class as value (unlike other plugins, repositories do not instanciate the class and do not require the `name` attribute):

```
>>> pyfaf.repos.repo_types
{"yum": pyfaf.repos.yum.Yum}
```