Compiler Explorer has a number of pre-installed libraries. They can be added by using the recently added library dropdown.

 You can also use them by manually adding the `-I<include_path>` compiler option where `<include_path>` is the *Include path* of the corresponding library found in the following table

**NOTE:** Trunk versions are updated nightly.

## C++ Libraries

|Abseil|[abseil.io](https://www.abseil.io)|
|-|-|
|trunk|`/opt/compiler-explorer/libs/abseil`|           

|Boost|[boost.org](https://www.boost.org)|
|-|-|
|1.65|`/opt/compiler-explorer/libs/boost_1_65_0`|   
|1.64|`/opt/compiler-explorer/libs/boost_1_64_0`|

|Brigand|[github.com/edouarda/brigand](https://github.com/edouarda/brigand)|
|-|-|
|trunk|`/opt/compiler-explorer/libs/brigand/trunk/include`|   
|1.3.0|`/opt/compiler-explorer/libs/brigand/1.3.0/include`|

|CCTZ|[github.com/google/cctz](https://github.com/google/cctz)|
|-|-|
|trunk|`/opt/compiler-explorer/libs/cctz/include`|   

|cmcstl2|[github.com/CaseyCarter/cmcstl2](https://github.com/CaseyCarter/cmcstl2)|
|-|-|
|trunk|`/opt/compiler-explorer/libs/cmcstl2/include`|   

|ctre|[github.com/hanickadot/compile-time-regular-expressions](https://github.com/hanickadot/compile-time-regular-expressions)|
|-|-|
|trunk|`/opt/compiler-explorer/libs/ctre/include`|

|dlib|[dlib.net](http://dlib.net)|
|-|-|
|trunk|`/opt/compiler-explorer/libs/dlib/trunk`|   
|19.7|`/opt/compiler-explorer/libs/dlib/v19.7`|

|Eigen|[eigen.tuxfamily.org](https://eigen.tuxfamily.org)|
|-|-|
|trunk|`/opt/compiler-explorer/libs/eigen/vtrunk`|   
|3.3.4|`/opt/compiler-explorer/libs/eigen/v3.3.4`|

|Google Benchmark|[github.com/google/benchmark](https://github.com/google/benchmark)|
|-|-|
|trunk|`/opt/compiler-explorer/libs/google-benchmark/trunk/include`|   
|1.2.0|`/opt/compiler-explorer/libs/google-benchmark/v1.2.0/include`|

|GSL|[github.com/Microsoft/GSL](https://github.com/Microsoft/GSL)|
|-|-|
|trunk|`/opt/compiler-explorer/libs/GSL/include`|   

|gsl-lite|[github.com/martinmoene/gsl-lite](https://github.com/martinmoene/gsl-lite)|
|-|-|
|trunk|`/opt/compiler-explorer/libs/gsl-lite/include`| 

|HFSM|[github.com/andrew-gresyk/HFSM](https://github.com/andrew-gresyk/HFSM)|
|-|-|
|trunk|`/opt/compiler-explorer/libs/hfsm/trunk`| 
|0.8|`/opt/compiler-explorer/libs/hfsm/0.8`| 

|range-v3|[ericniebler.github.io/range-v3](https://ericniebler.github.io/range-v3)|
|-|-|
|trunk|`/opt/compiler-explorer/libs/rangesv3/trunk/include`|   
|1.2.0|`/opt/compiler-explorer/libs/rangesv3/0.3.0/include`|

|Kvasir::mpl|[github.com/kvasir-io/mpl](https://github.com/kvasir-io/mpl)|
|-|-|
|trunk|`/opt/compiler-explorer/libs/kvasir/mpl/trunk/src`| 

|xtensor||
|-|-|
|trunk|`/opt/compiler-explorer/libs/xtensor/include`| 

|xsimd|[xsimd.readthedocs.io](https://xsimd.readthedocs.io)|
|-|-|
|trunk|`/opt/compiler-explorer/libs/xsimd/include`| 

|xtl|[xtl.readthedocs.io](https://xtl.readthedocs.io)|
|-|-|
|trunk|`/opt/compiler-explorer/libs/xtl/include`| 

## D Libraries
|mir-algorithm|[docs.algorithm.dlang.io](http://docs.algorithm.dlang.io)|
|-|-|
|trunk|`/opt/compiler-explorer/libs/d/mir-algorithm-trunk/source`|
|0.6.21|`/opt/compiler-explorer/libs/d/mir-algorithm-v0.6.21/source`|
|0.6.13|`/opt/compiler-explorer/libs/d/mir-algorithm-v0.6.13/source`|
|0.5.17|`/opt/compiler-explorer/libs/d/mir-algorithm-v0.5.17/source`| 

|mir-glas|[docs.glas.dlang.io](http://docs.glas.dlang.io)|
|-|-|
|trunk|`/opt/compiler-explorer/libs/d/mir-glas-trunk/source`|
|0.2.3|`/opt/compiler-explorer/libs/d/mir-glas-v0.2.3/source`|
|0.1.5|`/opt/compiler-explorer/libs/d/mir-glas-v0.1.5/source`|

**CE _C++_ Pro tip** : You can `#include` a Github permalink to a header file. (WARNING, transitive inclusion is not yet supported. For more information see [this discussion](https://github.com/mattgodbolt/compiler-explorer/issues/421#issuecomment-302671037))