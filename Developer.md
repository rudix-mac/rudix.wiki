## Create Port ##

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

    include ../../Library/GNU.mk
    
    Title=          GNU gcal
    Name=           gcal
    Version=        3.6.2
    Revision=       0
    URL=            http://ftp.gnu.org/gnu/gcal/
    Source=         $(Name)-$(Version).tar.bz2

### Description

    Gcal is a program for calculating and printing calendars.
    
    * Site: http://www.gnu.org/software/gcal/
    * License: GPL
    
    Release Notes:
    
    * Adopted GNU gcal version 3.6.2
    
    Installation and usage:
    
    	sudo rudix install gcal
    	gcal --help

## Build Dependence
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