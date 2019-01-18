# Emacs

* ansi-term copy & paste
```
   C-x C-j; C-c C-k
```

# Command Line
## Compress & Extract

* Compress:
```bash
tar -czvf xxx.tar.gz xxx
```
* Extract:
```bash
tar -xzvf xxx.tar.gz
```

## Soft link(Symbolic) & Hard link

* Soft link

``` bash
# ln -s Source Link
ln -s /home/source /home/link
```

* Hard link(files only, less flexible and not self documenting)

``` bash
# ln Source Link
ln /home/source /home/link
```

## Diff files & folders

* diff files

``` bash
diff file-1 file-2
```

* diff folders

``` bash
diff -rq folder-1 folder-2
```
