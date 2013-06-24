Every Action Plugin must subclass `pyfaf.actions.Action` class directly. The file containing the class should be placed into `$PYTHONDIR/pyfaf/actions/` directory, its name should not start with an underscore `_` and it should have `.py` extension. This will trigger an automatic import and register the plugin.

Each Action Plugin needs to have a `name` attribute, which is a short identifier of the plugin, should be lowercase and with no spaces (it will also be used as command line identifier of the action when executing `$ faf <action> ...`).

Each plugin should override the following methods:
- `__init__(self, *args, **kwargs)` - At least call `super` to initialize the superclass. This gives you the benefit of unified logging with `self.log_debug`, `self.log_info`, `self.log_warn` and `self.log_error`.<br /><br />
- `tweak_cmdline_parser(self, parser)` - Tweak the command line parser with action-specific options. If you need no special tweaking, you can omit this method completely.<br /><br />
- `run(self, db, cmdline)` - Implement the actual action. It is called when `$ faf <your_action> ...` is executed and gives you a connection to storage `db` and a parsed command line `cmdline` (including the custom options specified by `tweak_cmdline_parser`).

All registered actions are loaded into a dictionary `pyfaf.actions.actions` where the name attribute is used as key and and the actual plugin instance as value:
```
>>> pyfaf.actions.actions
{
 "archadd": <pyfaf.actions.archadd.ArchAdd at 0x3d3cc50>,
 "archlist": <pyfaf.actions.archlist.ArchList at 0x3d3ccd0>,
 "init": <pyfaf.actions.init.Init at 0x3d3cb50>,
 "opsysadd": <pyfaf.actions.opsysadd.OpSysAdd at 0x3d3c490>,
 "opsysdel": <pyfaf.actions.opsysdel.OpSysDel at 0x3d3c9d0>,
 "opsyslist": <pyfaf.actions.opsyslist.OpSysList at 0x3d3ca50>,
 "pull-components": <pyfaf.actions.pull_components.PullComponents at 0x3d3cf10>,
 "pull-releases": <pyfaf.actions.pull_releases.PullReleases at 0x3d3cd50>,
 "releaselist": <pyfaf.actions.releaselist.ReleaseList at 0x3d3cad0>,
 "repoadd": <pyfaf.actions.repoadd.RepoAdd at 0x3d3cf90>,
 "repoassign": <pyfaf.actions.repoassign.RepoAssign at 0x3d3cfd0>,
 "repodel": <pyfaf.actions.repodel.RepoDel at 0x3d42090>,
 "repoimport": <pyfaf.actions.repoimport.RepoImport at 0x3d42110>,
 "repoinfo": <pyfaf.actions.repoinfo.RepoInfo at 0x3d42190>,
 "repolist": <pyfaf.actions.repolist.RepoList at 0x3d42210>,
 "repomod": <pyfaf.actions.repomod.RepoMod at 0x3d42290>,
 "reposync": <pyfaf.actions.reposync.RepoSync at 0x3d42310>,
 "save-reports": <pyfaf.actions.save_reports.SaveReports at 0x3d3cdd0>,
 "shell": <pyfaf.actions.shell.Shell at 0x3d3cbd0>
}
```