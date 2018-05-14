### dependencies
`yum install git gcc gcc-c++ make cmake  libmicrohttpd-devel autoconf automake libtool libstdc++-static libuv-static openssl-devel`    


### install ulordrig
```
git clone https://github.com/UlordChain/ulordrig.git
mkdir build && cd build
cmake .. -DUV_LIBRARY=/usr/lib64/libuv.a
make
```