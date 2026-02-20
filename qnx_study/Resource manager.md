- program that looks like extending os by
	- mngng path in pathname space
	- prove posix iface for clients
- can be associate with hw entity(port, disk etc)
- can be sw entity


So it's like driver for an entity in fs space
Flow for open
1. client -> process manager: give me resouce manager for path
2.  clent<- process manager: here is responsible
3. cleint -> resource manager: establish connection
4. client <- resource manager: connection status
For other operations - [[Messages]] between client and opened resource manager


Qnx C lib provides code to minimize code to implement resource manager