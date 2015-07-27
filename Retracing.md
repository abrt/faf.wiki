Retracing is the process of determining unknown function names and associated source file name and line number to each stack frame. The process differs for every problem type (coredump requires the appropriate binaries and debuginfos, kerneloops requires the unstripped kernel modules, python does not require anything as it already outputs all the information within the stacktrace, ...), therefore it is managed by the problem plugin.

FAF's generic retracing algorithm consists of 3 steps:<br />

1. Get the symbols that need retracing - `get_ssources_for_retrace` method
1. Find the associated packages (debuginfos, binaries, sources) - `find_packages_for_ssource` method
1. Execute the retrace when everything is ready - `retrace` method

The retrace process itself is controlled by a single action `retrace`.

## Remote symbol transfer

Retraced symbols can be transferred between FAF instances. If one instance (slave) is unable to (or doesn't want to) have debuginfos, it can get retraced symbols from the one that is (master). In its basic mode, only the symbols fully retraced on the master instance are transferred. In advanced mode, a password is shared between the instances and the slave instance can even add its own symbols for retracing on the master instance like this:

1. Slave requests a symbol from the master.
1. Symbol is not found on the master. Master saves the symbol to to mock backtrace.
1. Symbol is retraced on the master in regular retracing.
1. Next time the symbol is requested by the slave, master successfully returns it.

See https://github.com/abrt/faf/pull/387 for details.