# Initial Research

## In the Beginning 
I began by searching the web for components and systems that might be useful for this. I discovered [Lua](https://www.lua.org), [eLua](http://www.eluaproject.net) and [nutlua](http://www.ethernut.de/en/firmware/nutlua.html) first. I bumped in to [microPython](https://micropython.org) after that, and thought that looked like a promising place to start. I skipped over a number of other embeddable scripting languages, after a cursory look -- for the most part for looking like they would be too heavy to cut down to size. Though, I do covet some of the features of [Julia](https://julialang.org).

## Step 2
I began, then, by reading doc and building some tools for microPython. It has a makefile driven build system and can be built for using a gnu arm-eabi toolchain. I have a windows laptop, and figured cygwin might be a useful option to host the tool chain.

## Step 3
I found some hints on how to build such a [toolchain](http://gnutoolchains.com/building/) on [cygwin](https://preshing.com/20141108/how-to-install-the-latest-gcc-on-windows/), and followed the steps given there.



 