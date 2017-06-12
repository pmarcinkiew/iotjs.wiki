```

 os/arch/arm/src/Makefile
@@ -136,6 +136,10 @@ EXTRA_LIBS ?=
EXTRA_LIBPATHS ?=
LINKLIBS ?=

ifeq ($(CONFIG_SYSTEM_IOTJS),y)
EXTRA_LIBS += -lhttpparser -liotjs -ljerry-core -ltuv -ljerry-libm
endif

ifeq ($(CONFIG_WINDOWS_NATIVE),y)
  BOARDMAKE = $(if $(wildcard .\board\Makefile),y,)
  LIBPATHS += -L"$(TOPDIR)\$(LIBRARIES_DIR)"
```