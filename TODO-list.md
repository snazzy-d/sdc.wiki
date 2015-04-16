# What to contribute to SDC ? Here some task that would have an important impact.

## Simple bug fixes

There are tasks that would provide value without requiring significant involvement from the taker.

* [Get static struct/classes/unions up working](https://github.com/deadalnix/SDC/issues/78)
* [Support extern attribute for alias delcarations](https://github.com/deadalnix/SDC/issues/81)
* [Add support for main(string[] args)](https://github.com/deadalnix/SDC/issues/82)
* [Add support for -L and -l option to add path to the linker call](https://github.com/deadalnix/SDC/issues/84)
* [SDC does not handle cases when variable are defined with the same names as parameters](https://github.com/deadalnix/SDC/issues/106)
* [Implement support for return;](https://github.com/deadalnix/SDC/issues/117)
* [VRP does not handle various cases the proper way](https://github.com/deadalnix/SDC/issues/118)
* [Implement anonymous structs/unions](https://github.com/deadalnix/SDC/issues/119)
* [Fix error when importing multiple time the same module](https://github.com/deadalnix/SDC/issues/129)

## Additive features

Theses tasks require more involvement, but are mostly additive. As such, they won't require a lot of design decisions or deep understanding of all existing features.

* [Get consistent support for type qualifiers](https://github.com/deadalnix/SDC/issues/120)
* [Use type qualifier to emit metadata for the backend](https://github.com/deadalnix/SDC/issues/123)
* [Implement interface](https://github.com/deadalnix/SDC/issues/121)
* [Implement debug support](https://github.com/deadalnix/SDC/issues/122)
* [Gather various metadata as expression are processed](https://github.com/deadalnix/SDC/issues/124)
* [Implement visibility support](https://github.com/deadalnix/SDC/issues/130)
* [Add operator overloading support](https://github.com/deadalnix/SDC/issues/131)
* [Get the identifier * identifier situation sorted out](https://github.com/deadalnix/SDC/issues/133)

## Complex features

These change require refactoring or non trivial decisions. These are probably not the best choice as a first task, and require more work, but are by far the most rewarding and highest value for the project.

* [Improve Location](https://github.com/deadalnix/SDC/issues/125)
* [Add C headers to libsdrt](https://github.com/deadalnix/SDC/issues/98)
* [Implement sdunit](https://github.com/deadalnix/SDC/issues/126)
* [Implement sdrepl](https://github.com/deadalnix/SDC/issues/127)
* [Make the AST immutable](https://github.com/deadalnix/SDC/issues/128)
* [Implement Map (Associative Arrays)](https://github.com/deadalnix/SDC/issues/132)
* [Consistent error handling](https://github.com/deadalnix/SDC/issues/134)
* [Array CTFE](https://github.com/deadalnix/SDC/issues/135)
* [Destructor and postblit](https://github.com/deadalnix/SDC/issues/136)
