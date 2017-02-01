A parfu container file (by convention it has file extension .pfu) consists of the header (which is the catalog of everything contained in the file including directories, symlinks, and files) followed by the contents of each stored file, in order listed in the catalog.  The header format is human-readable ASCII and is described in another wiki page.

## Data storage in the container file

The contents of each target file are stored contiguously in the container file in turn.  Each target file's contents sit in one or more "block"s.  ("Block" here is a software notion within parfu and has nothing to do with network block sizes or disk blocks.)  Blocks are sized dynamically depending on how large the file being stored is.  Parfu has a minimum block size (min) and a maximum block size (max) for any invocation.  For historical reasons, the block size is always a power of 2 of bytes.  The block size used to store given file is the next largest power of up larger than the file size, up to the maximum block size.  If the file has more bytes than will fit in a single block of size max, then that file's contents will be contained in multiple blocks, all of which are the maximum block size.  The block size is often stored as the exponent E which makes the corresponding block size of 2^E.  

Target files in the archive file typically had void space in between them, unless they happen to be exact multiples of block sizes.  This is done in an effort to improve I/O and network efficiency.  A future version of parfu may make an attempt to eliminate this waste.  

Block sizing is most easily seen with a concrete example.  Let's say the minimum block size is 4096 bytes, or E=12.  Max block size is 1 MB, or E=20.  
* Storing a 1kB file would use block size E=12, or 4096 bytes, the lowest allowed block size.  All data is in one block.  This wastes 3 kB to store this file.  
* Storing a 6kB file uses a block size of E=13, or 8192 bytes, so wastes about 2kB.  All data is in one block.  
* Storing a 20kB file uses block size of E=15, or 32768 bytes, which wastes about 13kB.   All data is in one block.  
* Storing an 800 kB file uses block size of E=20, 1 MB. It wastes about 200kB.  All data is in one block.  
* Storing 2.5 MB file uses a block size of E=20, 1 MB (the maximum allowed).  The data takes up 3 blocks.  The first two blocks are full, the third one is wastes about .5 MB.  

The max block size is usually static and is generally not meant to be adjusted on the command-line.  It will probably be set to be roughly equivalent to a network or parallel file system buffer size.  On Blue Waters, the Lusture package data payload size was believed to be 1MB, so the default max block size for parfu is set to be 1 MB. 

The minimum block size might make a difference on some systems.  The smaller the minimum block size, the less wasted space exists in the archive file per file stored.  On the other hand, the minimum block size also sets how many files one rank of parfu handles if the targetting colletion contains many very small files.  If min block size is smaller, then less space is wasted, but potentially this increases the bottleneck for writing small files to the archive file.  If min block size is larger, then more space is potentially wasted in the archive file, but there will be less data writing bottleneck for very small files.

