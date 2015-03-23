## Running the Benchmarks

After having cloned the repository, move to its root and simply run `sbt` : 
```
/path/to/repository/>sbt
Java HotSpot(TM) Client VM warning: ignoring option MaxPermSize=256m; support was removed in 8.0
[info] Loading project definition from /path/to/repository/project
[info] Set current project to root (in build file:/path/to/repository/)
>
```

you can now choose which benchmark to run by typing the `project` command followed by the name of the benchmark, and then `run`.
For example, type the following commands in order to run the `mbarrays` benchmark : 
```
> project mbarrays
[info] Set current project to mbarrays (in build file:/path/to/repository/)
> run
```

## Description of the benchmarks

Here are the possible benchmarks that you can run : 

1. `mbarrays` : This benchmarks tries to perform the maximum of read and write operations on both raw `Arrays` and `MbArrays`.

## Results on my machine

My machine's configuration : 

+ Intel Core i7-4500U (@ 2.95 GHz when running the benchmarks)
+ 8 GB of RAM
+ Windows 8 64bits

Following are the results that I obtained running the benchmarks with the above configuration.

1. `mbarrays`.
     * `Array` :  ~715 milliseconds per loop iteration
     * `MbArray` : ~1130 milliseconds per loop iteration