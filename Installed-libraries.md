Compiler Explorer has a number of pre-installed libraries. They can be added by using the recently added library dropdown.

 You can also use them by manually adding the `-I<include_path>` compiler option where `<include_path>` is the *Include path* of the corresponding library found in the following table

**NOTE:** Trunk versions are updated nightly.

## C++ Libraries

|           Library name                           |  Version |               Include path                    |
|--------------------------------------------------|----------|-----------------------------------------------|
|[Abseil](http://www.abseil.io)                    |  trunk   |`/opt/compiler-explorer/libs/abseil`           |
|[Boost](http://www.boost.org/)                    |  1.65    |`/opt/compiler-explorer/libs/boost_1_65_0`     |
|[Boost](http://www.boost.org/)                    |  1.64    |`/opt/compiler-explorer/libs/boost_1_64_0`     |
|[Brigand](https://github.com/edouarda/brigand)    |  trunk   |`opt/compiler-explorer/libs/brigand/trunk/include`|
|[Brigand](https://github.com/edouarda/brigand)    |  1.3.0   |`/opt/compiler-explorer/libs/brigand/1.3.0/include`|
|[CCTZ](https://github.com/google/cctz)            |  trunk   |`/opt/compiler-explorer/libs/cctz/include`     |
|[cmcstl2](https://github.com/CaseyCarter/cmcstl2) |  trunk   |`/opt/compiler-explorer/libs/cmcstl2/include`  |
|[ctre](https://github.com/hanickadot/compile-time-regular-expressions)| trunk   |`/opt/compiler-explorer/libs/ctre/include` |
|[dlib](http://dlib.net/)                          |  trunk   |`/opt/compiler-explorer/libs/dlib/trunk`       |
|[dlib](http://dlib.net/)                          |  19.7    |`/opt/compiler-explorer/libs/dlib/v19.7`       |
|[Eigen](http://eigen.tuxfamily.org/)              |  trunk   |`/opt/compiler-explorer/libs/eigen/vtrunk`     |
|[Eigen](http://eigen.tuxfamily.org/)              |  3.3.4   |`/opt/compiler-explorer/libs/eigen/v3.3.4`     |
|[Google Benchmark](https://github.com/google/benchmark)|trunk|`/opt/compiler-explorer/libs/google-benchmark/trunk/include`|
|[Google Benchmark](https://github.com/google/benchmark)|1.2.0|`/opt/compiler-explorer/libs/google-benchmark/v1.2.0/include`|
|[GSL](https://github.com/Microsoft/GSL)           |  trunk   |`/opt/compiler-explorer/libs/GSL/include`      |
|[gsl-lite](https://github.com/martinmoene/gsl-lite)| trunk   |`/opt/compiler-explorer/libs/gsl-lite/include` |
|[ranges-v3](https://ericniebler.github.io/range-v3/index.html)| trunk   |`/opt/compiler-explorer/libs/rangesv3/trunk/include` |
|[ranges-v3](https://ericniebler.github.io/range-v3/index.html)| 0.3.0   |`/opt/compiler-explorer/libs/rangesv3/0.3.0/include` |
|[Kvasir::mpl](https://github.com/kvasir-io/mpl)   |  trunk   |`/opt/compiler-explorer/libs/kvasir/mpl/trunk/src`|
|[xtensor](http://xtensor.readthedocs.io)          |  trunk   |`/opt/compiler-explorer/libs/xtensor/include`  |
|[xsimd](http://xsimd.readthedocs.io)              |  trunk   |`/opt/compiler-explorer/libs/xsimd/include`    |
|[xtl](http://xtl.readthedocs.io)                  |  trunk   |`/opt/compiler-explorer/libs/xtl/include`      |



## D Libraries

|           Library name                           |  Version |               Include path                    |
|--------------------------------------------------|----------|-----------------------------------------------|
|[mir-algorithm](http://docs.algorithm.dlang.io/latest/index.html)|trunk|`/opt/compiler-explorer/libs/d/mir-algorithm-trunk/source`|
|[mir-algorithm](http://docs.algorithm.dlang.io/latest/index.html)|0.6.21|`/opt/compiler-explorer/libs/d/mir-algorithm-v0.6.21/source`|
|[mir-algorithm](http://docs.algorithm.dlang.io/latest/index.html)|0.6.13|`/opt/compiler-explorer/libs/d/mir-algorithm-v0.6.13/source`|
|[mir-algorithm](http://docs.algorithm.dlang.io/latest/index.html)|0.5.17|`/opt/compiler-explorer/libs/d/mir-algorithm-v0.5.17/source`|
|[mir-glas](http://docs.glas.dlang.io/latest/index.html)|trunk|`/opt/compiler-explorer/libs/d/mir-glas-trunk/source`|
|[mir-glas](http://docs.glas.dlang.io/latest/index.html)|0.2.3|`/opt/compiler-explorer/libs/d/mir-glas-v0.2.3/source`|
|[mir-glas](http://docs.glas.dlang.io/latest/index.html)|0.1.5|`/opt/compiler-explorer/libs/d/mir-glas-v0.1.5/source`|

**CE _C++_ Pro tip** : You can `#include` a Github permalink to a header file. (WARNING, transitive inclusion is not yet supported. For more information see [this discussion](https://github.com/mattgodbolt/compiler-explorer/issues/421#issuecomment-302671037))