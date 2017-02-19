# How to install

OpenSSE core library is a cross-platform library, that uses [OpenCV 3.0.0+](http://opencv.org/) and [boost 1.55.0](http://www.boost.org/). Please make sure you have above two libraries.

You can compile and install it like below:

```sh
mkdir release && cd release
cmake ..
make
make install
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

Now, go to [How to train data](https://github.com/zddhub/opensse/wiki/How-to-train-data) page, and try those tools.