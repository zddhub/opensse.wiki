# SketchSearchDemo

SketchSearchDemo (under `gui` folder) is the project for 3D object retrieval based on sketch image as input, that implements [Mathias Eitz's works](http://cybertron.cg.tu-berlin.de/eitz/projects/sbsr/) on SIGGRAPH 2012.

# Dependency

SketchSearchDemo client-side is written by [Qt 5.1+](http://qt-project.org/), please install QT at first. And also make sure `qmake` command in your PATH.

Please also [install OpenSSE library](https://github.com/zddhub/opensse/wiki/How-to-install) before you start.

# Configuration

Before compile your SketchSearchDemo, You need configurate data via config.json (under `gui/SketchSearchDemo/`) like that:

```json
{
    "searcher":
    {
        "indexfile": "/Users/zddhub/Database/SHREC12/2012_index_file",
        "filelist": "/Users/zddhub/Database/SHREC12/2012_filelist",
        "vocabulary": "/Users/zddhub/Database/SHREC12/vocabulary",
        "rootdir": "/Users/zddhub/Database/SHREC12/",
        "results_num": "12",
        "views_num": "102"
    }
}
```

Refer [How to train data](https://github.com/zddhub/opensse/wiki/How-to-train-data) to get your configuration files (2012_filelist, 2012_index_file and vocabulary).

*Note:* Please use absolute path. This file will be copied to `/tmp/SketchSearchDemo/` directory after compiled.

# Compile SketchSearchDemo

```sh
cd gui/SketchSearchDemo
mkdir release && cd release
qmake -o Makefile ../SketchSearchDemo.pro
make
```

# SketchSearchDemo Screenshot

After compiled, you will have our SketchSearchDemo app under `bin` folder, open it like blow:

![SketchSearchDemo Screenshot](https://cloud.githubusercontent.com/assets/6077698/23099779/808c1b08-f6aa-11e6-8df8-bf3a1f6fc6f2.gif)

By the way, press 'C' in sketch pad, You will clear the sketch and draw next one.

See more search results, please click [demo videos](http://opensse.com).

# Docker Support

If you don't want to compile code, You can use docker images [zddhub/opensse-demo](https://hub.docker.com/r/zddhub/opensse-demo) to run demo (only support mac os):

Run on mac:

```shell
# Install socat and xquartz if you want to run GUI demo.
brew install socat
brew cask install xquartz

# Start XQuartz
open -a XQuartz

# Expose local xquartz socket via socat on a TCP port
socat TCP-LISTEN:6000,reuseaddr,fork UNIX-CLIENT:\"$DISPLAY\"

# in another window under our opensse repo folder.
docker pull zddhub/opensse-demo
docker run -it -e DISPLAY=$(ipconfig getifaddr en0):0 zddhub/opensse-demo
```