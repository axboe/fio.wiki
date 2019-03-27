Welcome to the fio wiki!
Hi not sure if this is the correct place to put this question, but I am having a problem compiling fio under windows. 
The build seems to be stuck after the engines/windowsaio.o object file was built. Has anybody else experienced this problem? Any and all help greatly appreciated.

Here is a listing from the build.

 make clean && make -j
makefile:14: config-host.mak: No such file or directory
FIO_VERSION = fio-2.1.10
makefile:14: config-host.mak: No such file or directory
rm -f .depend gettime.o ioengines.o init.o stat.o log.o time.o filesetup.o eta.o verify.o memory.o io_u.o parse.o mutex.o options.o lib/rbtree.o smalloc.o filehash.o profile.o debug.o lib/rand.o lib/num2str.o lib/ieee754.o crc/crc16.o crc/crc32.o crc/crc32c-intel.o crc/crc32c.o crc/crc64.o crc/crc7.o crc/md5.o crc/sha1.o crc/sha256.o crc/sha512.o crc/test.o crc/xxhash.o engines/cpu.o engines/mmap.o engines/sync.o engines/null.o engines/net.o memalign.o server.o client.o iolog.o backend.o libfio.o flow.o cconv.o lib/prio_tree.o json.o lib/zipf.o lib/axmap.o lib/lfsr.o gettime-thread.o helpers.o lib/flist_sort.o lib/hweight.o lib/getrusage.o idletime.o td_error.o profiles/tiobench.o profiles/act.o io_u_queue.o filelock.o lib/strsep.o lib/strcasestr.o lib/getopt_long.o lib/inet_aton.o fio.o gettime.o ioengines.o init.o stat.o log.o time.o filesetup.o eta.o verify.o memory.o io_u.o parse.o mutex.o options.o lib/rbtree.o smalloc.o filehash.o profile.o debug.o lib/rand.o lib/num2str.o lib/ieee754.o crc/crc16.o crc/crc32.o crc/crc32c-intel.o crc/crc32c.o crc/crc64.o crc/crc7.o crc/md5.o crc/sha1.o crc/sha256.o crc/sha512.o crc/test.o crc/xxhash.o engines/cpu.o engines/mmap.o engines/sync.o engines/null.o engines/net.o memalign.o server.o client.o iolog.o backend.o libfio.o flow.o cconv.o lib/prio_tree.o json.o lib/zipf.o lib/axmap.o lib/lfsr.o gettime-thread.o helpers.o lib/flist_sort.o lib/hweight.o lib/getrusage.o idletime.o td_error.o profiles/tiobench.o profiles/act.o io_u_queue.o filelock.o lib/strsep.o lib/strcasestr.o lib/getopt_long.o lib/inet_aton.o gfio.o graph.o tickmarks.o ghelpers.o goptions.o gerror.o gclient.o gcompat.o cairo_text_helpers.o printing.o gettime.o ioengines.o init.o stat.o log.o time.o filesetup.o eta.o verify.o memory.o io_u.o parse.o mutex.o options.o lib/rbtree.o smalloc.o filehash.o profile.o debug.o lib/rand.o lib/num2str.o lib/ieee754.o crc/crc16.o crc/crc32.o crc/crc32c-intel.o crc/crc32c.o crc/crc64.o crc/crc7.o crc/md5.o crc/sha1.o crc/sha256.o crc/sha512.o crc/test.o crc/xxhash.o engines/cpu.o engines/mmap.o engines/sync.o engines/null.o engines/net.o memalign.o server.o client.o iolog.o backend.o libfio.o flow.o cconv.o lib/prio_tree.o json.o lib/zipf.o lib/axmap.o lib/lfsr.o gettime-thread.o helpers.o lib/flist_sort.o lib/hweight.o lib/getrusage.o idletime.o td_error.o profiles/tiobench.o profiles/act.o io_u_queue.o filelock.o lib/strsep.o lib/strcasestr.o lib/getopt_long.o lib/inet_aton.o t/stest.o gettime.o mutex.o smalloc.o t/log.o t/ieee754.o lib/ieee754.o t/log.o lib/ieee754.o lib/rand.o lib/zipf.o t/genzipf.o t/axmap.o lib/lfsr.o lib/axmap.o t/lfsr-test.o lib/lfsr.o fio t/stest t/ieee754 t/genzipf t/axmap t/lfsr-test core.* core gfio FIO-VERSION-FILE *.d lib/*.d crc/*.d engines/*.d profiles/*.d t/*.d config-host.mak config-host.h
makefile:14: config-host.mak: No such file or directory
FIO_VERSION = fio-2.1.10
Running configure for you...
Forcing known good options on Windows
    CC gettime.o
    CC ioengines.o
C:\cygwin64\tmp\make128202.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make128203.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC init.o
C:\cygwin64\tmp\make128204.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC log.o
    CC stat.o
C:\cygwin64\tmp\make128206.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make128205.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC verify.o
    CC filesetup.o
    CC time.o
    CC eta.o
C:\cygwin64\tmp\make1282010.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make128208.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC io_u.o
C:\cygwin64\tmp\make128207.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC mutex.o
C:\cygwin64\tmp\make128209.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282012.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282014.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC memory.o
C:\cygwin64\tmp\make1282011.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC lib/rbtree.o
    CC parse.o
    CC profile.o
C:\cygwin64\tmp\make1282016.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282019.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC options.o
    CC lib/rand.o
C:\cygwin64\tmp\make1282015.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC debug.o
    CC crc/sha1.o
    CC crc/crc32.o
    CC filehash.o
C:\cygwin64\tmp\make1282013.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282021.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282025.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282018.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282020.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282031.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC crc/sha256.o
    CC engines/null.o
    CC crc/crc64.o
    CC crc/crc16.o
    CC crc/test.o
    CC crc/xxhash.o
    CC crc/crc32c.o
    CC crc/sha512.o
C:\cygwin64\tmp\make1282024.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282034.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282038.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC lib/ieee754.o
C:\cygwin64\tmp\make1282033.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC crc/crc7.o
C:\cygwin64\tmp\make1282028.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282032.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282035.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC client.o
    CC engines/net.o
C:\cygwin64\tmp\make1282027.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC flow.o
    CC crc/md5.o
    CC smalloc.o
    CC lib/axmap.o
C:\cygwin64\tmp\make1282042.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282030.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282023.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282029.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282051.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC lib/num2str.o
    CC lib/hweight.o
    CC crc/crc32c-intel.o
    CC engines/sync.o
    CC profiles/tiobench.o
C:\cygwin64\tmp\make1282022.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282046.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282017.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282037.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282060.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC libfio.o
    CC iolog.o
    CC lib/prio_tree.o
    CC json.o
    CC lib/lfsr.o
    CC gettime-thread.o
    CC lib/flist_sort.o
    CC fio.o
    CC cconv.o
    CC td_error.o
C:\cygwin64\tmp\make1282026.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC profiles/act.o
    CC engines/cpu.o
C:\cygwin64\tmp\make1282053.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282070.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282059.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282039.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC memalign.o
C:\cygwin64\tmp\make1282045.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC lib/getopt_long.o
C:\cygwin64\tmp\make1282049.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282052.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282055.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282047.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282061.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC helpers.o
    CC filelock.o
    CC backend.o
    CC idletime.o
C:\cygwin64\tmp\make1282036.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC lib/inet_aton.o
    CC server.o
C:\cygwin64\tmp\make1282048.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282063.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282054.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282068.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282067.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282041.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC lib/zipf.o
C:\cygwin64\tmp\make1282058.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282043.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282044.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282040.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282056.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC lib/getrusage.o
    CC lib/strsep.o
    CC lib/strcasestr.o
C:\cygwin64\tmp\make1282050.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC os/windows/posix.o
C:\cygwin64\tmp\make1282066.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282065.sh: line 1: x86_64-w64-mingw32-gcc: command not found
    CC io_u_queue.o
    CC engines/windowsaio.o
C:\cygwin64\tmp\make1282057.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282069.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282062.sh: line 1: x86_64-w64-mingw32-gcc: command not found
C:\cygwin64\tmp\make1282064.sh: line 1: x86_64-w64-mingw32-gcc: command not found