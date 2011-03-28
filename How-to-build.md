# How to Build FemtoZip

The following builds femtozip and runs the unit tests.  For a more detailed usage of the tools, see [[Tutorial]]

### Get the source code:

    % git clone git@github.com:gtoubassi/femtozip.git


### Build the C++ version

    % cd femtozip/cpp
    % ./configure
    % make

### Run Unit Tests

    % fztests/src/fztests

The unit tests will take several seconds to run and should complete with 0 failures.
