# Downloading & Compiling K-Wall

So you want to build your own K-Wall install? Sweet! Let's get to it.

K-Wall was designed to be as inexpensive as possible to work with. As such, it was developed on Visual Studio 2015 Community Edition, which is a free-to-download development environment courtesy of Microsoft. You can get it from [here](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx).

The download bit for the K-Wall source is pretty easy - there's a "download as ZIP" button for this purpose. Or, clone the repo if you have git installed on your PC.

Next, go [here](http://site.icu-project.org/download) and download ICU. (You might also want to peruse the [ICU FAQ page](http://userguide.icu-project.org/icufaq).) You'll want **ICU4C 56.1**. Unpack it, and build the libraries as per the instructions the ICU team includes with the source. (NOTE: If you find you cannot successfully build from scratch, you can download precompiled binaries from [here](http://www.npcglib.org/~stathis/blog/precompiled-icu/) - grab ICU 56.1 for your environment.)

Next, go [here](https://reqrypt.org/windivert.html) and download WinDivert. You'll want the 1.2-RC version, and choose the variant that matches your development environment. Since K-Wall was built using Visual Studio 2015 Community Edition, you'll probably want WinDivert-1.2.0-rc-MSVC.zip. Again, build as per included instructions. (Again, if you can't get WinDivert to compile, grab the precompiled files from the ZIP. You'll need "WinDivert.dll", "WinDivert.lib", and "WinDivert32.sys" from the x86 directory and "WinDivert64.sys" from the amd64 directory. Drop the lib file into the K-Wall source, and drop the DLL and SYS files into your debug or release directory as needed.)

Open the K-Wall solution file in Visual Studio, and make sure you add the ICU includes directory to the _Properties_ > _VC++ Directories_ > _Include Directories_ and _Properties_ > _C/C++_ > _General_ > _Additional Include Directories_ settings, and the ICU libraries directory to the _Properties_ > _VC++ Directories_ > _Library Directories_ setting. That way, the compiler can find the ICU library code. To make the linker happy, go to _Properties_ > Linker > Input > Additional Dependencies and change the setting to this:  
  
WinDivert.lib;icudt.lib;icudtd.lib;icuin.lib;icuind.lib;icuio.lib;icuiod.lib;icule.lib;iculed.lib;iculx.lib;iculxd.lib;icutest.lib;icutestd.lib;icutu.lib;icutud.lib;icuuc.lib;icuucd.lib;%(AdditionalDependencies)  
  
This will tell the linker to consider linking ICU code as required. (Note that the initial K-Wall build won't use all of these library files - we're including them now just-in-case. The linker will ignore libraries that aren't being called by code.)

If you did everything correctly, K-Wall should compile on the first try.
