# Debug in CLI with GDB

Go to ~/Projects/openjdk8u/build/macosx-x86_64-normal-server-slowdebug/hotspot/bsd_amd64_compiler2/debug
You can find a script named `hotspot`.
```bash
cd openjdk8u/build/macosx-x86_64-normal-server-slowdebug/hotspot/bsd_amd64_compiler2/debug
export ALT_JAVA_HOME=/Users/Richard/Projects/openjdk8u/build/macosx-x86_64-normal-server-slowdebug/images/j2sdk-image
./hotspot -gdb Main
```

# Debug in Eclipse with GDB
