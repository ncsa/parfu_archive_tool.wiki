As of early May 2017, we're working on understanding the performance of parfu version 0.4.  We're figuring out how to optimize the parallel file writing code and buffer sizes to get maximum throughput to the archive file (which is important to get good speed with the overall parfu application).  In parallel, we're working on parfu 0.5, which we expect to have tar-compatible archive files.  The current plan is this spring to bring the best of versions 0.4 and 0.5 together into a new early release version that will have the best of both, and then we'll start formally testing that for real release.  

The early test version called parfu_all_test_001 (rather than "parfu") still exists in the main branch, with all the bug fixes from this early spring.  It doesn't have buffering that will make it faster, so the speed is very dependent on the file size distribution that you're storing.  This rather verbose name will always have the same command-line interface.  This is so there's no chance for someone later to mistake this early test version for the production version of the tool.

This version of parfu only archives ONE directory target when creating an archive (although that directory can in turn have arbitrarily many subdirectories and files).  

This version of parfu has a completely bare-bones command-line interface.  Exactly 3 arguments.  The first is either "C" or "X" (for "create" or "extract", to (C) create an archive file from a directory tree or (X) extract a directory tree out of an existing archive file.  The second argument is the name of the directory to put into the archive (for create) or else the place to extract the contents of the archive (for extract).  The third argument is the name (and path to) the archive file. 

Here's a basic example of creating an archive:
parfu_all_test_001 C target_path/directory_to_archive archive_path/archive_file.pfu  

If you want to archive starting at the directory your shell is sitting in, then it would look like this instead:

parfu_all_test_001 C . ../archive_path/archive_file.pfu  
I've added ".." to the beginning of the path to the archive file.  It's certainly *possible* to archive your current directory and at the same time archive to a directory also in it, but that would lead to confusion and is not recommended.  

Extract example:
parfu_all_test_001 X extract_path/extract_directory archive_path/archive_file.pfu

Parfu will in general have adjustable minimum and maximum block size parameters.  In this initial test version, those can only be adjusted by changing the constants in the source files and recompiling.  Very soon we will release alpha versions that will allow these constants to be adjusted on the fly on the command line.  

Here is how parfu treats various types of files:
* normal files are archived and extracted as normal
* empty normal files are archived and extracted as normal
* all directories starting at the target root directory are archived and restored (upon extraction, all directories are put in place first before any files are extracted, to avoid any race conditions)
* empty directories are archived and extracted
* all directories are stored with their path relative to the target root directory that the archive started at.  This means that archived pathnames for files or directories never contain a leading "/".  If you need to extract from the root directory, just specify "/" as the target directory, and when extracting specify "/" as the extract target.  
* symbolic links are archived as symbolic links and restored as such as well.  There is currently no option to follow symlinks (but there will be in future versions). 

We know of no fundamental limitations of parfu.  Parfu has been run up to a few thousand ranks with no noticable problems.  Parfu has archived and extracted directories of at least one million files, and directories totalling at least a few hundred GB in total size.  I think one time we may have archived something as large as a couple of TB with no problem.  