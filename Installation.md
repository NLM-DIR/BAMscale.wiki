## Requirements

### samtools
http://www.htslib.org/

### libBigWig
Clone the libBigWig repository from GitHub: https://github.com/dpryan79/libBigWig

    git clone https://github.com/dpryan79/libBigWig.git

Compile it and set the environment variables for BAMscale

    cd libBigWig/
    make
    export LIBBIGWIG_DIR=`pwd`
    export CPPFLAGS="-I${LIBBIGWIG_DIR}"
    export LDFLAGS="-L${LIBBIGWIG_DIR}"
    
## Installation

After compiling the libBigWig library and samtools (if not already installed) clone the BAMscale from GitHub

    git clone https://github.com/ncbi/BAMscale.git
    
and go to the BAMscale folder to compile the program:

    cd BAMscale/
    make
    
A bin folder will be created with the BAMscale executable.

## Detailed installation for Linux-based OS

If samtools ([htslib](https://github.com/samtools/htslib)) is not installed on the system, clone it from github and install it. 

**This part is based on the htslib manual!**

    git clone https://github.com/samtools/htslib.git
    cd htslib/
    autoheader     # If using configure, generate the header template...
    autoconf       # ...and configure script (or use autoreconf to do both)
    ./configure    # Optional but recommended, for choosing extra functionality
    make

Once htslib is compiled, export path infos:

    export HTSLIB_DIR=`pwd`
    export CPPFLAGS="-I${HTSLIB_DIR}"
    export LDFLAGS="-L${HTSLIB_DIR} -Wl,-rpath,${HTSLIB_DIR}"
    cd ..

Next, we need libBigWig from GitHub: https://github.com/dpryan79/libBigWig

    git clone https://github.com/dpryan79/libBigWig.git

Compile it and set the environment variables for BAMscale

    cd libBigWig/
    make
    export LIBBIGWIG_DIR=`pwd`
    export CPPFLAGS="-I$LIBBIGWIG_DIR $CPPFLAGS"
    export LDFLAGS="-L $LIBBIGWIG_DIR -Wl,-rpath,$LIBBIGWIG_DIR $LDFLAGS"
    export DYLD_LIBRARY_PATH=$LIBBIGWIG_DIR
    cd ..

Finally, we clone BAMscale:

    git clone https://github.com/ncbi/BAMscale.git

and go to the BAMscale folder to compile the program:

    cd BAMscale/
    make

The bin folder will be created with the BAMscale executable.

## Detailed installation for MAC OS

For this installation, a requirement is to have [brew](https://brew.sh/) installed.

    brew install samtools

Next we install the libBigWig:

    git clone https://github.com/dpryan79/libBigWig.git
    make
    make install
    export LIBBIGWIG_DIR=`pwd`
    export CPPFLAGS="-I$LIBBIGWIG_DIR $CPPFLAGS"
    export LDFLAGS="-L $LIBBIGWIG_DIR -Wl,-rpath,$LIBBIGWIG_DIR $LDFLAGS"
    export DYLD_LIBRARY_PATH=$LIBBIGWIG_DIR
    cd ..

Finally, we clone BAMscale:

    git clone https://github.com/ncbi/BAMscale.git

and go to the BAMscale folder to compile the program:

    cd BAMscale/
    make

The bin folder will be created with the BAMscale executable.
