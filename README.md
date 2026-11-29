# libcanberra

*Copyright 2008-2012 Lennart Poettering*

- [License](#license)
- [News](#news)
- [Overview](#overview)
- [Current Status](#current-status)
- [Documentation](#documentation)
- [Requirements](#requirements)
- [Installation](#installation)
- [Acknowledgements](#acknowledgements)
- [Download](#download)

## License

This program is free software; you can redistribute it and/or
modify it under the terms of the GNU Lesser General Public License as
published by the Free Software Foundation, either version 2.1 of the
License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but
WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU
Lesser General Public License for more details.

## News

See [NEWS](NEWS), which also lists the releases up to 0.30.

## Overview

`libcanberra` is an implementation of the
[XDG Sound Theme and Name Specifications](http://freedesktop.org/wiki/Specifications/sound-theme-spec),
for generating event sounds on free desktops, such as
[GNOME](http://www.gnome.org/). It comes with several backends
([ALSA](http://alsa-project.org/), [PulseAudio](http://pulseaudio.org/),
OSS, [GStreamer](http://gstreamer.org/), null) and is designed to be
portable. It consists of the following parts:

1. `libcanberra`: the main library
2. `libcanberra-gtk`: some glue code to make it easier to use `libcanberra`
   from Gtk+ applications
3. `libcanberra-gtk-module`: a Gtk+ module that uses `libcanberra-gtk` to
   trigger input feedback event sounds

For more information see
[the original announcement.](http://0pointer.de/blog/projects/sixfold-announcement.html)

## Current Status

`libcanberra` is mostly feature complete. For now however it includes
backends only for ALSA, PulseAudio, OSS and GStreamer.

`libcanberra` has been declared
[a blessed GNOME dependency](http://mail.gnome.org/archives/devel-announce-list/2008-August/msg00001.html).

The OSS driver is incomplete: only sound files that are in a format
natively understood by the sound card are supported. If the sample
type, channel map or sampling rate of the sound file are not supported
by the sound card no automatic conversion will take place and the file
will not be played. Also note that the OSS backend is most likely
incompatible with OSS4, due to subtle incompatibilities between OSS4
and the OSS 3.x.

It is recommended to always take the "shortest" path from
libcanberra to the audio device. I.e. don't use the GStreamer plugin
if libcanberra supports the final output target natively. Besides
being more resource-friendly and less error-prone, some advanced
functionality might get lost with each layer you add to your
stack. For example: while you could use libcanberra's Gstreamer
backend to output to a PulseAudio server this will not be able to make
use of sample cacheing or will be able to attach additional meta data
to the sounds played, which might be necessary for effects like
positional event sounds.

## Documentation

You may browse the [gtkdoc](http://www.gtk.org/gtk-doc/) generated
[programing documentation](http://0pointer.de/lennart/projects/libcanberra/gtkdoc/)
of the API.

## Requirements

Currently, `libcanberra` is tested on Linux only.

`libcanberra` was developed and tested on Fedora Rawhide from August
2008, it should work on most other Linux distributions (and maybe Unix
versions) since it uses GNU autoconf and GNU libtool for source code
configuration and shared library management.

`libcanberra` has no dependencies besides the OGG Vorbis development
headers and whatever the selected backends require. Gtk+ support is
optional. An optional lookup cache can be used if Samba's tdb trivial
database is available.

## Installation

As this package is made with the GNU autotools you should run
`./configure` inside the distribution directory for configuring the
source tree. After that you should run `make` for compilation and
`make install` (as root) for installation of `libcanberra`.

From a git checkout, run `./autogen.sh` first.

## Acknowledgements

Marc-André Lureau and Brian Cameron for the GStreamer backend.

Joe Marcus Clarke for the OSS backend.

Diego Elio Pettenò for various build system fixes.

## Download

Releases are published at
<https://github.com/rdalverny/libcanberra/releases>. Releases up to
0.30 are at <http://0pointer.de/lennart/projects/libcanberra/>.

Release tarballs from 0.31 on are signed with the OpenPGP key of Romain
d'Alverny, fingerprint:

    7C7B 4E98 0212 706A 5280  5CC2 85BF 3598 695A C115

To check a tarball:

    gpg --recv-keys 7C7B4E980212706A52805CC285BF3598695AC115
    gpg --verify libcanberra-0.31.tar.xz.asc libcanberra-0.31.tar.xz

They are also signed with minisign, public key:

    RWTq28RNajfu/9Aqhuo5AF0QKFYbCIV6sl9lrsx8W/1sbTfyZFWGpwGT

To check a tarball:

    minisign -Vm libcanberra-0.31.tar.xz -P RWTq28RNajfu/9Aqhuo5AF0QKFYbCIV6sl9lrsx8W/1sbTfyZFWGpwGT

Get `libcanberra`'s development sources from the git repository:

    git clone https://github.com/rdalverny/libcanberra.git

`libcanberra`'s bugs are tracked at
<https://github.com/rdalverny/libcanberra/issues>.
