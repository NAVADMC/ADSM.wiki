The first set of benchmarks were run in late August 2014 to provide a baseline for future work on speeding up the code.

The run time per iteration (“user” time as reported by the ```time``` command) was recorded on 2.4GHz Intel Xeon machines.  Because the simulation is stochastic, a distribution of run times is shown.

The first benchmark plot compares the program before and after adding code to write to the UnitStats table and to put the database in WAL mode.

<img src="http://navadmc.github.io/SpreadModel/images/benchmarking_unitstats_wal.png" width="100%">