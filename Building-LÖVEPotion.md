LÖVEPotion has the following dependencies:

* [devkitARM](http://devkitpro.org/)
* [ctrulib](https://github.com/smealum/ctrulib)
* [portlibs](https://github.com/cpp3ds/3ds_portlibs) (freetype, zlib, libogg, libvorbis, libpng and libjpeg-turbo)
* [zlib](http://www.zlib.net/) (for freetype)
* A working GCC compiler (for freetype)
* [sf2dlib](https://github.com/xerpi/sf2dlib), [sftdlib](https://github.com/xerpi/sftdlib) and [sfilib](https://github.com/xerpi/sfilib) (included in the source)

# Building on Windows

1. Download devkitPRO from [here](http://devkitpro.org/wiki/Getting_Started) and run the automated installer.

2. Download ctrulib from [here](https://github.com/smealum/ctrulib) (always download the latest version by pressing on Download ZIP). Afterwards, put the content of the _libctru_ folder from the compressed file on _C:/devkitPRO/libctru_. Then, open a command shell and run the following commands:

    `cd C:\devkitPro\libctru`

    `make clean`

    `make`

    `make install`

3. Download zlib from [here](http://www.zlib.net/), and put the file zlib1.dll on your folder _system32_.

4. Download MinGW and it's GCC compiler. Instructions [here](http://www.mingw.org/wiki/howto_install_the_mingw_gcc_compiler_suite).

5. Make a folder for the portlibs, and uncompress the files from [here](https://github.com/cpp3ds/3ds_portlibs) inside it. Now, download the following files and put them in the same folder.

    * [freetype](http://download.savannah.gnu.org/releases/freetype/freetype-2.6.1.tar.bz2)
    * [zlib](http://prdownloads.sourceforge.net/libpng/zlib-1.2.8.tar.gz)
    * [libogg](http://downloads.xiph.org/releases/ogg/libogg-1.3.2.tar.xz)
    * [libvorbis](http://downloads.xiph.org/releases/vorbis/libvorbis-1.3.5.tar.xz)
    * [libpng](http://prdownloads.sourceforge.net/libpng/libpng-1.6.19.tar.xz)
    * [libjpeg-turbo](http://sourceforge.net/projects/libjpeg-turbo/files/1.4.2/libjpeg-turbo-1.4.2.tar.gz)

Open a command shell, use `cd folder` where _folder_ should be obviously an URL to the folder where the Makefile and the portlibs are located, and then run the following commands:

    make zlib
    make install-zlib
    make libogg
    make install
    make freetype
    make libpng
    make libjpeg-turbo
    make libvorbis
    make install

7. Use `cd` to the folder where you downloaded LÖVEPotion, and run `make build-all`

8. Done!