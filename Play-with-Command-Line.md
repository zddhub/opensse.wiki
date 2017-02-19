You can test opensse through command line
```shell
$ sse search -i ~/Database/SHREC12/2012_index_file -v ~/Database/SHREC12/vocabulary -d ~/Database/SHREC12/ -f ~/Database/SHREC12/2012_filelist -n 10 -o output
```
You will get a interactive interface, like:
```shell
>> open sketch search :
>> input absolute path, like "/Users/zddhub/zddhub.png"
>> input q exit
>> good luck!
>> /Users/zddhub/Database/SHREC12/Extended/D00057view/1.jpg
0.985509 /Users/zddhub/Database/SHREC12/Extended/D00057view/1.jpg
0.953196 /Users/zddhub/Database/SHREC12/Extended/D00050view/1.jpg
0.938705 /Users/zddhub/Database/SHREC12/Extended/D00041view/1.jpg
0.856004 /Users/zddhub/Database/SHREC12/Extended/D00050view/2.jpg
0.852683 /Users/zddhub/Database/SHREC12/Extended/D00057view/2.jpg
0.849087 /Users/zddhub/Database/SHREC12/Extended/D00041view/2.jpg
0.823276 /Users/zddhub/Database/SHREC12/Extended/D00041view/0.jpg
0.821133 /Users/zddhub/Database/SHREC12/Extended/D00050view/10.jpg
0.811917 /Users/zddhub/Database/SHREC12/Extended/D00057view/10.jpg
0.810096 /Users/zddhub/Database/SHREC12/Extended/D00050view/0.jpg
>> q
```

*Notice:* To make sure line drawing images correspond to 3d models, please copy `../opensse/data/view/` to you execute file path.