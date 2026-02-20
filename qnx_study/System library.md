


many standard functions are wrappers over [[kernel calls]]. use standard functions instead of kernel calls - portability
many routines that are kernel calls or have a dedicated kernel call in trad unix become [[Messages]] pass:
- read() builds and sends msg to resource mgr
- fork builds and sends msg to process mgr