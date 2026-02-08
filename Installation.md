## Prerequisites
To install this library, you will need **[libromfs-ogc](https://github.com/NateXS/libromfs-ogc)**. You must include it alongside the HBM library and copy the romfs/hbm directory to your target project.

## Tutorial
This assumes that you have already installed the library to portlibs, otherwise you will have to specify the path to the library and include contents yourself.

1. Copy the following to your Makefile, below the "options for code generation" section:
```
export	HBM_CDEFINES	:= `$(PREFIX)pkg-config --cflags freetype2` $(foreach d,$(HBM_DEFINES),-D$(d))
export	HBM_LIBS		:= -lpngu -lfreetype `$(PREFIX)pkg-config freetype2 libpng --libs` -lasnd

CFLAGS		+=  $(HBM_CDEFINES)
CXXFLAGS	+=  $(HBM_CDEFINES)

# If you are already using a separate ROMFS folder, you can copy the romfs/hbm folder there.
ROMFS       ?=  Your path to the romfs directory
```

2. Include `-lhbm $(HBM_LIBS)` in `LIBS`, **before** `-lwiiuse`.

3. Finally, if your homebrew project does not already use ROMFS, include the library and add the .romfs.o linkage alongside other binary file extensions.
```
$(ROMFS_TARGET):
	@echo ROMFS $(notdir $@)
	$(Q)tar --format=ustar -cvf romfs.tar -C $(ROMFS) .
	$(Q)$(OBJCOPY) --input-target binary --output-target elf32-powerpc --binary-architecture powerpc:common romfs.tar $@
	@rm -f romfs.tar
```
   * Above `DEPENDS`:
```
include $(PORTLIBS_PATH)/wii/share/romfs-ogc.mk
CFLAGS		+=	$(ROMFS_CFLAGS)
CXXFLAGS	+=	$(ROMFS_CFLAGS)
LIBS		+=	$(ROMFS_LIBS)
OFILES		+=	$(ROMFS_TARGET)
```