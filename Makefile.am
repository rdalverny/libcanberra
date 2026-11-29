# This file is part of libcanberra.
#
# Copyright 2008 Lennart Poettering
#
# libcanberra is free software; you can redistribute it and/or modify
# it under the terms of the GNU Lesser General Public License as
# published by the Free Software Foundation, either version 2.1 of the
# License, or (at your option) any later version.
#
# libcanberra is distributed in the hope that it will be useful, but
# WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU
# Lesser General Public License for more details.
#
# You should have received a copy of the GNU Lesser General Public
# License along with libcanberra. If not, see
# <http://www.gnu.org/licenses/>.

dist_doc_DATA = README.md CONTRIBUTING.md NEWS

EXTRA_DIST = \
	autogen.sh \
	LGPL \
	vala/libcanberra.vapi \
	vala/libcanberra-gtk.vapi

SUBDIRS = src gtkdoc

pkgconfigdir = $(libdir)/pkgconfig
pkgconfig_DATA = libcanberra.pc

vapidir = $(datadir)/vala/vapi
vapi_DATA = vala/libcanberra.vapi

if HAVE_GTK_ANY

if HAVE_GTK
pkgconfig_DATA += libcanberra-gtk.pc
endif

if HAVE_GTK3
pkgconfig_DATA += libcanberra-gtk3.pc
endif

vapi_DATA += vala/libcanberra-gtk.vapi

endif

DISTCHECK_CONFIGURE_FLAGS =  \
	--enable-gtk-doc \
	--with-systemdsystemunitdir=$$dc_install_base/$(systemdsystemunitdir)

ACLOCAL_AMFLAGS = -I m4

