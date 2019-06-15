CMake Error at CMakeLists.txt:38 (message):
  Your C++ compiler does not support C++11.  Please install g++ 4.7 (or
  greater) or clang 3.2 (or greater)


run cmake with options

mkdir build
cd build
cmake .. -DCMAKE_C_COMPILER=/opt/rh/devtoolset-7/root/usr/bin/gcc -DCMAKE_CXX_COMPILER=/opt/rh/devtoolset-7/root/usr/bin/g++ -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/storage/home/aur1111/work/cosmo/3rd_party_inst -DBUILD_STATIC_LIBS=ON
make
make install
cd ../..