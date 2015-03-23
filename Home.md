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
2. `mergesort-no-mb` : This is a classic mergesort benchmark using different implementations that are all based on raw arrays.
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
2. `mergesort-no-mb`. (results are in milliseconds)

    | Array Size    | Array[Int]  |  Array[Any] | Array with ClassTag  |
    | ------------- |-------------|-------------|----------------------|
    | 500'000       | 256.35      | 605.41      | 887.96	       |
    | 1'000'000     | 489.01      | 1313.53     | 1773.44              |
    | 3'000'000     | 2062.65     | 5835.73     | 5843.34              |

3. `mergesort-mb`. (results are in milliseconds)

    | Array Size    | Array[Int]  |  Array[Any] | Array with ClassTag  | MbArray  |
    | ------------- |-------------|-------------|----------------------| ---------|
    | 500'000       | 572.25      | 920.93      | 1109.38	       | 1064.15  |
    | 1'000'000     | 1116.72     | 1930.55     | 2329.23              | 1905.74  |
    | 3'000'000     | 3851.57     | 6743.70     | 7603.63              | 6054.90  |

4. `mergesort-comp-no-mb`. (results are in milliseconds)

    | Array Size    | Array[Int]  |  Array[Any] | Array with ClassTag  |
    | ------------- |-------------|-------------|----------------------|
    | 500'000       | 884.38      | 578.26      | 807.13	       |
    | 1'000'000     | 1426.33     | 1321.37     | 1672.21              |
    | 3'000'000     | 5098.76     | 4620.42     | 5342.82              |

5. `mergesort-comp-mb`. (results are in milliseconds)


    | Array Size    | Array[Int]  |  Array[Any] | Array with ClassTag  | MbArray  |
    | ------------- |-------------|-------------|----------------------| ---------|
    | 500'000       | 869.19      | 912.92      | 985.66	       | 901.53   |
    | 1'000'000     | 1984.67     | 1720.96     | 2180.09              | 1793.68  |
    | 3'000'000     | 6554.13     | 6090.91     | 6704.58              | 5764.01  |