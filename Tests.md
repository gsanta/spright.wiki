# Tests

We are using Catch2 for unit testing, tests are written in BDD style.

## Compile and run tests

### From command line

`unit_tests` is the cmake targets responsible for compiling the tests.

From the project root go to the `editor` folder and create a `build` directory (it is git-ignored) then enter into build.

```
cd editor
mkdir build
cd build
```

Configure the cmake project, then compile the `unit_test` target.

```
cmake ..
cmake --build . --target unit_test
```

After compilation there should be a `test` folder within `build`.
Enter the `tests` folder and run the tests.

```
cd tests
./unit_tests
```