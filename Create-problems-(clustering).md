# Overview
Because of the way most programs work, slightly different _backtraces_ (function call paths) can lead to the same end result - a crash caused by the same bug. Naturally, it makes sense to identify these and group them together. The purpose of the `create-problems` action is just that - to create these groups called `Problem`s from backtraces associated with `Report`s.

# Data model
[uReports](https://github.com/abrt/faf/wiki/uReport) sent by ABRT client to FAF contain backtraces from multiple threads, with the only one we're concerned here being the _crash thread_. A `Report` object should contain exactly one backtrace (`ReportBacktrace`) associated with a crash thread (`ReportBtThread` where `crashtread == True`).
Futher, `ReportBacktrace`s have multiple `ReportBtFrame`s which constitute the backtrace itself. The frames are ordered by `ReportBtFrame.order`.

The `Report` objects have a foreign key to a `Problem` object. This foreign key should point to the same `Problem` iff the underlying cause (the bug) of `Report`s is the same. Unfortunately this characteristic cannot be objectively verified, so we need to take a best-effort approach (dendrogram clusters with backtrace edit distance metric).

# Implementation
The core of the clustering is implemented in the [satyr](https://github.com/abrt/satyr) library. The `create-problems` actions goes through the following steps:

1. Load backtraces of the specified problem type (core, kerneloops etc.) from the database.
1. Convert the backtraces to satyr backtraces.
1. Quickly create buckets of at most 2000 backtraces.
1. Call satyr clustering routines on each bucket separately.
1. Retrieve the resulting clusters.
1. Save clusters to the database, keeping the changes to a minimum.

## Bucketing
Note: The terminology in `create-problems.py` is a little confusing. Buckets are called clusters and backtraces threads.
## Clustering
## Saving to the DB