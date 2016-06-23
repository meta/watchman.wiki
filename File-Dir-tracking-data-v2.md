# Revising how we track files and dirs internally

As our uses of watchman have evolved, and the size of our repos has increased (and is projected to increase), there are some limitations that we are starting to feel:

1. Our internal data structures require an exclusive lock to access
2. Moderately abusive watchman clients can accidentally deny service to other clients by querying too frequently
3. The amount of memory used to track repos is a function of the size of the repo

In the future we want to support out-sourcing some of the watchman file operations to an external source of truth.  For example, rather than querying the filesystem there may be some other service available that can provide the equivalent information.  In some cases we may wish to defer fetching data until it becomes visible in a client query.

This document has some thoughts on how we might make changes to accommodate these points.

## Current state of the world

Watchman maintains an in-memory view of each filesystem root.  This consists of:

* `map<dirname, dirinfo>`
* Each `dirinfo` holds a `map<filename, fileinfo>`
* Each `fileinfo` holds a subset of the `struct stat` information for a file
* There is a recency index linking through the `fileinfo`'s such that we can walk from the most recently modified end towards the eldest end
* There is a suffix index linking through the `fileinfo`'s such that for a given (case insensitive) filename suffix, we can walk through the list of files with the same filename suffix

Queries over the data obtain a lock and then walk over one or more of the indices and match fields against the data in the `fileinfo`.

Each observed filesystem event increments a `tick` counter that is used to mark that logical point in time.  The recency index is therefore ordered such that the most recent end always has the largest `tick` value.  Moving backwards through this index, the `tick` value of a prior node is always `<=` to that of the current node.

### Queries

Queries are (optionally, but typically) synchronized with the filesystem view; by generating a change to a *cookie* file and waiting for its notifications to arrive through the kernel notification interface, we know that our view of the filesystem data is current up to the point of time where we start to query.

A client will typically generate a change cookie, wait for it to appear and then obtain a lock over the state before executing.

Waiting for the cookie and the lock can take a non-trivial time if the filesystem is actively being mutated or there are many clients.

## Snapshots

One path forwards is to restructure how we track this data such that the state of the world at a given `tick` can be referenced by a `snapshot` object:

* The `fileinfo` data can be journaled to a database (sqlite is an obvious candidate) that is stored in the `STATEDIR`; each watched root will have its own journal.
* Each time we observe a file change, we write the record for that file to the journal along with its `tick`
* A given generation of `fileinfo` is uniquely identified by its fileid (which implies its filename - the intent is to literally store a mapping of filename <-> id for this) and its tick value
* There may be multiple entries in the journal; one for each observed `tick` that is *live* and reachable by a snapshot
* Unreachable entries will be pruned when the associated snapshot(s) are no longer live

In addition to this stored data we can maintain an in-memory recency index; but this can be reduced to an ordered list of `(fileid, tick)` rather than `(fileinfo)` which should dramatically reduce the amount of memory that we need just to keep track of when files change.

The data in the journal can be loaded via a cache so that we won't need to run an explicit query to the storage layer each time we need to lookup the data for a file.

When we need to execute a query over the journal, we can create a snapshot for the current `tick` value.
The snapshot will include an immutable copy of the recency index.  The cost of creating the snapshot would be largely a function of making a copy of the index, but once created, since the data model is write-or-delete-not-modify, there should be no need to obtain an exclusive lock to yield the results for a given query.  We just need to make sure that we never delete a record that may be referenced by a live snapshot.

### Recording changes

As we observe changes, we'll need to log the new view of the `fileinfo` for a given file.  This can be achieved by simply writing out a `fileinfo` record with the new `tick` value.  By definition this operation will be a create operation for that row as no other actor can generate different data for the file at the present tick value.

For efficiency we will likely want to write through a cache to the storage layer; there is a good chance that recently changed files will be accessed in a subsequent query, either via a subscription or via a `since`-based query from tools such as the mercurial *fsmonitor* extension.

After journalling the file data, we will need to update the relevant indices

### All files index

This is logically a `set<fileid>`.  When we observe a new file or prune out a dead file we will update this set.
We will use copy-on-write for this; that makes this very cheap to snapshot--basically just an addref operation.

### Recency Index

Logically we want the recency index to be a set of `(fileid, tick)` ordered by decreasing values of `tick`.  We have some slight tension here: we want this to be cheap to update and cheap to copy.  We want to bias towards cheap to update so that we can make forward progress on consuming incoming changes with low latency.  That makes it less appealing to do copy-on-write.

With that in mind, the master copy of the index could be structured similarly to our current implementation:

```
struct recency_index_entry {
  struct recency_index_entry *next, *prev,
  fileid_t file_id;
  tick_t tick;
};
```

We will also want to maintain a `map<fileid, recency_index_entry>` to assist in updating the recency index.  Its tempting to use this as the physical backing for the all-files-index above but that would mean doing "something special" to manage the lifetime of the `recency_index_entry` structs.  I'm leaning towards just having a separate set for the all files index so that simple copy-on-write can be used for the all-files index.

So how do we copy the recency index?  The simplest approach of just copying the values into an array is an `O(number-of-observed-files)` operation and won't work very well for large repos.

TODO: figure this out
 

### Suffix Index

We want to maintain `map<suffix, set<fileid>>` to effectively locate all the files with a given filename suffix.
This map is a good candidate for copy-on-write.

### Path index

For the `path` generator we want to be able to walk portions of the directory structure.  This index is logically a `map<directory-file-id, set<fileid>>` where `directory-file-id` is just the id that corresponds to the directory name.  The set value in the map is the list of files/dirs that are directly contained within that directory.

This is also a good candiate for copy-on-write.

### fileinfo cache

We will maintain a bounded MRU cache of fileinfo objects; the cache will be keyed by `(fileid, tick)`.  A cache miss just means that the client will need to request the data from the journal.

### Executing a query

Once a client has a snapshot handle it can run an arbitrary number of queries largely uncontested by other clients.

Here's how the various generators translate to this model:

* `since` generator just walks the snapshot of the recency index from the most recent end
* `suffix` generator walks the snapshot copy of the suffix index mentioned above, and then walks the recency index to yield the set of `(fileid, tick)`
* `path` generator 