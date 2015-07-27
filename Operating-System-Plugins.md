Every Operating System Plugin must subclass `pyfaf.opsys.System` class directly. The file containing the class should be placed into `$PYTHONDIR/pyfaf/opsys/` directory, its name should not start with an underscore `_` and it should have `.py` extension. This will trigger an automatic import and register the plugin.

Each Operating System Plugin needs to have a `name` attribute, which is a short identifier of the plugin, should be lowercase and with no spaces (it will also be used as command line identifier of the operating system). It also needs a `nice_name` attribute, which is the full name as it should be shown to end users.

Each plugin should override the following methods. Even if you do not need the method, you can just use something like `self.log_info("method XYZ is not required for My Operating System")`.
- `__init__(self, *args, **kwargs)` - At least call `super` to initialize the superclass. This gives you the benefit of unified logging with `self.log_debug`, `self.log_info`, `self.log_warn` and `self.log_error`.<br /><br />
- `validate_ureport(self, ureport)` - Validate the operating system part of the uReport. Please note that `ureport` argument is not the whole uReport, but only the `ureport["os"]` sub-object. `name`, `version` and `architecture` keys are already processed by the generic validator. You must raise `FafError` or any of its subclasses if the uReport is invalid. Returning `True` is only a way to explicitely show everything is OK, the return value is actually checked nowhere.<br /><br />
- `validate_packages(self, packages)` - Validate the packages list from the uReport. Please note that `packages` argument is the `ureport["packages"]` sub-object. You must raise `FafError` or any of its subclasses if any part of a package is invalid. Returning `True` is only a way to explicitely show everything is OK, the return value is actually checked nowhere.<br /><br />
- `save_ureport(self, db, db_report, ureport, packages, flush=False, count=1)` - Associate all the operating system data to the actual report. You get `db` - the `pyfaf.storage.Database` object through which you can query the storage, `db_report` - the `pyfaf.storage.Report` object you are associating to (not necessarily flushed into DB, thus it does not need to have a valid `id` attribute), `ureport` and `packages` which have already passed `validate_*` and `flush` - whether the caller wants you to flush `db` afterwards or not. `count` specifies the count of this report being currently saved, see `save-reports --speedup` action.<br /><br />
- `get_releases(self)` - Get the list of releases (or versions) of your operating system. Return a dictionary `{"release1": properties", "release2": properties2, ...}` where properties is a dictionary `{'property1': "value1", "property2": "value2", ...}`. Example:
```
{
  "1.0": { "status": "END_OF_LIFE" },
  "1.1": { "status": "LIVE" },
  "2.0": { "status": "BETA" },
}
```
The releases will be appended to the `nice_name` to identify operating system releases such as `Operating System 1.0`, `Operating System 1.1` etc.<br /><br />
- `get_components(self, release)` - Get a list of supported components of the given operating system release. The `release` argument will be the same as returned from `get_releases`. Return a list of strings.<br /><br />
- `get_component_acls(self, component, release=None)` - Get the ACLs (maintainer, co-maintainer, qa, ...) of a given component. Return a dictionary `{"username1": acls1, "username2": acls2, ...}` where `acls` is a dictionary `{"acl1": True, "acl2": False, ...}`. If `release` is `None`, return a dictionary of ACLs through all available releases such as `{"1.0": self.get_component_acls(component, "1.0"), "2.0": self.get_component_acls(component, "2.0"), ...}`. Examples:
```
{
  "user1": { "maintainer": True, "watch_bugs": True, "commit": True },
  "user2": { "maintainer": False, "watch_bugs": True, "commit": False },
}
```
```
{
  "1.0": {
    "user1": { "maintainer": True },
    "user2": { "maintainer": False },
  },
  "2.0": {
    "user2": { "maintainer": True },
  },
}
```
- `get_build_candidates(self, db)` - Get builds that are not yet assigned to a component, but are candidates for the current operating system. You get `db` - the `pyfaf.storage.Database` object through which you can query the storage.<br /><br />
- `check_pkgname_match(self, packages, parser)` - Verify whether a package in uReport matches the given knowledgebase rule. You get `packages` - the `ureport["packages"]` sub-object and `parser` - `_sre.SRE_Pattern` (created by `re.compile(pattern)`).

All registered operating systems are loaded into a dictionary `pyfaf.opsys.systems` where the `name` attribute is used as key and and the actual plugin instance as value:

```
>>> pyfaf.opsys.systems
{"fedora": <pyfaf.opsys.fedora.Fedora at 0x280b850>}
```