**Map benchmarks**

Everybody have different goals when benching against others. 

This one is no exception: the aim was to test speed consistency against different kinds of inputs, rather than peak performance on favorable conditions. (which is Random keys for hash-based containers)
Object benchmark tried to stress on that, by trying to simulate a _heavy_ cost for ````equals()/hashCode()````, so tend to favor the implementations where the number of calls for ```` put()/get()/containsKey()```` are minimal.  


Benchmarks are perfomed against [Koloboke 0.6.7](https://github.com/OpenHFT/Koloboke), [Fastutil 7+](http://fastutil.di.unimi.it/), [GS collections 6.2](https://github.com/goldmansachs/gs-collections):

[Gist is here.] (https://gist.github.com/vsonnier/518e438b5ee2d7c7ec95)

