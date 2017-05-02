## early test version 
v0.4.0-alpha00    Proof of concept version.  Bare-bones CLI interface.

## Short-term roadmap
We are in the process of implementing parfu 0.5, which will have a tar-compatible file format. 

We're also studying how data buffering, rank structure, and other data movement parameters improve the efficiency of moving files to the archive file.  Once these parameters have been studied carefully, we'll implement those changes and roll 0.4 together with 0.5 at the same time.  We'll then take the resulting code, test it, and release it again.  

The new spring/summer 2017 version will also have command-line parameters that will mirror tar fairly closely to minimize the effort of people learning to use it who are already familiar with tar.  

Far future: 
* explore the idea of compressing (this may not be compatible with tar-compatibility) (look at spring/summer 2017)
