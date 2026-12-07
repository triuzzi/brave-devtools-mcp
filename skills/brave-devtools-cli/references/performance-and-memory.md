# Performance & Memory Reference

Commands for recording and analyzing performance traces, capturing heap snapshots, and inspecting memory leaks.

## Performance

```bash
brave-devtools performance_analyze_insight 1 "NAVIGATION_0" "LCPBreakdown" # Get more details on a specific Performance Insight (pageId, insightSetId, insightName)
brave-devtools performance_start_trace 1 --reload true --autoStop false # Starts a performance trace recording (reload, autoStop)
brave-devtools performance_start_trace 1 --reload true --autoStop true --filePath "t.json.gz" # Start trace and save to a file
brave-devtools performance_stop_trace 1 # Stops the active performance trace
brave-devtools performance_stop_trace 1 --filePath "t.json.gz" # Stop trace and save to a file
```

## Memory

```bash
brave-devtools take_heapsnapshot 1 "./snap.heapsnapshot" # Capture a memory heap snapshot
```

### Memory Debugging

Offline heap snapshot inspection commands:

```bash
brave-devtools get_heapsnapshot_summary "./snap.heapsnapshot" # Get snapshot summary stats
brave-devtools compare_heapsnapshots "./base.heapsnapshot" "./target.heapsnapshot" # Compare two snapshots
brave-devtools get_heapsnapshot_details "./snap.heapsnapshot" # Snapshot statistics and per-class aggregates (with class IDs)
brave-devtools get_heapsnapshot_class_nodes "./snap.heapsnapshot" 18 # Inspect instances of a class (class ID from get_heapsnapshot_details)
brave-devtools get_heapsnapshot_dominators "./snap.heapsnapshot" 123 # Dominator tree for node
brave-devtools get_heapsnapshot_duplicate_strings "./snap.heapsnapshot" # Find duplicated strings
brave-devtools get_heapsnapshot_edges "./snap.heapsnapshot" 123 # Node edges/references
brave-devtools get_heapsnapshot_object_details "./snap.heapsnapshot" 123 # Object details by node ID
brave-devtools get_heapsnapshot_retainers "./snap.heapsnapshot" 123 # Retaining objects
brave-devtools get_heapsnapshot_retaining_paths "./snap.heapsnapshot" 123 # Shortest retaining paths
brave-devtools close_heapsnapshot "./snap.heapsnapshot" # Free memory from loaded snapshot
```
