[Ticket link](https://issues.apache.org/jira/browse/CASSANDRA-8844)

**Use cases:**

1. 1-way at-least-once data replication to external consumer

2. Batch export in real-time

**Requirements / SLA:**

1. Consistency: replication factor of CDC data == replication factor of query

2. User Interface / Configurability / Flexibility:

    1. CDC write fail raises an exception that informs client of CDC failure

    2. Most granular configuration scope possible for enable/disable, interface via DDL

    3. Per DC configuration

    4. Easy reconstitution of C* data from CDC data should be as simple as possible

3. Performance:

    5. Latency/correctness: 2 major use-cases (configurable cutoff point of when we replicate):

        1. **On-Disk / fsync:** Sub 100ms on data availability to clients **from time of fsync**. Provides 100% reliability between C* and downstream consumer (barring disk failure, etc)

        2. **In-Memory / Memtable:** Sub 100ms on data availability to clients, **from time of write to memtable**, potential for CDC-data to be written that never makes it to fsync on disk

    6. Note: Users can combine BatchCommitLogService with the Strong correctness model to get low-latency, disk-backed mutations replicated to CDC consumers. Overhead will be higher and throughput lower due to cost of repeated frequent fsync.

**General Design Goals:**

1. Minimize impact on performance of C* cluster

2. Minimize complexity of implementation within scope of C* code-base

3. Favor correctness over performance of consumption sub-system / pressure downstream

4. Determine and track data that has changed, per table

5. CQL as ingestion, replicate CL semantics and RF guarantees

6. Deliver-at-least-once semi-real-time feeds of changes

7. Eliminate user need to do dual writes to another system

8. Batch export: real-time, minimum coding overhead

**Current design (2016-1-7):**

* General:

    * Primary drivers: Minimal complexity impact, minimal performance impact on C	*. Keep resource usage / heap pressure for CDC out of C* scope if possible. Bolt-on separate consumer to isolate processing / streaming cost from the main system. Sacrifice CPU-cycles for less memory pressure.

    * CDC is enabled/disabled on a per-DC, per-Keyspace basis

    * We write 2 separate CommitLog paths, 1 for CDC-enabled keyspace mutations, 1 for non

    * Consumers are expected to delete CommitLogSegments once a) C* marks them as flushed in the file header and moves them to the user-configurable cdc overflow directory, and b) they’ve consumed all the data in the file

* Details:

    * Use physical CommitLog file as CDC Log

    * 2 separate CommitLogSegment managers / CommitLogSegment chains, 1 CDC 1 non

    * Consumer is expected to actively tail CDC commitlog as it’s written, decompressing and consuming data

    * Consumer is responsible for deletion of CDC-enabled CommitLogSegment after move to overflow directory (final atomic indication of C* "done-ness")

    * When C* flushes all cfDirty from a CLSegment, if CDC-enabled, don’t delete/recycle the segment and instead move it to user-configurable data-directory. Update flag at start of file to indicate C* has flushed data from this CL and no longer needs it

    * .yaml configurable limit of on-disk space allowed to be take up by cdc directory. If at or above limit, follow cdc_failure_policy from .yaml for CDC-enabled mutations (exception, warn)

    * Per-node .yaml configuration on CDC policy when at limit

    * Modifications to startup to replay mutations from both regular and CDC-enabled commit logs.

        * Skip replaying logs from any file marked as flushed by C* (edge-case: file move from cdc_commitlog to cdc_overflow fails)

    * Modifications to CommitLog folder structure to expect 3 folders:

        * commitlog

        * cdc_commitlog

        * cdc_overflow

    * Mutation-based repair for CDC-enabled CF. This will generate CDC log data on replicas for repaired data. See Limitations for details.

    * Write a separate file in cdc_overflow directory for each CDC-enabled CommitLogSegment where we record the current fsync’ed offset from the CLS. Consumer can choose:

        * a) **(Lower latency option)**: To tail the primary CDC and get all data, regardless of whether it’s fsynced (kernel buffer will feed up non-fsynced data from people tailing file)

        * b) **(100% correctness option):** To read the offset specified in the corresponding cdc_overflow file(name/format TBD) and only parse data from the primary CDC-log that’s been fsynced

* Primary Challenge leading to this design choice:

    * No technical way to fsync 2 separate files atomically, so having a separate CDC-log from the CommitLog leads to unavoidable edge-cases where we could have data in C* w/out corresponding CDC logs or vice-versa. If a CL fsync succeeded and a CDC fsync failed, we’d have an unrecoverable disjoint or vice-versa. Could have "best-effort" “bounce the node and hope replay gets you your data”, but that’s a weak contract and unacceptable. Using the actual CL file as CDC log gives us “dual-purpose, single fsync” semantics.

* Limitations:

    * CDC is enabled/disabled on a per-Keyspace basis

        * Due to limitations with PartitionUpdate grouping within Mutations

    * Repair will not capture interim mutations except for in the form of a final snapshot. The implications of augmenting the code in C* to allow for CommitLog -> remote node reconciliation are far outside the bounds of acceptable complexity and performance to do this correctly. An edge-case that illustrates risk: if a series of writes are performed at CL.ONE, don’t make it to replicas, a repair is performed, and then the original node where the writes were originally performed goes down **_before a CDC consumer can consume them or hints are replayed_**, the interim mutations will be lost. Much like the consequences on eventual consistency of CL.ONE on a write (you run a larger risk of losing data), the same applies to CDC. The guarantee we offer w/this design is: any node that succeeds fsync for a CDC-enabled write will have the interim mutations for CDC-enabled CF’s.  Our recommendation is to use a consistency level commensurate with the criticality of capturing interim mutation state on things or consider a different data model that doesn’t update / overlap existing data. This ultimately means that CDC-enabled data has a slightly different eventual consistency semantic than regular data in Cassandra.

        * Mitigating factors:

            * if other replicas come back up during hints window, they’ll get the mutations

            * if CDC consumer pulls CDC data from the CL.ONE that had the writes succeed before repair, end clients will get the mutations

    * Any written CDC daemons will be dependent on the Mutation format as serialized in the CommitLog. Changes to this format would necessitate changes in client applications written to consume CDC data.

**(OLD DATA)**

**TL;DR grid of options and impact (rankings open for debate as of 2015/09/10)**

<table>
  <tr>
    <td>#</td>
    <td>Type</td>
    <td>C* Impl Complexity</td>
    <td>User Impl Complexity</td>
    <td>GC pressure</td>
    <td>Write Perf Impact</td>
    <td>"Feature Set"</td>
  </tr>
  <tr>
    <td>1</td>
    <td>No buffering, push via socket</td>
    <td>Mid</td>
    <td>High</td>
    <td>Low</td>
    <td>High</td>
    <td>Mid</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Same as above w/”listener” queries</td>
    <td>High</td>
    <td>High</td>
    <td>Low</td>
    <td>High</td>
    <td>High</td>
  </tr>
  <tr>
    <td>3</td>
    <td>In-memory buffer, polled via socket</td>
    <td>Mid</td>
    <td>Very High (have to connect to all replicas)</td>
    <td>High</td>
    <td>Very Low</td>
    <td>Mid</td>
  </tr>
  <tr>
    <td>4</td>
    <td>CQL Table, clients poll via CQL client and delete from table / TTL data.</td>
    <td>Low</td>
    <td>Low</td>
    <td>High</td>
    <td>High</td>
    <td>High</td>
  </tr>
  <tr>
    <td>5</td>
    <td>CQL Table, pushed via modified NP listener</td>
    <td>Mid</td>
    <td>Mid</td>
    <td>High</td>
    <td>High</td>
    <td>High</td>
  </tr>
  <tr>
    <td>6</td>
    <td>Flat file written by C*, tailed/ pushed/maintained via custom Daemon</td>
    <td>Mid</td>
    <td>Very High (w/out reference impl, Mid with)</td>
    <td>Very Low</td>
    <td>Very Low</td>
    <td>Low</td>
  </tr>
  <tr>
    <td>7</td>
    <td>Flat file, in-mem buffering, push via socket to dest ip:port over NP</td>
    <td>High</td>
    <td>Low</td>
    <td>Low (putting existing Mutation in CLQ)</td>
    <td>Low</td>
    <td>High</td>
  </tr>
  <tr>
    <td>8</td>
    <td>Write Role into CL, leave segments on-disk when memtable flush, consumer cleans up. Track size via counter, block CDC writes at on-disk limit</td>
    <td>Mid</td>
    <td>Mid w/ref impl</td>
    <td>Very Low</td>
    <td>Very Low</td>
    <td>Low</td>
  </tr>
</table>


**Design Options:**

**[1: No queueing, pushed via socket]**

**Pros:**

1. Low memory usage

2. Most immediate option

3. No polling required

**Cons:**

1. Need ack on wire from clients to for CDC CL guarantee == very slow

2. Need to serialize into wire format to send to client on critical path

    1. Could use modified CL serialized data + decorations?

3. SPOF if receiver goes down

4. No history

**[2: No queueing, pushed via socket, listener queries]**

**Pros:**

1. See above

2. Support for multiple clients and subset of CF w/WHERE conditionals

**Cons:**

1. Most complex initial implementation - risk to delivery and functionality

2. No history

**[3: In-memory buffer, pulled via socket]**

**Pros:**

1. Fast on write - push mutations in, let another thread serialize for wire when polled

**Cons:**

1. Either added heap pressure or added off-heap complexity in C* code

2. Client complexity - token aware? Connecting to all nodes in cluster? Doesn’t scale

3. No persisted history

**[4: Store in CQL table, pulled via standard CQL clients]**

**Pros:**

1. Simplest logical C* implementation

2. Get consistency for "free" (complexity, not perf)

3. Possible to auto-generate schema from CDC request?

4. Easiest client impl - periodic polling via CQL connection > ts comparison

5. Persisted history

**Cons:**

1. Slow to write - process extra mutations, trips through SP to other nodes

2. Slow to read - scatter-gather if hashing ts as PK on _CDC table, so slow to get data to client and extra load on the cluster

**[5: Store in CQL table, pushed / streamed via NativeProtocol]**

**Pros:**

1. All of above except "simplest" (still pretty simple)

2. More immediate data availability than client polling approach

**Cons:**

1. Slow to write - process extra mutations, trips through SP to other nodes

2. Slow to read - scatter-gather if hashing ts as PK on _CDC table, so slow to get data to client and extra load on the cluster

3. C* complexity

**[6: Store in flat file, pulled via custom Daemon]**

**Pros:**

1. Low performance impact - serialize and write to file. Low CPU cost, low memory cost.

2. Simple C* impl

**Cons:**

1. Very little functionality; writing CDC data to a log file w/out providing a way for clients to consume it feels more like us exposing history of data mutation w/out giving clients a way to get it. Could provide a simple reference daemon?

2. Clients have to implement daemons and get them out to all machines - could be a burden on large clusters (compared to connecting to nodes via socket or CQL queries)

3. How to monitor the custom daemons pushed out there that tail the files? If one stops working on a node, the CF starts throwing UE on that node

**[7: Write to file, queue for outbound, pushed via socket]**

**Pros:**

1. Fast data to client

2. CL guarantee based on file write, not network ack

3. Simple client impl and config (Write a listener, put target ip:port in yaml)

4. No polling required

5. History handling possible on subsequent tickets

6. Replay via request on subsequent tickets?

**Cons:**

1. Memory usage (tunable and transient, so not huge impact)

2. Disk space usage considerations

3. Perf of serializing to 2nd file and extra GC pressure

4. C* impl complexity


