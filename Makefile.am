ACLOCAL_AMFLAGS = --install

bin_PROGRAMS = xgenext2fs
xgenext2fs_SOURCES = xgenext2fs.c
xgenext2fs_LDADD = $(ARCHIVE_LIBS)
man_MANS = xgenext2fs.8
EXTRA_DIST = $(man_MANS) test-gen.lib test-mount.sh test.sh device_table.txt device_table_link.txt cache.h list.h m4/ac_func_scanf_can_malloc.m4 m4/ax_func_snprintf.m4
TESTS = test.sh
