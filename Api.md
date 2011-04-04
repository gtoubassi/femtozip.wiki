# API

### C API

Although there is a richer C++ API to FemtoZip, the C API is the preferred way to use FemtoZip in order to insulate clients from C++ API changes.

The C API is documented in the femtozip.h header, currently found at [[femtozip header|https://github.com/gtoubassi/femtozip/blob/master/cpp/libfz/src/femtozip.h]].

For a simple example, check out [[example.c|https://github.com/gtoubassi/femtozip/blob/master/cpp/fztests/src/example.c]].

### Pure Java API

The primary class for using the Pure Java API is org.toubassi.femtozip.CompressionModel.  See the [[associated javadoc|https://github.com/gtoubassi/femtozip/blob/master/java/femtozip/src/org/toubassi/femtozip/CompressionModel.java]] for more info.

For a simple example check out [[ExampleTest.java|https://github.com/gtoubassi/femtozip/blob/master/java/femtozip/test/org/toubassi/femtozip/ExampleTest.java]].

### Java JNI API

In order to use the native JNI interface to FemtoZip, make sure you have [[built and installed the shared library|How to build]].  The primary class for using the JNI interface to FemtoZip is org.toubassi.femtozip.models.NativeCompressionModel.  See the [[associated javadoc|https://github.com/gtoubassi/femtozip/blob/master/java/femtozip/src/org/toubassi/femtozip/models/NativeCompressionModel.java]] for more info.

For a simple example check out [[NativeCompressionModelTest.java|https://github.com/gtoubassi/femtozip/blob/master/java/femtozip/test/org/toubassi/femtozip/models.NativeCompressionModelTest.java]].
