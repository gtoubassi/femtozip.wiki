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

### Install FemtoZip (optional)

    % sudo make install

At this point you have the femtozip library in ''/usr/local/lib'' and the ''fzip'' command line tool in ''/usr/local/bin''.