Welcome to the parfu_archive_tool wiki!

Parfu is an open-source utility similar to unix tar , but it's a parallel MPI program and runs on parallel or cluster computer systems.  Because parfu scales out and does data writing in parallel, it can archive and extract a given amount of data much faster than tar or any of its kin.  As of version 0.5.1, parfu archive files (*.pfu) are tar-compatible; that is, generic unix tar can unpack them.  (As of this writing, version 0.5.1, the tar-compatible version, has NOT been merged into the main trunk because we are tracking down an edge-case bug.)

This wiki is the documentation for the code.  In addition to how to build it and use parfu, this wiki details the code's history, status, and roadmap.  

If you're using parfu, and there's something you don't understand or something you need to know, and it's not in this wiki somewhere, please file a ticket against parfu and ask.  

[Parfu current status and description of interface](Parfu-Current-Status)

[Parfu data storage, blocking, and movement description](Parfu-Data-Blocking)

[What features we'll be adding to Parfu and (possibly) when](Parfu-Feature-Roadmap)