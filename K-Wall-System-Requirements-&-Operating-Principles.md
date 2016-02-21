# K-Wall System Requirements & Operating Principles

The initial public release of K-Wall targets Windows Vista and later. Both 32- and 64-bit versions are supported natively. If enough demand exists, ports for Linux distros and OSX are likely.

Note that K-Wall MUST be run with administrator privileges.

On Windows, K-Wall uses the Windows Filtering Platform, which is a set of APIs Microsoft developed that allows user-level software to interact with kernel-level network drivers. The basic gist of it is that you can create filters that are pushed over to Windows' network stack through special API calls, and whenever a packet comes down the proverbial pipe that matches the filter, the packet is pushed over to the program that registers itself as the recipient of filtered packets. The program can then manipulate packets, drop them, or hand them back to the network stack for relaying on to their destination. 

In the case of K-Wall, the packet is then checked to see if it looks a lot like RMT spam, and if so, the packet is noted in a log and dropped. Although K-Wall does a lot of twiddling in an effort to see if a packet contains text, the actual packet itself is passed on untouched (if it's not dropped, of course). This approach is completely transparent to the game client, and K-Wall never hooks to anything but the operating system.
