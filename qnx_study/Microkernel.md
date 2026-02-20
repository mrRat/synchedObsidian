Core of Qnx system
receives [[Interrupt]]s and forward them to [[Process]]es
Manages [[IPC]]

programs deals with microkernel using [[kernel calls]]

mainly externally driven
- maintain state of kernel objs such as [[Thread]]s. 
	- [[Thread functions]]
	- [[Thread synchronization]]
	- [[Time handling]]
- update state based on [[kernel calls]],  [[Interrupt]]s and faults
	- [[Interrupt handling]]
runs 3 microkernel threads per CPU core
- interrupt service thread [[IST]] for interprocessor interrupts
- [[IST]] for timer interrupts
- idle thread

