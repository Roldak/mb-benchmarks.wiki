## Running the Benchmarks

After having cloned the repository, move to its root and run the following commands : 
```
/path/to/repository/>sbt
Java HotSpot(TM) Client VM warning: ignoring option MaxPermSize=256m; support was removed in 8.0
[info] Loading project definition from /path/to/repository/project
[info] Set current project to root (in build file:/path/to/repository/)
>
```

you can now choose with benchmark to run by typing `project` followed by the name of the benchmark, then `run`.
For example, type the following commands in order to run the `MbArrays` benchmark : 
```
> project mbarrays
[info] Set current project to mbarrays (in build file:/path/to/repository/)
> run
```

## Description of the benchmarks

Here are the possible benchmarks that you can run : 

1. `mbarrays` : This benchmarks tries to perform the maximum of read and write operations on both raw `Arrays` and `MbArrays`.