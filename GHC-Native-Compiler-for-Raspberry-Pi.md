# Install required Tools
* Install required packages including Haskell Platform 7.4 on Pi:  
`sudo apt-get install haskell-platform git autoconf automake libtool make libgmp-dev ncurses-dev g++ llvm`
* The default ARM linker does not work with all phases.  Install the gold linker, which is used for some phases but not all:  
`sudo apt-get install binutils.gold`
* Make sure that after the above install, /usr/bin/ld is still symlinked to /usr/bin/ld-bfd , and if not relink.
* Install two required Haskell packages:  
`cabal update`  
`cabal install alex happy`
* Make sure the latest firmware update is installed using the rpi-update tool.  My first effort to build the perf-llvm version had several crashes and produced a non-installable version.  After updating the firmware, the build was successful with no crashes.

# Download and Configure GHC Source
* Create working directory for build:  
`mkdir ~/ghc`  
* Download GHC 7.8.3 source package (ghc-7.8.3-src.tar.bz2) and unzip into working directory.
* Configure the GHC Build with the following:  
`cd ~/ghc/ghc-7.8.3`  
`./configure --with-ghc=/usr/bin/ghc`  
`cp mk/build.mk.sample mk/build.mk`
* Edit mk/build.mk and uncomment the line with `BuildFlavour = quick-llvm` for a faster build, or  `BuildFlavour = perf-llvm` for a better runtime performance build.  

# Build Cross Compiler
* Because of the aforementioned issue with the ARM linkers, a special build script is needed to use the correct linker at the correct phase.
* Download build script from https://gist.githubusercontent.com/bgamari/9399430/raw/build-ghc-arm.sh and place it in ~/ghc/ghc-7.8.3.
* The building of GHC requires substantial memory.  The Raspberry Pi B+ which I used is better suited than the original, as it has 512MB of RAM as opposed to 256MB.  However, building the perf-llvm version of the compiler with stress the B+ as well.  Therefore, for both compiles, I recommend hooking up an external hard drive to the Pi for use as swap space.  Create a 4GB to 8GB Linux swap partition on the external drive.  Then, on the Pi, do `mkswap /dev/sdXX` and `swapon /dev/sdXX`, where XX is the external disk id and partition number.  To additionally increase the memory available to the Pi CPU, the GPU memory can be reduced to 16M by adding the line "gpu_mem=16" to the /boot/config.txt file and rebooting the Pi.
* Build the cross compiler:  
`cd ~/ghc/ghc`  
`chmod ugo+rx build-ghc-arm.sh`  
`./build-ghc-arm.sh`  
* When the build completes (on my B+, this took 16-20 hours for the quick-llvm build, and 60-70 hours for the perf-llvm build), then the compiler can be installed on the Raspberry Pi with:  
`sudo make install`  