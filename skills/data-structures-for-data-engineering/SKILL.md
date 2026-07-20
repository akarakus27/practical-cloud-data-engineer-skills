---
name: data-structures-for-data-engineering
description: Use this skill when choosing or reviewing the data structures and physical storage layout behind a pipeline - columnar vs row storage, partitioning and clustering keys, hash vs sort-merge joins, bloom filters, hash maps for in-memory lookups/dedup, heaps for top-N, tries/inverted indexes for search, and nested/repeated vs flat schemas. This is data structures applied to data engineering and BigQuery, not abstract CS exercises.
---

# Data Structures for Data Engineering

## Purpose

This skill helps Claude Code pick the right data structure and physical layout for a data-engineering problem. In data engineering the "data structure" decision usually shows up as a storage layout (columnar, partitioned, clustered), a join strategy, or an in-memory structure in a Python/Dataflow step. The right choice is the one that matches the access pattern and data volume - not the most clever structure available.

## Decision Areas

- **Columnar vs row storage**: Analytical scans over few columns favor columnar (BigQuery, Parquet). Point lookups and full-row writes favor row stores.
- **Partitioning**: Choose a partition key that matches the dominant filter (usually a date/timestamp). Partitioning prunes scanned data; the wrong key prunes nothing.
- **Clustering / sort keys**: Cluster on the columns most used in filters and joins after partitioning. Clustering co-locates similar values so scans and joins read less.
- **Join strategy**: Hash join for unsorted equality joins on large unsorted inputs; sort-merge when inputs are already sorted or too large to hash in memory; broadcast/map-side join when one side is small.
- **Hash map / set**: In-memory dedup, lookups, and group-by keys in Python/Dataflow. O(1) average lookup; watch memory when the key space is large.
- **Bloom filter**: Probabilistic membership test to skip work (e.g. "have I seen this id?") when a false positive is acceptable and memory is tight.
- **Heap / priority queue**: Top-N or k-largest without sorting the whole set - O(n log k) instead of O(n log n).
- **Trie / inverted index**: Prefix search and full-text lookup; the structure behind search and autocomplete features.
- **Nested / repeated fields**: BigQuery `STRUCT`/`ARRAY` to model one-to-many without a join, when the child is always queried with the parent.

## Choosing Guidance

**Pick partitioning + clustering first** - in BigQuery this is the highest-leverage structural decision and it directly controls cost. Confirm the dominant query filter before choosing keys.

**Pick a hash structure for in-memory dedup/lookup** when the working set fits in worker memory; switch to a bloom filter or an external sorted-merge approach when it does not.

**Pick nested/repeated over a join** when the child rows are small, bounded, and always read with the parent; pick a separate table + join when the child is large or queried independently.

**Let the engine choose the join** unless profiling shows a specific join is the bottleneck - then influence it via data size, sorting, or broadcast hints.

## Review Checklist

- **Access pattern match**: Does the storage layout match how the data is actually queried (filters, joins, aggregations)?
- **Partition key**: Does the partition column match the dominant filter, and does it avoid tiny or skewed partitions?
- **Clustering value**: Are clustering columns actually used in filters/joins, or is clustering decorative?
- **Memory bound**: Does any in-memory structure (hash map, dict, set) risk OOM at projected volume?
- **Join inputs**: Is one side small enough to broadcast? Are large sides sorted to enable merge?
- **Nesting tradeoff**: Does a nested schema avoid a costly join, or does it just make the data hard to filter?
- **Cardinality**: Is the key cardinality known? High-cardinality clustering and grouping behave very differently from low.

## Output Format

- **Access pattern**: How the data is read and written (scan, lookup, join, top-N, dedup).
- **Recommended structure/layout**: A specific choice - e.g. partition by `event_date`, cluster by `customer_id`; or hash-set dedup in the worker.
- **Why this fits**: The volume and access-pattern reasons it beats alternatives.
- **Tradeoffs**: What the choice costs (memory, write amplification, harder filtering).
- **Minimal implementation path**: The smallest layout change that improves the dominant query or job.

## Things to Avoid

- Partitioning on a column the queries do not filter on - it adds management overhead and prunes nothing.
- Clustering on high-cardinality columns that are never filtered - pure overhead.
- Loading an entire large table into a Python dict for a lookup that could be a join in the warehouse.
- Over-nesting schemas so common filters require `UNNEST` gymnastics.
- Choosing an exotic structure (trie, bloom filter) when a plain partitioned scan already meets the requirement.
- Ignoring data skew - one hot key can make an otherwise sound hash join or partition scheme collapse.
