Every Problem Plugin must subclass `pyfaf.problemtypes.ProblemType` class directly. The file containing the class should be placed into `$PYTHONDIR/pyfaf/problemtypes/` directory, its name should not start with an underscore `_` and it should have `.py` extension. This will trigger an automatic import and register the plugin.

Each Problem Plugin needs to have a `name` attribute, which is a short identifier of the plugin, should be lowercase and with no spaces (it will also be used as command line identifier of the problem type). It also needs a `nice_name` attribute, which is the full description as it should be shown to end users.

Each plugin should override the following methods. Even if you do not need the method, you can just use something like `self.log_info("method XYZ is not required for this type of problems")`.

- `__init__(self, *args, **kwargs)` - At least call super to initialize the superclass. This gives you the benefit of unified logging with self.log_debug, self.log_info, self.log_warn and self.log_error. <br /><br />
- `validate_ureport(self, ureport)` - Validate the problem part of the uReport. Please note that `ureport` argument is not the whole uReport, but only the `ureport["problem"]` sub-object. `name` is already processed by the generic validator. You must raise `FafError` or any of its subclasses if the uReport is invalid. Returning True is only a way to explicitely show everything is OK, the return value is actually checked nowhere.<br /><br />
- `hash_ureport(self, ureport)` - **Quickly** compute an UUID for the given uReport. Pleas note that `ureport` argument is not the whole uReport, but only the `ureport["problem"]` sub-object. The hash is used for identifying the problem and for duplicate detection. If `ureport1 == ureport2` then `hash_ureport(ureport1) == hash_ureport(ureport2)`. If `ureport1` and `ureport2` differ, hashes must differ as well.<br /><br />
- `save_ureport(self, db, db_report, ureport, flush=False)` - Associate all the problem-specific data to the actual report. You get `db` - the `pyfaf.storage.Database` object through which you can query the storage, `db_report` - the `pyfaf.storage.Report` object you are associating to (not necessarily flushed into DB, thus it does not need to have a valid `id` attribute), `ureport` which has already passed `validate_ureport` and `flush` - whether the caller wants you to flush `db` afterwards or not.<br /><br />
- `save_ureport_post_flush(self)` - You may need to do some actions after the data has been flushed to storage. This is necessary if you want to add LOBs to your objects, as LOBs are saved under the primary key of the objects, which is assigned at the moment of flush.<br /><br />
- `get_component_name(self, ureport)` - Get the component name against which the report should be filed.<br /><br />
- `get_ssources_for_retrace(self, db)` - Get a list of `pyfaf.storage.SymbolSource` objects that need to be retraced. You get `db` - the `pyfaf.storage.Database` object through which you can query the storage.<br /><br />
- `find_packages_for_ssource(self, db, db_ssource)` - Fix `db_ssource` if necessary (e.g. UsrMove or make the path absolute), find the appropriate debuginfo, binary and source packages and return `(db_ssource_fixed, (db_debug_pkg, db_bin_pkg, db_src_pkg))`. You get `db` - the `pyfaf.storage.Database` object through which you can query the storage and `db_ssource` - the `pyfaf.storage.SymbolSource` object that should be processed.<br /><br />
- `retrace(self, db, task)` - Execute the retrace process. You get `db` - the `pyfaf.storage.Database` object through which you can query the storage and `task` - the `pyfaf.retrace.RetraceTask` object that contains unpacked paths of all required packages. Do not flush `db`.<br /><br />
- `compare(self, db_report1, db_report2)` - Compare two `pyfaf.storage.Report` objects. Return an integer where negative => `db_report1` > `db_report2`; 0 => `db_report1` = `db_report2`; positive => `db_report2` > `db_report1`.<br /><br />
- `mass_compare(self, db_reports)` - Compare many `pyfaf.storage.Report` objects at the same time. Some libraries (`btparser`, `satyr`) provide a way to compare many reports at the same time returing a `btparser.Distances` or `satyr.Distances` object. This may be a significant speed optimization. Return `(db_reports_new, distances)` where `db_reports_new` is an ordered subset of `db_reports` (some of `db_reports` may be invalid or not comparable with others, so these should be skipped). The order of `db_reports_new` must match the order of values in `distances`.<br /><br />
- `check_btpath_match(self, ureport, parser)` - Verify whether a path in uReport stacktrace matches the given knowledgebase rule. You get `ureport` - the `ureport["problem"]` sub-object and `parser` - `_sre.SRE_Pattern` (created by `re.compile(pattern)`).<br /><br />

All registered operating systems are loaded into a dictionary `pyfaf.problemtypes.problemtypes` where the name attribute is used as key and and the actual plugin instance as value:
```
>>> pyfaf.problemtypes.problemtypes
{
 "core": <pyfaf.problemtypes.core.CoredumpProblem at 0x3828990>,
 "kerneloops": <pyfaf.problemtypes.kerneloops.KerneloopsProblem at 0x3828a90>,
 "python": <pyfaf.problemtypes.python.PythonProblem at 0x3828a10>
}
```