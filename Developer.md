# Developer's corner

If you want to know how to use the Rudix Build System and create new ports, this is the place for it.

## Using Rudix to compile and install software ##

### Installing software by creating a package ###

First of all, you have to have `Xcode` or `Command Line Tools` installed. Then, if you want to create a package for `zsync`, do:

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

### The Makefile

Here's what the `Ports/gcal/Makefile` file looks like:

    include ../../Library/GNU.mk
    
    Title=          GNU gcal
    Name=           gcal
    Version=        3.6.2
    Revision=       0
    URL=            http://ftp.gnu.org/gnu/gcal/
    Source=         $(Name)-$(Version).tar.bz2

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


