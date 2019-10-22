# Emacs

* ansi-term copy & paste
```
   C-x C-j; C-c C-k
```

# Command Line

## Sync folders

```bash
rsync -aE –delete ~/ <source folder> / “<destination folder>”
```

##  Bash color:
```bash
# Bash Color
export CLICOLOR=1
export LSCOLORS=gxBxhxDxfxhxhxhxhxcxcx
export GREP_OPTIONS='--color=auto'
```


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

## Show current shell
```bash
echo $0
```

## date command on macOS
```bash
date "+%Y-%m-%d %H:%M:%S %z"
```


# Git(&GitHub)

## Configuring a remote for a fork:
```bash
git remote add upstream https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git

# Syncing a fork
git fetch upstream

&&

git remote set-url origin https://github.com/USERNAME/REPOSITORY.git
```

# Applescript

## Add reminders via command

reference: [stackexchange](https://apple.stackexchange.com/questions/66981/how-can-i-add-reminders-via-the-command-line)

```bash
#!/usr/bin/env bash                                                                                                               
# Make a new reminder via terminal script                                                                                         
# args: remind <title> <date> <time>                                                                                                                                                                                 

osascript - "$1" "$2" "$3" <<END                                                                                                        
on run argv                                                                                                                       
    set stringedAll to date (item 2 of argv & " " & item 3 of argv)                                                               
    tell application "Reminders"                                                                                                  
        make new reminder with properties {name:item 1 of argv, due date:stringedAll}                                             
    end tell                                                                                                                      
end run                                                                                                                           
END   
```


# VirtualBox

## Send file from macOS to guest Linux

```bash
sudo mount -t vboxsf folder_name path_to_mount_point
```