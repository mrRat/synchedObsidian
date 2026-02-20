- set of related CPU cores
- used to specify where [[Thread]] is allowed to run
	- thread is a member of only 1 cluster
- where list of READY threads are tracked
- defined by the startup code in the BSP
- there are 2 or more sets of clusters
	- cluster of all cpu cores
	- for each core cluster that represents it
	

- cluster is unique
- core can be a member of 8 clusters


startup-boardname -c cluster0: 0x7
pidin syspage=cluster


[[Core affinity]]