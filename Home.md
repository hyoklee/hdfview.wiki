Welcome to the HDFView wiki!

  This method is only tested on Intel Mac, _not M1_.

# How to Run HDFView on Mac OS X Big Sur

## Build HDF4
1. git clone https://github.com/hdfeos/hdf4 && cd hdf4
2. ./configure --prefix=/tmp/hdf4 --with-jpeg=/tmp/jpeg --disable-netcdf --disable-fortran --enable-hdf4-xdr --enable-java --enable-shared
3. make && make install

## Build HDF5
1. git clone https://github.com/HDFGroup/hdf5 && cd hdf5
2. ./autogen.sh && ./configure --prefix=/tmp/hdf5 --enable-java --enable-shared
2. make && make install

## Build HDFView and Run
1. git clone https://github.com/HDFGroup/HDFView && cd HDFView
1. Edit build.properties
    1. Set `hdf.lib.dir = /tmp/hdf4`
    2. Set `hdf5.lib.dir = /tmp/hdf5`
2. brew install openjdk
  1. Adjust java setting according to `brew info java`.
3. brew install ant
4. ant run