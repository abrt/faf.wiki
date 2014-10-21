Every Solution Finder Plugin must subclass `pyfaf.solutionfinders.SolutionFinder` class directly. The file containing the class should be placed into `$PYTHONDIR/pyfaf/solutionsfinders/` directory, its name should not start with an underscore `_` and it should have `.py` extension. This will trigger an automatic import and register the plugin.

Each Solution Finder Plugin needs to have a `name` attribute, which is a short identifier of the plugin, should be lowercase and with no spaces.

Each plugin should override the following methods:
- `__init__(self, *args, **kwargs)` - At least call `super` to initialize the superclass. This gives you the benefit of unified logging with `self.log_debug`, `self.log_info`, `self.log_warn` and `self.log_error`.<br /><br />
- `find_solution_ureport(self, db, ureport)` - Check if there are solutions for the given `ureport` (`dict`). Returns a solution object specified below or `None`. <br /><br />
- `find_solution_db_report(self, db, db_report)` - Check if there are solutions for the given `db_report` (`Report`). Returns a solution object specified below or `None`.

Solution object must have these attributes:
- `cause` - A short description of the cause
- `url` - An URL with more information
- `note_text` - Plain text solution description
- `note_html` - HTML formatted solution description

All registered actions are loaded into a dictionary `pyfaf.solutionfinders.solutionfinders` where the name attribute is used as key and and the actual plugin instance as value