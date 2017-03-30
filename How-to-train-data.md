OpenSSE offers you a convenient command `sse` after installed.

## Database

Database in [my demo](http://opensse.com) comes from [SHREC 2012](http://www.itl.nist.gov/iad/vug/sharp/contest/2012/SBR/data.html), download [3D target dataset](http://www.itl.nist.gov/iad/vug/sharp/contest/2012/SBR/Watertight_dataset.zip)(~112MB). We use models under `Watertight_dataset/Extended` folder.

```shell
$ mv ~/Download/Watertight_dataset/Extended ~/Database/SHREC12/
```

You also can use your own models.

## Train data

### Get line drawing views

Using my [another project](https://github.com/zddhub/trianglemesh), you will get 102 views for each model. Please visit [this link](https://github.com/zddhub/trianglemesh#support-for-opensse) for details.

### Generate vocabulary

- Step 1: Generate line drawing images filelist
```shell
$ sse filelist -d ~/Database/SHREC12/ -p "*.jpg" -o ~/Database/SHREC12/2012_filelist
```
- Step 2: Extract descriptors
```shell
$ sse extract -d ~/Database/SHREC12/ -f ~/Database/SHREC12/2012_filelist -o ~/Database/SHREC12/2012_
```
you will gain two files: `2012_features` and `2012_keypoints`.

- Step 3: Generate vocabulary (optional)
```shell
$ sse vocabulary -f ~/Database/SHREC12/2012_features -n 1000 -o ~/Database/SHREC12/vocabulary
```
It will take you some time, but only need run this once. or directly use my vocabulary under `../opensse/data/`.

### Create inverted index file

- Step 4: Quantize feature
```shell
$ sse quantize -v ~/Database/SHREC12/vocabulary -f ~/Database/SHREC12/2012_features -o ~/Database/SHREC12/2012_samples
```

When dealing with large scale database, we can directly generate samples using `extract_and_quantize` command to reduce disk usage without feature files.
```shell
$ ./extract_and_quantize -d ~/Database/SHREC12/ -f ~/Database/SHREC12/2012_filelist -v ~/Database/SHREC12/2012_filelist -v ~/Database/SHREC12/vocabulary -o ~/Database/SHREC12/2012_samples
```

- Step 5: Create inverted index file
```shell
$ sse index -s ~/Database/SHREC12/2012_samples -o ~/Database/SHREC12/2012_index_file
```

Now all data are ready. Go to [Play with Command Line](https://github.com/zddhub/opensse/wiki/Play-with-Command-Line) and [Play with SketchSearchDemo](https://github.com/zddhub/opensse/wiki/Play-with-SketchSearchDemo).