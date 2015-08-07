# Overview
Because of the way most programs work, slightly different _backtraces_ (function call paths) can lead to the same end result - a crash caused by the same bug. Naturally, it makes sense to identify these and group them together. The purpose of the `create-problems` action is just that - to create these groups called `Problem`s from backtraces associated with `Report`s.

# Data model
uReports sent by ABRT client to FAF contain backtraces from multiple threads, with the only one we're concerned here being the _crash thread_. A `Report` object should contain exactly one backtrace (`ReportBacktrace`) associated with a crash thread (`ReportBtThread` where `crashtread == True`).

The `Report` objects have a foreign key to a `Problem` object. This foreign key should point to the same `Problem` iff the underlying cause (the bug) of `Report`s is the same. Unfortunately this characteristic cannot be objectively verified, so we need to take a best-effort approach.
