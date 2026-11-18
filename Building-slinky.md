## Builing Slinky with CMake

### Dependencies

Slinky has no mandatory dependencies, but it does use GTest and Google Benchmark in its tests.

On Ubuntu Linux:

```console
$ sudo apt install build-essential cmake ninja-build libbenchmark-dev libgmock-dev libgtest-dev
```

On macOS:

```console
$ brew install cmake ninja googletest google-benchmark
```

### Running the build

Slinky is a standard CMake project. Once dependencies are available, just run:

```console
$ cmake -G Ninja -S . -B _build -DCMAKE_BUILD_TYPE=Release
$ cmake --build _build
```

If you are using vcpkg to manage your dependencies, you can ignore the `apt` and `brew` commands above and instead set `--toolchain $VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake`.

### Running tests

Slinky integrates its Google Tests with CTest:

```console
$ ctest --test-dir _build -j $(getconf _NPROCESSORS_ONLN)
```