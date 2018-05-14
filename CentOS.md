### install dependencies
`yum install git gcc gcc-g++ libmicrohttpd-devel autoconf automake libtool libstdc++-static`

### install [libuv](https://github.com/libuv/libuv)
```
git clone https://github.com/libuv/libuv.git
./autogen.sh
./configure
make 
make check
make install
```
### install ulordrig
```
git clone https://github.com/UlordChain/ulordrig.git
mkdir build && cd build
cmake ..
make
```