# In the Beginning 
I began by searching the web for components and systems that might be useful for this. I discovered [Lua](https://www.lua.org), [eLua](http://www.eluaproject.net) and [nutlua](http://www.ethernut.de/en/firmware/nutlua.html) first. I bumped in to [microPython](https://micropython.org) after that, and thought that looked like a promising place to start. I skipped over a number of other embeddable scripting languages, after a cursory look -- for the most part for looking like they would be too heavy to cut down to size. Though, I do covet some of the features of [Julia](https://julialang.org).

# Reading microPyton DOC
I began, then, by reading doc and building some tools for microPython. It has a makefile driven build system and can be built for using a gnu arm-eabi toolchain. I have a windows laptop, and figured cygwin might be a useful option to host the tool chain.

# Building a toolchain
I found some hints on how to build such a [toolchain](http://gnutoolchains.com/building/) on [cygwin](https://preshing.com/20141108/how-to-install-the-latest-gcc-on-windows/), and followed the steps given there.

# Building `micropython/ports/bare-arm`
At the cygwin prompt, I changed the current directory to `ports/bare-arm` and issued `make`. I found that the build system expected the toolchain prefix to be `arm-none-eabi-`, rather than the `arm-eabi-` prefix I had used in building it. I remedied this by altering `micropython/ports/bare-arm/Makefile` so:

```
<<<< CROSS_COMPILE = arm-none-eabi-
----
>>>> CROSS_COMPILE = arm-eabi-
```

I then re-issued `make` and got
```
% make
...
LINK build/firmware.elf
   text    data     bss     dec     hex filename
  66440       0     412   66852   10524 build/firmware.elf
```

The binary built to a 66 k bytes text segment. This might have been better, but but I thought I would actually see what we've got. 

# Looking at what we get with `micropython/ports/bare-arm`
I couldn't find any doc to explain the port -- nor any doc to explain design of the base code. However, it looks like it targets an [STM32F405](https://github.com/micropython/micropython/blob/1470184bddcdb7f325a42a25ad76b8cd3714606f/ports/bare-arm/stm32f405.ld). It looks like [mpconfigport.h](https://github.com/micropython/micropython/blob/1470184bddcdb7f325a42a25ad76b8cd3714606f/ports/bare-arm/mpconfigport.h) is responsible defining what optional features to include, and that `#defines <option> (0)` for most `<options>`.

Looking at [main](https://github.com/micropython/micropython/blob/1470184bddcdb7f325a42a25ad76b8cd3714606f/ports/bare-arm/main.c), there appears to be no REPL or file system, or [serial I/O](https://github.com/micropython/micropython/blob/1470184bddcdb7f325a42a25ad76b8cd3714606f/ports/bare-arm/main.c#L93); there is a local definition of a [do_str()](https://github.com/micropython/micropython/blob/1470184bddcdb7f325a42a25ad76b8cd3714606f/ports/bare-arm/main.c#L10) function, and that is called in main to execute some Python strings.


