OpenSSE core library is a cross-platform library, that uses [OpenCV 3.0.0+](http://opencv.org/) and [boost 1.55.0](http://www.boost.org/). Please make sure you have above two libraries before you start.

You can compile and install it like below:

```sh
mkdir release && cd release
cmake ..
make
make install
```

# How to use

You can use OpenSSE library in your code with:
```sh
INCLUDEPATH += -I/usr/local/include
LIBS += -L/usr/local/lib/ \
            -lopencv_core -lopencv_imgproc -lopencv_imgcodecs -lopencv_highgui -lopencv_features2d -lopencv_ml \
            -lboost_thread -lboost_system \
            -lopensse
}
```

and include

```
#include "opensse/opensse.h"
```

# OpenSSE command

OpenSSE includes a convenient command `sse` to help to play with it after installed.

```sh
usage: sse [--help] <command> [<args>]

These are common sse commands used in various situations:

    filelist	Collect image filelist
    extract	Extract feature descriptors
    vocabulary	Generate vocabulary
    quantize	Quantize feature
    index	Create inverted index file
    search	Sketch Search

Run 'sse <command> --help' for more information on a command.
```

Now, go to [How to train data](https://github.com/zddhub/opensse/wiki/How-to-train-data) page, and try this command.