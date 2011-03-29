# How to Build FemtoZip

The following builds femtozip and runs the unit tests.  For a more detailed usage of the tools, see [[Tutorial]]

### 1. Get the source code:

    % git clone https://github.com/gtoubassi/femtozip.git


### 2. Build the C++ version

    % cd femtozip/cpp
    % ./configure
    % make

### 3. Run Unit Tests

    % fztests/src/fztests

The unit tests will take several seconds to run and should complete with 0 failures.

### 4. Install FemtoZip (optional)

    % sudo make install

At this point you have the femtozip library in `/usr/local/lib` and the `fzip` command line tool in `/usr/local/bin`.  You may uninstall with `sudo make uninstall`.  For a quick taste of FemtoZip on the command line, see the [[Tutorial]].


## How To Build Java FemtoZip

### 1. Get the source code per step 1 above


### 2. Build the Java version

    % cd femtozip/java/femtozip
    % ant jar

### 3. Run Unit Tests

    % ant test

The unit tests will take several seconds to run and should complete with 0 failures.  To double check that there are no failures, the following command should return no input:

    % ant test | grep Failures: | grep -v 'Failures: 0, Errors: 0,'


