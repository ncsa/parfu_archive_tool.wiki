As of early May 2017, we're working on understanding the performance of parfu version 0.4.  We're figuring out how to optimize the parallel file writing code and buffer sizes to get maximum throughput to the archive file (which is important to get good speed with the overall parfu application).  In parallel, we're working on parfu 0.5, which we expect to have tar-compatible archive files.  The current status (as of fall of 2017) is we're merging 0.4 and 0.5 together into version 0.5.1.  That version is in a development branch, because we're tracking down an edge case bug.  It will be released into the main trunk once we have a clean test version.

The end of the master branch is the currently-being-tested 0.5.1 alpha version.  It only has "create", it does not yet extract archives.  We're doing performance and correctness testing before we add more features.  

Version 0.5.1 of parfu only archives ONE directory target when creating an archive (although that directory can in turn have arbitrarily many subdirectories and files).  

This version of parfu has a completely bare-bones command-line interface.  Exactly 3 arguments.  The first is either "C" or "X" (for "create" or "extract", to (C) create an archive file from a directory tree.  The second argument is the name (and path to) the archive file. The third argument is the name of the directory to put into the archive (for create) or else the place to extract the contents of the archive (for extract).  

Here's a basic example of creating an archive:
parfu_0_5_1 C  archive_path/archive_file.pfu target_path/directory_to_archive

If you want to archive starting at the directory your shell is sitting in, then it would look like this instead:

parfu_0_5_1 C ../archive_path/archive_file.pfu .
I've added ".." to the beginning of the path to the archive file.  It's certainly *possible* to archive your current directory and at the same time archive to a directory also in it, but that would lead to confusion and is not recommended.  

Extract example:
(extraction is not currently enabled)

Parfu has no command-line adjustable parameters.  At some point it may make sense to have a command-line switch that sets the per-rank aggregation size to optimize it on a certain architecture or hardware, but this is not available yet.  Any such adjustments must be made by setting the constant in the main header file and recompiling.  

Here is how parfu treats various types of files:
* normal files are archived and extracted as normal
* empty normal files are archived and extracted as normal
* all directories starting at the target root directory are archived and restored (upon extraction, all directories are put in place first before any files are extracted, to avoid any race conditions)
* empty directories are archived and extracted
* all directories are stored with their path relative to the target root directory that the archive started at.  This means that archived pathnames for files or directories never contain a leading "/".  If you need to extract from the root directory, just specify "/" as the target directory, and when extracting specify "/" as the extract target.  
* symbolic links are archived as symbolic links and restored as such as well.  There is currently no option to follow symlinks (but there will be in future versions). 

We know of no fundamental limitations of parfu.  Parfu has been run up to a few thousand ranks with no noticable problems.  Parfu has archived and extracted directories of at least 1.5 million files, and directories totalling at least a couple of Tera-bytes.  