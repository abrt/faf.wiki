# uReport
uReport (microreport) is a JSON object representing a problem: binary crash, kerneloops, SELinux AVC denial... The report is expected to be completely anonymous (see below). The object contains a numeric field `ureport_version`, which defines the expected contents. If the field is missing, the version is considered 0.

## uReport0 and former
First uReports were not versioned at all because of quick evolution. uReport0 is the codename for the last of these (no known client has ever sent `ureport_version = 0`). All former uReports will fail parsing. Although uReport0 is still supported (it can be turned into uReport1), it is obsolete and should not be used in client applications.

## uReport1
uReport1 format was designed for the needs of ABRT (at that moment processing C/C++ crashes, unhandled Python exceptions and kerneloopses). The background idea is that all the reports contain a stacktrace and some metadata about the environment (OS version, CPU architecture, kernel version...). Only supported fields are allowed. Some of them are mandatory, some are not. Any uReport containing excessive fields or missing mandatory fields will fail parsing.

### Supported fields
* `ureport_version` _(int)_ MUST be set to `1` in order to be parsed and processed by uReport1 workflow
* `type` _(string)_ either of `userspace` `python` `kerneloops`
* `reason` _(string)_ a short message describing what happend
* `uptime` _(int)_ uptime of the machine
* `component` _(string)_ affected component
* `executable` _(string)_ affected executable
* `architecture` _(string)_ CPU architecture
* `crash_thread` _(int)_ ID of the crash thread
* `kernel_taint_state` _(string)_ kernel tainted flags
* `proc_status` placeholder
* `proc_limits` placeholder
* `oops` _(string)_ the raw kerneloops as written into syslog
* `user_type` _(string)_ either of `root` `nologin` `local` `remote`
* `installed_package` _(obj)_ maps to appropriate RPM attributes
* * `name` _(string)_
* * `epoch` _(int)_
* * `version` _(string)_
* * `release` _(string)_
* * `architecture` _(string)_
* `running_package` _(obj)_ same as `installed_package`
* `related_packages` _(list)_ list of following objects:
* * `installed_package` _(obj)_ same as `installed_package` above
* * `running_package` _(obj)_ same as `installed_package` above
* `os` _(obj)_ operating system
* * `name` _(string)_
* * `version` _(string)_
* `reporter` _(obj)_ identification of the client application
* * `name` _(string)_
* * `version` _(string)_
* `core_backtrace` _(list)_ list of frames (following objects):
* * `thread` _(int)_ thread number
* * `frame` _(int)_ frame number
* * `path` _(string)_ associated file
* * `buildid` _(string)_ build-id of the file
* * `offset` _(int)_ offset within the file
* * `funcname` _(string)_ function name
* * `funchash` _(string)_ function hash
* `os_state` _(obj)_
* * `suspend` _(string)_ either `yes` or `no`
* * `boot` _(string)_ either `yes` or `no`
* * `login` _(string)_ either `yes` or `no` 
* * `logout` _(string)_ either `yes` or `no`
* * `shutdown` _(string)_ either `yes` or `no`
* `selinux` _(obj)_
* * `mode` _(string)_ either of `enforcing` `permissive` `disabled`
* * `context` _(string)_ the affected context
* * `policy_package` _(obj)_ same format as `installed_package`

Example:
```
{
      "ureport_version": 1,
      "type": "python",
      "reason": "TypeError",
      "uptime": 1,
      "component": "faf",
      "executable": "/usr/bin/faf-btserver-cgi",
      "installed_package": { "name": "faf",
                             "version": "0.4",
                             "release": "1.fc16",
                             "epoch": 0,
                             "architecture": "noarch" },
      "related_packages": [ { "installed_package": { "name": "python",
                                                     "version": "2.7.2",
                                                     "release": "4.fc16",
                                                     "epoch": 0,
                                                     "architecture": "x86_64" } } ],
      "os": { "name": "Fedora", "version": "16" },
      "architecture": "x86_64",
      "reporter": { "name": "abrt", "version": "2.0.7-2.fc16" },
      "crash_thread": 0,
      "core_backtrace": [
        { "thread": 0,
          "frame": 1,
          "buildid": "f76f656ab6e1b558fc78d0496f1960071565b0aa",
          "offset": 24,
          "path": "/usr/bin/faf-btserver-cgi",
          "funcname": "<module>" },
        { "thread": 0,
          "frame": 2,
          "buildid": "b07daccd370e885bf3d459984a4af09eb889360a",
          "offset": 190,
          "path": "/usr/lib64/python2.7/re.py",
          "funcname": "compile" },
        { "thread": 0,
          "frame": 3,
          "buildid": "b07daccd370e885bf3d459984a4af09eb889360a",
          "offset": 241,
          "path": "/usr/lib64/python2.7/re.py",
          "funcname": "_compile" }
      ],
      "user_type": "root",
      "selinux": { "mode": "permissive",
                   "context": "unconfined_u:unconfined_r:unconfined_t:s0",
                   "policy_package": { "name": "selinux-policy",
                                       "version": "3.10.0",
                                       "release": "2.fc16",
                                       "epoch": 0,
                                       "architecture": "noarch" } },
      "kernel_taint_state": "G    B      ",
    }
```

### Problems
* Although uReport1 was designed to be independent on the operating system, it is closely related to Fedora.
* New types of problems are appearing, uReport1 is not generic enough to handle differences (SELinux AVC denial does not contain stacktrace, kerneloops does not contain executable...)
* All reports are handled in the same way. This either results into special-casing in code (`if type != "python"` etc.) or into lower-quality results (clustering kerneloops and C/C++ with the same parameters does not work well).

## uReport2 (draft)
The format of uReport2 is derived from the new pluginable model of faf project. It only contains a common metadata and the identification of OS plugin and Problem plugin. Only the common part is parsed by a global parser. `os` and `packages` are handled by OS plugin, `problem` is handled by Problem plugin. All excessive fields are ignored.

### Supported fields
* `ureport_version` _(int)_ must be set to `2` in order to be parsed and processed by uReport2 workflow
* `problem` _(obj)_ problem, passed to Problem plugin
* * `type` _(string)_ must match to the `name` of any installed Problem plugin
* * anything else
* `os` _(obj)_ operating system - passed to OS plugin
* * `name` _(string)_ must match the `name` of any installed OS plugin
* * `version` _(string)_ must match to the version in storage
* * `arch` _(string)_ CPU architecture
* * anything else
* `packages` _(list)_ list of affected packages, the nature of "package" is defined by the OS plugin
* `reason` _(string)_ a short (human-readable) message describing what happend
* `reporter` _(obj)_ identification of the client application
* * `name` _(string)_
* * `version` _(string)_

Examples:
```
ureport = {
  "ureport_version": 2,

  "problem": {
    "type": "ccpp",               # problem plugin
    "core_stacktrace": [          # threads
      {
        "crash_thread": true,
        "frames": [
          {                       # frame (top frame = most recently called)
            "address": 4195358,
            "build_id": "fedcba",
            "build_id_offset": 12345,
            "function_name": "main",
            "fingerprint": "27fec48d69579748149aa1a5456ea2d906ff5744"
          }
        ]
      }
    ],
    "executable": "/bin/sleep",
    "signal": 11,                 # might be per-thread, need to investigate
    "user": {
      "root": false,
      "local": true
    }
  },

  "os": {
    "name": "fedora",               # OS plugin
    "version": "16",
    "arch": "x86_64",
    "selinux": {
      "mode": "enforcing",
      "policy": "3.11.1-81.fc18"
    }
  },

  "packages": [
    {
      "name": "kernel",
      "version": "3.7.9",
      "release": "205.fc18"
      "epoch": 0,
      "architecture": "x86_64"
    },
    {
      "name": "glibc",
      "version": "2.16",
      "release": "30.fc18"
      "epoch": 0,
      "architecture": "x86_64"
    }
  ],

  "reason": "Killed by SIGSEGV",

  "reporter": {
    "name": "ABRT",
    "version": "2.0.20"
  }
}
```

```
ureport = {
  "ureport_version": 2,

  "problem" = {
    "type": "eclipse",                 # problem plugin

    "plugin_name": "Testing plugin",
    "class_name": "TestingPlugin",
    "exception": "UnresponsivePluginException",

    "backtrace": {
       ...
     }
  },

  "os": {                             # OS plugin
    "name": "windows",
    "version": "7",
    "arch": "i386",
    "service_pack": 1,
    "antivirus": "nod32",
    "uptime": 249200
  },

  "packages": [
    {
      "name": "eclipse",
      "version": "juno"
    }
  ],

  "reason": "Plugin unresponsive for 60 seconds",

  "reporter": {
    "name": "Eclipse Problem Reporter",
    "version": "1.0.0"
  }
}
```

```
{
  "ureport_version": 2,

  "reason": "TypeError in /usr/bin/retrace-server-reposync:171",

  "problem": {
    "type": "python",
    "exception_name": "TypeError",
    "component": "retrace-server",
    "traceback": [
      {
        "file_name": "/usr/lib64/python2.7/logging/__init__.py",
        "file_line": 190,
        "is_module": false,
        "function_name": "_checkLevel",
        "line_contents": "raise TypeError(\\"Level not an integer or a valid string: %r\\" % level)"
      },
      {
        "file_name": "/usr/lib64/python2.7/logging/__init__.py",
        "file_line": 1116,
        "is_module": false,
        "function_name": "setLevel",
        "line_contents": "self.level = _checkLevel(level)"
      },
      {
        "file_name": "/usr/lib64/python2.7/logging/__init__.py",
        "file_line": 1530,
        "is_module": false,
        "function_name": "basicConfig",
        "line_contents": "root.setLevel(level)"
      },
      {
        "file_name": "/usr/bin/retrace-server-reposync",
        "file_line": 171,
        "is_module": true,
        "line_contents": "logging.basicConfig(level=logging.info)"
      }
    ],

    "user": {
      "root": false,
      "local": true
    }
  },

  "os": {
    "name": "Fedora",
    "version": "18",
    "architecture": "x86_64"
  },

  "packages": [
    {
      "name": "retrace-server",
      "epoch": 0,
      "version": "1.9",
      "release": "1.fc18"
    }
  ],

  "reporter": {
    "name": "satyr",
    "version": "0.3"
  }
}
```

## Anonymity
uReport MUST NOT contain any private data. uReports are considered public and may be accessed through the web UI or web API, forwarded to other instances or archived. Clients need to think about the data they are sending. These may contain passwords, credit card numbers, private keys etc.

Example:
Why not to include the message from python exception? Think about the following:
`ValueError: invalid literal for int() with base 10: 'my_secret_password'` uh oh!