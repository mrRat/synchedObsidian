- most instruction direcltly on cpu
- some things cause traps e.g.
	- instructions that guest isn't permited to execute
	- access virutal device register configured by vdev
- some instruction requere extra work on cpu which is done by virtualization hw

trap
- guest exit
- trap handling
- guest entrance


it's desirable to minimize guest exits
e.g. it's possible to do with virtio driver


privileges
- guest has lower privileges than guest
- when guest does smth that require higher prov:
	- virt hw cause guest exit
	- set priv level
	- run qvm

virtual CPUs  are threads in qnx qvm processes. guest code or trapped code are executed in this threads

it's possible to aasign vCpu to [[Cluster]] of pcpu