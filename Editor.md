# Compilation

Since this is a c++ application it is the most complicated part when it comes to compiling. We use _cmake_ to make the compilation platform independent.

The **editor** can be run as a desktop application as well as it can be compiled into js/webassembly to use it inside the web application.
For development purposes it is more convenient to use the desktop version, and only compile and try it out inside the web application when the feature is ready.

## **Building the desktop version**

### Build with pure cmake command line

At the root of the github project

First configure the cmake project 
```
mkdir build
cd build
cmake ../editor
```
Then build the executable target
```
cmake --build . --target=spright
```
Run the executable
```
cd app #is important to cd into app otherwise the shader paths won't be correct
./spright
```
You should see a desktop application with a canvas ready to draw

---

### Building with vscode

It is more convenient to build with an IDE and it makes it possible to debug the **editor** with breakpoints.

# Tests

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
