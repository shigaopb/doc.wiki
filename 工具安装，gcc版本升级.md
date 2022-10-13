【LINUX】gcc版本升级
开发编译需要高版本GCC，当前环境GCC版本4.8，不满足需求，故升级GCC版本至7.3.

1.安装依赖包

yum install bzip2


2.编译安装

a.        tar -zxvf gcc-7.3.0.tar.gz
b.        cd gcc-7.3.0

c.        ./contrib/download_prerequisites

(注：若报错，将以下包放置gcc-7.3.0目录下，在执行./contrib/download_prerequisites

http://gcc.gnu.org/pub/gcc/infrastructure/gmp-6.1.0.tar.bz2
http://gcc.gnu.org/pub/gcc/infrastructure/mpfr-3.1.4.tar.bz2
http://gcc.gnu.org/pub/gcc/infrastructure/mpc-1.0.3.tar.gz
http://gcc.gnu.org/pub/gcc/infrastructure/isl-0.16.1.tar.bz2

)


d.   编译     

./configure --enable-languages=c,c++ --disable-multilib --with-system-zlib --prefix=/usr/local/gcc7.3.0

make 

make install

e.备份并建立新版本GCC软连接

mv /bin/gcc /bin/gcc.20220804

mv /bin/g++ /bin/g++.20220804
mv /bin/c++ /bin/c++.20220804

ln -s /usr/local/gcc7.3.0/bin/gcc /bin/gcc

ln -s /usr/local/gcc7.3.0/bin/g++ /bin/g++

ln -s /usr/local/gcc7.3.0/bin/c++ /bin/c++


验证：gcc -v

