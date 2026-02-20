Qnx uses Unix style permissions
From boot image everything runs with root it can be changed:
- launcher progrm
- login utility
- setuid()
- setuid executables

qconn runs everything as root. qconn should be removed from released system

[[Process Manager]] provide abilities to grant finer-grained control


system privileges are controlled by security policies
- policieas are compiled on host
	- start with generating policies
- comiled policieas are loaded ito kernel at boot tome
- defines process types
	- what abilities
	- what transition to other tpes are allowed
	- separates system privileges(type abilities) from file/device/directory access(uid, gid)