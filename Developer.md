## Using Rudix to compile and install software ##

### Installing software by creating a package ###

    cd Ports/zsync
    make pkg
    open zsync-0.6.2.pkg

### Installing software without creating a package ###

Installing on `~/.local` (`$HOME/.local`) -- doesn't requires root!

    cd Ports/zsync
    make Prefix=$HOME/.local build
    make Prefix=$HOME/.local DestDir= install

Installing on `/usr/local` -- requires root!

    cd Ports/zsync
    make build
    sudo make DestDir= install

Installing on `/opt/zsync` -- requires root!

    cd Ports/zsync
    make Prefix=/opt/zsync build
    sudo make DestDir= install

## How to Create a new Port ##

Here's how to “adopt” or create a new port for Rudix. In this example, we're adopting GNU gcal from http://www.gnu.org/software/gcal/.

    cd Ports/
    ../Library/create_port.py \
        --name gcal \
        --version 3.6.2 \
        --title 'GNU gcal' \
        --url 'http://ftp.gnu.org/gnu/gcal/' \
        --source '$(Name)-$(Version).tar.bz2' \
        --site http://www.gnu.org/software/gcal/ \
        --description 'Gcal is a program for calculating and printing calendars'

### Makefile

Here's what you find in Ports/gcal/Makefile:

    include ../../Library/GNU.mk
    
    Title=          GNU gcal
    Name=           gcal
    Version=        3.6.2
    Revision=       0
    URL=            http://ftp.gnu.org/gnu/gcal/
    Source=         $(Name)-$(Version).tar.bz2

### Description

Here's what you find in Ports/gcal/Description:

    Gcal is a program for calculating and printing calendars.
    
    * Site: http://www.gnu.org/software/gcal/
    * License: GPL
    
    Release Notes:
    
    * Adopted GNU gcal version 3.6.2
    
    Installation and usage:
    
    	sudo rudix install gcal
    	gcal --help

## Notes on Build Dependencies
### GetText/LibIntl (static-gettext or static-libintl)

    BuildRequires += $(LibDir)/libintl.la # static-gettext
  
    ifeq ($(RUDIX_BUILD_WITH_STATIC_LIBS),yes)
    LdFlags += -framework CoreFoundation -liconv
    endif

Otherwise you will get an error like this:

    Undefined symbols for architecture x86_64:
      "_CFArrayGetCount", referenced from:
          __nl_language_preferences_default in libintl.a(langprefs.o)
      "_CFArrayGetTypeID", referenced from:
          __nl_language_preferences_default in libintl.a(langprefs.o)
      "_CFArrayGetValueAtIndex", referenced from:
          __nl_language_preferences_default in libintl.a(langprefs.o)
    ...

### Glib (static-glib)

    BuildRequires += $(LibDir)/libglib-2.0.la
    
    LdFlags += -framework Carbon

Otherwise you will get an error like this:

    Undefined symbols for architecture x86_64:
      "_FSFindFolder", referenced from:
          l001 in libglib-2.0.a(gutils.o)


## Old Issues (from 2009) ##

Old problems (from 2009) that you can find when you are trying to build packages for Rudix.

### libtool vs glibtool

On previous releases of OS X (Snow Leopard, Lion?)
Comes with two flavors of "libtool" the Apple libtool (libtool) or the GNU libtool (glibtool).
And problems can arise if the package expects glibtool for the command libtool, like this:

<pre>
libtool --tag=CC --mode=compile gcc -c -Ilibmaa -DHAVE_CONFIG_H -g -O2 -Wall -DUSE_PLUGIN  -DDICT_PLUGIN_PATH=\"/usr/local/libexec/\" -DDICT_DICTIONARY_PATH=\"/usr/local/share/\" -DDICT_VERSION=\"1.11.0\" -DDICT_CONFIG_PATH=\"/usr/local/etc/\" -I. -I. net.c -o net.o
libtool: unknown option character `-' in: --tag=CC
Usage: libtool -static [-] file [...] [-filelist listfile[,dirname]] [-arch_only arch] [-sacLT]
Usage: libtool -dynamic [-] file [...] [-filelist listfile[,dirname]] [-arch_only arch] [-o output] [-install_name name] [-compatibility_version #] [-current_version #] [-seg1addr 0x#] [-segs_read_only_addr 0x#] [-segs_read_write_addr 0x#] [-seg_addr_table ] [-seg_addr_table_filename ] [-all_load] [-noall_load]
make[1]: *** [net.o] Error 1
</pre>

How to fix? Force to use `glibtool` like this:

        env LIBTOOL=glibtool ./configure

### Undefined symbols ...$UNIX2003

“When you #include <stdlib.h>, unless you #define
_NONSTD_SOURCE, the symbol putenv is renamed, using asm, to putenv$UNIX2003.”

<pre>
Undefined symbols for architecture i386:
  "_rpl_putenv$UNIX2003", referenced from:
      _main in date.o
ld: symbol(s) not found for architecture i386
collect2: ld returned 1 exit status
Undefined symbols for architecture ppc:
  "_rpl_putenv$UNIX2003", referenced from:
      _main in date.o
ld: symbol(s) not found for architecture ppc
</pre>

See http://www.mail-archive.com/bug-gnulib@gnu.org/msg08420.html

### SSE instruction set not enabled

<pre>
/usr/lib/gcc/i686-apple-darwin9/4.0.1/include/xmmintrin.h:35:3:error:
#error "SSE instruction set not enabled"
</pre>

or

<pre>
xmm_quantize_sub.c:37:23: error: xmmintrin.h: No such file or directory
xmm_quantize_sub.c:40: error: syntax error before '__m128'
</pre>

Fix: Build for Pentium4 CPU (-arch pentium4) or pass `-arch i686 -msse2` to CFLAGS.

Note that `-arch pentium4` means "Intel Pentium4 with MMX, SSE and SSE2".

### ... options are not allowed with multiple -arch

When building source code with `-arch i386 -arch ppc`, gcc stops with error.
<pre>
gcc-4.0: -E, -S, -save-temps and -M options are not allowed with multiple -arch flags
</pre>

Fix: `configure --disable-dependency-tracking`. See http://yano.wasteonline.net/software/developer/apple_TN2137.pdf

### Symbol not found: _environ

<pre>
msgcat 
dyld: Symbol not found: _environ
  Referenced from: /usr/local/lib/libgettextlib-0.17.dylib
  Expected in: flat namespace
Trace/BPT trap
</pre>

On all Unixes (extern char **environ) is exported, But in Mac OS X (Leopard and above) this symbol is not declared.
<pre>
nm /usr/local/lib/libgettextlib-0.17.dylib | grep environ
         U _environ
</pre>

Fix:

<pre>
#ifdef __APPLE__
#include <crt_externs.h>
#define environ (*_NSGetEnviron())
#else
extern char **environ;
#endif /* __APPLE __ */
</pre>

### Library not loaded

<pre>
wget 
dyld: Library not loaded: /usr/local/lib/libintl.8.dylib
  Referenced from: /usr/local/bin/wget
  Reason: image not found
Trace/BPT trap
</pre>

Wget needs `libintl.8.dylib`.

Fix: Install `gettext` package, that provides libtinl.