## Host setup

  * The following cross compilation was done on Linux Mint 17 64bit, although the instructions should work on any Debian/Ubuntu based distribution.

  * Install llvm:

    ```sh
    sudo apt-get install llvm
    ```

  * Install ghc from from distribution repository (On Linux Mint, this is currently 7.6.3):

    ```sh
    sudo apt-get install haskell-platform
    ```

  * Install ncurses:

    ```sh
    sudo apt-get install ncurses-dev
    ```

  * Some notes:

      + ghc-7.6 has a bug preventing building a cross-compiling ghc-7.10.2. Please use 7.10.2 for building the cross-compiler.

      + llvm-3.5 has a bug regarding the ghc calling convention. Please use llvm-3.5.2 or llvm-3.6 or higher.

      + (Gentoo specific) The Raspberry Pi tools that we will use are dynamically linked to 32-bit zlib, so if your host is 64-bit, you need

        ```sh
        echo "sys-libs/zlib abi_x86_32" >> /etc/portage/package.use/ghc-crossdev-rpi
        ```

## Get Raspberry Pi Tools

  * Create directory for cross compiler build and change into it:

    ```sh
    mkdir ~/raspberrypi
    cd ~/raspberrypi
    ```

  * Install Raspberry Pi compilation tools into the working directory:

    ```sh
    git clone https://github.com/raspberrypi/tools.git
    ```

  * Add the cross compiler directory to your shell path:

    ```sh
    export PATH=$HOME/raspberrypi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin:$PATH
    ```

## Get GHC Source

  * Download GHC tarball (`ghc-7.8.3-src.tar.xz`) into working directory and unpack:

    ```sh
    tar xJf ghc-7.8.3-src.tar.xz
    ```

  * Configure the GHC build using the following commands: (This will configure the build such that it uses the installed Raspberry Pi cross tools, and installs the GHC cross tools in `/usr/local/haskell/ghc-7.8.3-arm`).

    ```sh
    cd ~/raspberrypi/ghc-7.8.3
    ./configure --target=arm-linux-gnueabihf --with-gcc=arm-linux-gnueabihf-gcc --prefix=/usr/local/haskell/ghc-7.8.3-arm
    cp mk/build.mk.sample mk/build.mk
    ```

  * Edit `mk/build.mk` and uncomment the line with `BuildFlavour = perf-cross`

## Get Raspberry Pi Libraries

  * The Raspberry Pi was setup with Raspbian version September 2014.

  * On the Raspberry Pi install ncurses-dev:

    ```sh
    sudo apt-get install ncurses-dev
    ```

  * Copy the RootFS from the Raspberry Pi to the build machine for required libraries (where `$PI_ADDR` in the rsync command is the IP address of your Pi):

    ```sh
    cd ~/raspberrypi
    mkdir rootfs
    rsync -rl --delete-after --safe-links pi@$PI_ADDR:/{lib,usr} $HOME/raspberrypi/rootfs
    ```

  * There are quite a few symlinks in the Pi file system’s `/usr/lib/arm-linux-gnueabihf` directory that point to `/lib/arm-linux-gnueabihf` that will not be copied properly by the above rsync.  Therefore, change to the root file system copy’s `/usr/lib/arm-linux-gnueabihf` and create the following links:

    ```sh
    cd ~/raspberrypi/rootfs/usr/lib/arm-linux-gnueabihf  
    ln -s ../../../lib/arm-linux-gnueabihf/libanl.so.1 libanl.so  
    ln -s ../../../lib/arm-linux-gnueabihf/libBrokenLocale.so.1 libBrokenLocale.so  
    ln -s ../../../lib/arm-linux-gnueabihf/libcidn.so.1 libcidn.so  
    ln -s ../../../lib/arm-linux-gnueabihf/libcrypt.so.1 libcrypt.so  
    ln -s ../../../lib/arm-linux-gnueabihf/libdl.so.2 libdl.so  
    ln -s ../../../lib/arm-linux-gnueabihf/libm.so.6 libm.so  
    ln -s ../../../lib/arm-linux-gnueabihf/libnsl.so.1 libnsl.so  
    ln -s ../../../lib/arm-linux-gnueabihf/libnss_compat.so.2 libnss_compat.so  
    ln -s ../../../lib/arm-linux-gnueabihf/libnss_dns.so.2 libnss_dns.so  
    ln -s ../../../lib/arm-linux-gnueabihf/libnss_files.so.2 libnss_files.so  
    ln -s ../../../lib/arm-linux-gnueabihf/libnss_hesiod.so.2 libnss_hesiod.so  
    ln -s ../../../lib/arm-linux-gnueabihf/libnss_nisplus.so.2 libnss_nisplus.so  
    ln -s ../../../lib/arm-linux-gnueabihf/libnss_nis.so.2 libnss_nis.so  
    ln -s ../../../lib/arm-linux-gnueabihf/libresolv.so.2 libresolv.so  
    ln -s ../../../lib/arm-linux-gnueabihf/librt.so.1 librt.so  
    ln -s ../../../lib/arm-linux-gnueabihf/libthread_db.so.1 libthread_db.so  
    ln -s ../../../lib/arm-linux-gnueabihf/libutil.so.1 libutil.so    
    ```

## Symlink the Pi root filesystem into the tools

  * Find the current ARM compiler root filesystem using the following command:

    ```sh
    arm-linux-gnueabihf-gcc -print-sysroot
    ```

  * On the build system I was using this was:

    ```sh
    ~/raspberrypi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin/../arm-linux-gnueabihf/libc
    ```

  * Rename the original and link in the rootfs copied from the Pi:

    ```sh
    cd ~/raspberrypi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin/../arm-linux-gnueabihf
    mv libc libc.orig
    ln -s ~/raspberrypi/rootfs libc
    ```

## Perform the cross compile

  * Start the build with:

    ```sh
    cd ~/raspberrypi/ghc-7.8.3
    make
    ```

  * When the build finishes, the cross compiler will be available at:

    ```sh
    ~/raspberrypi/ghc-7.8.3/inplace/bin/ghc-stage1
    ```

  * Install the build cross compiler:

    ```sh 
    sudo make install
    ```

  * The install binary directory, `/usr/local/haskell/ghc-7.8.3-arm/bin` should be added to your shell path so that the compiler and tools are available.

## Package cross-install

  * The following sequence of commands is an example of setting up the cabal sandbox and issuing the proper cabal command to build and install the package `random` with the cross compiler.  This should work for any *pure-Haskell package* with `build-type: Simple`.
 
    ```sh
    cabal sandbox init
    cabal --with-ghc=arm-unknown-linux-gnueabihf-ghc --with-ghc-pkg=arm-unknown-linux-gnueabihf-ghc-pkg --with-ld=arm-linux-gnueabihf-ld install random
    ```

  * Packages that use `hsc2hs` and/or configure scripts ([such as `directory`](https://github.com/haskell/directory/issues/32)) require some additional flags. You may want to use the below as `cabal.config` file in the directory containing your sandbox:

        jobs: 1

        compiler: ghc
        with-compiler: arm-unknown-linux-gnueabihf-ghc
        with-hc-pkg:   arm-unknown-linux-gnueabihf-ghc-pkg
        configure-option: --host=arm-linux-gnueabihf

        program-locations
          gcc-location:   arm-linux-gnueabihf-gcc
          ar-location:    arm-linux-gnueabihf-ar
          ld-location:    arm-linux-gnueabihf-ld
          strip-location: arm-linux-gnueabihf-strip

        program-default-options
          hsc2hs-options: -x

    This should be equivalent to:
    ```sh
    cabal --with-ghc=arm-unknown-linux-gnueabihf-ghc \
          --with-ghc-pkg=arm-unknown-linux-gnueabihf-ghc-pkg \
          --with-gcc=arm-linux-gnueabihf-gcc \
          --with-ar=arm-linux-gnueabihf-ar \
          --with-ld=arm-linux-gnueabihf-ld \
          --with-strip=arm-linux-gnueabihf-strip \
          --configure-option=--host=arm-linux-gnueabihf \
          --hsc2hs-option=-x \
          install $package_name
    ```