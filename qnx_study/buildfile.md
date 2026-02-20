	
- files/commands included in image
- loading options fo files
- option for creating  image
- for bootable image - [[bootscript]]


must contain
- bootstrap loader
- operating system
- [[bootscript]]
	- after ```[+script]  ```
	- multiple script in a build file will be concatenated
	- modifiers could be placed before command e.g. ```[pri=27f] esh  ```
	- some built in commands e.g. ```reopen /dev/con1 ```
		- Process manager knows how to execute them
- executables and shared libs
	- in most cases at least
		- libc.so rw etc kernel calls
		- libgcc_s.so
		- ldqnx-64.so runtime loader and linker, to link executables and shared objects
	- most qnx suplied imges require libsecpol.so


general format
```
[attribute] filename = contents
[attribute] filename = contents
---
boolean attrs
   [+attribute] turn on the specified attr
   [-attripute]   turn off the specified attr
value attrs
   [attribute=value]
---
to add file to an image. example
/etc/hosts = /project_files/target/etc/hosts
```