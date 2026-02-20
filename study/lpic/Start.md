```
ls
ls -d
ls -a (include hidden files)
ls -F (add / to dirs * to exe)
ls -l (with file info)

pwd

uname
uname -s
uname -r (versiom)
uname -v (build info)
whoami

type cmd (show if it's builtin or external)
which cmd (show location )

man cmd(provide manual for cmd, q for exit)

info cmd (also help on cmd, with links)

help cmd (help for built-in cmds)

cat fl(show content of the file)
-cmdline history
history (shows history list)
-w (write history to .bash_history)
-c (clears history list)
!num (calls the command number num in history)
!!(call last cmd)

.bash_history

``` 


```
cat flnm (display  content of a file)

cat /proc/version
head flname (display first lines of file)
head -n num
head -num

tail flname (display last lines)
--pager utility
more flname 
less flname( like more but two directions, and other features)


-----
wc (conts lines, words and size)
wc -l  - lines
wc -w (wors)
wc -c (size)

uniq flname (show unique lines of file)
uniq -c  flname (add number of diplicates  lines in a file to each string)
uniq -d .. (display inly nonuniq line)
uniq -D  (nonunique lines)


nl flname (show line numer to each nonblank line)


hashing
md5sum
sha256sum
sha512sum
```

```
sort filename (show sorted file lines)
sort -n .. (sort numerically)

paste fl1 fl2 (combines string from fl1 and fl2)
split -l num fl1 (splits fl1 by chunks of num lines and save them to files)


cut -d : -fx fl (splits strings by delimiter, and show x's field)
cut -c1-10 fl (show characters from 1 to 10 of each string in fl)

tr c1 c2 < fl (changes character c1 to c2 in the lines from the file fl)

od fl (output file in octal)
od -A x -t x1z -v fl (in hex)

sed 's/word1/wrod2/' fl (output fl content with supsititute first word1 with word2)
sed 's/word1/wrod2/g' fl (global.every word1 is replaced)




```

redirect
```
command 2>fl //redirect STDERR to file fl

```

building commands
```
redirection (xargs)
	cat fl.txt | xargs rm //stdout fl.txt преобразуется в аргументы дла rm
	grep $(cat test.txt) /somedir/somefile // результат cat как аргумент попадет в grep
	grep `cat test.txt` /somedir/somefile //the same

```


search

```
grep
	-i for case insensitive
	-d skip to sip folders
	[ab] in pattern - a or b
	. in pattern - any symbol
	* in pattern - prev symb 0 or more times
	-E to turn on extended pattern
	+ one or more prev symbol
	? zero or one prev symbol
	aaa\|bbb  - aaa or bbb
	-F to use patternd from a file
sed
	you can use regular expressions
	sed `/pattern/d` deletes
whereis - returns - path to file, man and info


locate - searches file in a daily updated database(mlocate.db). its updated with updatedb cmd

find / -name neword.txt  -maxdepth n
```

file info
```

file /path/file
	give info if it's ascii file, compressed file etc

touch - also updates timestamp
touch -m filename changes only midification ts
stat /filepath shows file stats

rm -i file //interactive remove
	-v //verbose deletion

mkdir -p parrent/child // create several directories

ls -R //recursive
rm -R //remove dir recursively
cp -r //copy recursively
```

Compressing
```


gzip fl
gunzip fl 
zcat fl //to view compressed
bzip2 fl //higher compress
bunzip fl
bzcat fl 
xz fl //higer compress
unxz fl
xzcat fl


tar -cvf outfile infiles //c for create, v verbose, f files
tar -t file //list content
tar -xvf fl //untar file
tar -Jcvf outfile infiles //c for create, v verbose, f files, for compressed
tar -Jxvf fl //untar compressed file

cpio utility
get from std input save to std output
ls |cpio -ov > archive.cpio //create
cpio -itvl archive.cpio //view
cpio -ivl archive.cpio //extract


dd
//su priveleges are needed
lsblk  -- shows disks
dd if=/dev/sda of=/dev/null //copies sda to null

```



editing
```

vim

h - left
j - down
k - up
l - right
/ - search
? - backward ssearch(I didn't notice the difference)
ctrl-u halfpgup 
ctrl-d halfpgdown
^ jump to ln begin
$ jump to ln end
a append text after the cursor
u und
i insert before the cursor
o insert line below
dw delete word after the cursor
d2w delete 2 words
dd delete line
d3d delete 3 lines (lines are copied in clipboard)
p paste from clpbrd before the cursor
P paste after the cursor
yw copy word to a buffer (all other d commands counld be used with y)

:set number  -- add line numbers
:set ff=dos -- change line eendings to crlf(windows)
```


```
ls -l
- file
d directory
l symbolic link
b block device
c character device

ls -lo list owner files
whoami determine owner name
groups or id -Gn list groups you are member
id -gn list current effective group

chgrp newgrp file - chanes file group
chown newuser:newgrp filename


chmod 
u user
g group
o others
a all
r read
w write
x execute
- remove permission
+ add permission
= set permission

0 no permissions
1 execute
2 write
4 read

permission could be
r read
w write
x executable
s special(suid sgid) to run executable with owners permission

sticky bit - to share folder(but delete only for owwner)


LINKS

ln -s <filename> <linkname> soflink - just a pointer on another filename, doesn't change link number

ln  <filename> <linkname> hardlink - a pointer on inode, changes link number




processes

ps - to show processes
pgrep - like ps and grep
top
uptime
free - amount of free memory

gnu screen = terminal multiplexor


ctrl-z to pause fg process(number will be printed)
bg number - continue process in background
fg number - move process to foreground
jobs - print processes and numbers  (jobs -l)
ps - will also print processes


sending signals
kill -s signame pid
kill -signum pid
kill pid -- sends sigterm
killall processname - sends sigterm to all processes with corresponding proocessname
nohup cmd - runs cmd and it will ignore hup signal(wouldn't be terminated on exit from terminal)
pkill

nice - to start process with priority
renice - to change priority of running process

env, printenv, set
PATH=$PATH:/path/to/add

```