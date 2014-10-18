# Host setup
* The following cross compilation was done on Linux Mint 17 64bit, although the instructions should work on any Debian/Ubuntu based distribution.
* Install llvm 
`sudo apt-get install llvm`
* Install ghc from from distribution repository (On Linux Mint, this is currently 7.6.3)
`sudo apt-get install haskell-platform`
* Create directory for cross compiler build and change into it.
`mkdir raspberrypi`
`cd raspberrypi`