# Prebuild

Mac OSX 10.11.8
Host JDK 1.7

## Downgrade your Xcode!

OpenJDK 8 doesn't work with the default llvm-clang compilers supplied with Mac OS X. So the first step is to download an older version of Xcode, which has the older gcc compilers available.

Login to https://developer.apple.com/downloads/ with your Apple ID.
Download Xcode 4.6.3 (release date June 13, 2013). http://adcdownload.apple.com/Developer_Tools/xcode_4.6.3/xcode4630916281a.dmg
Create a directory called Xcode4 inside /Applications/, and put Xcode.app inside it. This ensures that you could still use the default Xcode6x for other purposes.

## Download the proper version of jdk8

OpenJDK 8 has different versions; you must download jdk8u-dev for building on Mac OS X Yosemite.

Install mercurial (if not present, already). Check by writing hg --version on terminal.
Clone jdk8 from its mercurial repository: `hg clone http://hg.openjdk.java.net/jdk8u/jdk8u-dev/ openjdk8u`.
Get the complete sources: 
```bash
cd openjdk8u
bash get_source.sh
```
Wait for completing the download.

## Setup freetype

If './configure' fails with the error 'unable to find freetype', then you have to install it. It's easy to build and install freetype in Mac OS.

- Download https://sourceforge.net/projects/freetype/files/freetype2/2.6.2/freetype-2.6.2.tar.gz/download 
- Extract this archive
- cd into the folder and run
```bash
./configure
make
sudo make install
```

## export env
For El Capitan, If you get 'couldn't understand kern.osversion' or The tested number of bits in the target (0) differs from the number of bits expected to be found in the target (64) errors in config.log: 
`export MACOSX_DEPLOYMENT_TARGET=10.8`

# Build jdk

```bash
bash configure --with-xcode-path=/Applications/Xcode4/Xcode4.app --with-freetype-include=/usr/local/include/freetype2 --with-freetype-lib=/usr/local/lib --with-debug-level=slowdebug --enable-debug-symbols --disable-zip-debug-info OBJCOPY=/usr/local/bin/gobjcopy
make images
```
NOTE: to get `objcopy`, install by `brew install binutils`

If successful, this step would take approximately 30 minutes (I suggest installing ccache for faster re-builds). If some error is thrown, try the patches mentioned in the next section.

# Build target directory
You will take several minutes to build the images. Once successfully, you can find the build in `/opt/openjdk8u/build`.
```
build
└── macosx-x86_64-normal-server-slowdebug
    ├── corba
    │   ├── btclasses
    │   ├── btjars
    │   ├── classes
    │   ├── dist
    │   ├── gensrc
    │   ├── lib
    │   └── logwrappers
    ├── hotspot
    │   ├── bsd_amd64_compiler2
    │   ├── bsd_amd64_docs
    │   └── dist
    ├── images
    │   ├── j2re-bundle
    │   ├── j2re-image
    │   ├── j2sdk-bundle
    │   ├── j2sdk-image
    │   ├── lib
    │   ├── src
    │   └── symbols
    ├── jaxp
    │   ├── classes
    │   └── dist
    ├── jaxws
    │   ├── dist
    │   ├── jaf_classes
    │   └── jaxws_classes
    ├── jdk
    │   ├── bin
    │   ├── break_iterator
    │   ├── btclasses
    │   ├── btclasses_rmic
    │   ├── btnative
    │   ├── classes
    │   ├── classes_security
    │   ├── demo
    │   ├── democlasses
    │   ├── demoobjs
    │   ├── gen_profile_1
    │   ├── gen_profile_2
    │   ├── gen_profile_3
    │   ├── gendocsrc_rmic
    │   ├── gensrc
    │   ├── gensrc_headers
    │   ├── gensrc_jdwp_doc
    │   ├── gensrc_jdwp_headers
    │   ├── gensrc_no_srczip
    │   ├── impsrc
    │   ├── include
    │   ├── jce
    │   ├── lib
    │   ├── objs
    │   └── sample
    ├── langtools
    │   ├── btclasses
    │   ├── classes
    │   ├── dist
    │   ├── gensrc
    │   └── genstubs
    ├── nashorn
    │   ├── classes
    │   ├── dist
    │   ├── nasgen_classes
    │   └── nashorn_classes
    └── tmp
        └── buildtimes
```

Reference:
http://www.kubrynski.com/2014/08/debugging-openjdk.html