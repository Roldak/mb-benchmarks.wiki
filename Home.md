## Running the Benchmarks

After having cloned the repository, move to its root and simply run `sbt` : 
```
/path/to/repository/>sbt
Java HotSpot(TM) Client VM warning: ignoring option MaxPermSize=256m; support was removed in 8.0
[info] Loading project definition from /path/to/repository/project
[info] Set current project to root (in build file:/path/to/repository/)
>
```

You can now choose which benchmark to run by typing the `project` command followed by the name of the benchmark, and then `run`.
For example, type the following commands in order to run the `mbarrays` benchmark : 
```
> project mbarrays
[info] Set current project to mbarrays (in build file:/path/to/repository/)
> run
```

## Description of the benchmarks

Here are the possible benchmarks that you can run : 

1. `mbarrays` : This benchmark tries to perform the maximum of read and write operations on both raw `Arrays` and `MbArrays`.
2. `mergesort-no-mb` : This is a classic mergesort benchmark using different implementation all based on raw arrays.
3. `mergesort-mb` : This is the same benchmark as above, except that it uses the `Miniboxing` plugin, and includes the implementation of mergesort using `MbArray`.
4. `mergesort-comp-no-mb` : Same mergesort as 2, except it uses a custom Comparator object instead of scala functions to abstract over the comparison operations.
5. `mergesort-comp-mb` : same as above, but uses `MbArray` with the `Miniboxing`plugin.

## Results on my machine

My machine's configuration : 

+ Intel Core i7-4500U (@ 2.95 GHz when running the benchmarks)
+ 8 GB of RAM
+ Windows 8 64bits

The following results are obtained by running the benchmarks with the above configuration.

1. `mbarrays`.
     * `Array` :  ~715 milliseconds per loop iteration
     * `MbArray` : ~1130 milliseconds per loop iteration