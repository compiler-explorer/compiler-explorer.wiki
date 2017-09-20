Compiler Explorer has a number of pre-installed libraries. *If you are using the beta, they can be added by using the recently added library dropdown.*

 You can use them by adding the `-I<include_path>` compiler option where `<include_path>` is the *Include path* of the corresponding library found in the following table

|           Library name                           |  Version |               Include path                    |
|--------------------------------------------------|----------|-----------------------------------------------|
|[boost](http://www.boost.org/)                    |  1.65    |    `/opt/compiler-explorer/libs/boost_1_65_0` |
|[boost](http://www.boost.org/)                    |  1.64    |    `/opt/compiler-explorer/libs/boost_1_64_0` |
|[kvasir mpl](https://github.com/kvasir-io/mpl)    |  trunk   |`/opt/compiler-explorer/libs/kvasir/mpl/trunk/src/kvasir` |
|[cmcstl2](https://github.com/CaseyCarter/cmcstl2) |  trunk   | `/opt/compiler-explorer/libs/cmcstl2/include` |
| [GSL](https://github.com/Microsoft/GSL)          |  trunk   |  `/opt/compiler-explorer/libs/GSL/include`    |
|[gsl-lite](https://github.com/martinmoene/gsl-lite)| trunk   | `/opt/compiler-explorer/libs/gsl-lite/include` |

NOTE: Trunk versions are updated nightly.

**CE Pro tip** : You can `#include` a Github permalink to a header file. WARNING, transitive inclusion is not yet supported. For more information see [this discussion](https://github.com/mattgodbolt/compiler-explorer/issues/421#issuecomment-302671037).