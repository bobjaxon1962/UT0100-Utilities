This project is something I did from memory. There was a similar tool developed in-house at one of my gigs. I thought it was a great idea, that I created my own version shearly from memory.
This package has 3 components CLLE, CPYSRC, and RPGLE.

Steps:

Step 1, place the source in the appropriate libraries on your IBM i system. This was written and compiled in the IFS, but you can make the changes you need to compile from the standard source files.

Step 2, compile the CLLE first. Then run the CLLE. It creates the Binding Directory, the Module, the Service Program, and places the Service Program into the Binding Directory.
