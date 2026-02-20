

creates [[OS image file]]
- receives [[buildfile]] with the list of needed component

- collects all these components and puts to imagefile
 
  
  
```
mkifs <buildfilename> imagename.ifs

```

To find file mkifs looks in
```
${QNX_TARGET}/${PROCESSOR}/bin,
../usr/bin, ../sbin, ../usr/sbin
${QNX_TARGET}/${PROCESSOR}/boot/sys
${QNX_TARGET}/${PROCESSOR}/lib,../usr/lib
${QNX_TARGET}/${PROCESSOR}/lib/dll
```
can be overriden by MKIFS_PATH
or isong search attr for a particular file. e.g
```
[search={MKIFS_PATH}:/proj/bin] myexec
```
