- virtual(vdevs)
	- emulated - hw emulated on sw, guest treats as normal hw
		- usualy require ```vdev-*.so``` to be loaded into qvm
		- vdev may deal with physical hw on lower level
		- some emulation vdevs are built into qvm(interrupt ctls, system timers, etc)
	- paravirtualized virtual - VirtIo API, guest aware of hypervisor
		- require ```vdev-*.so``` to be loaded into qvm
	
- passthrough - physical device, only one guest should deal with particular hw