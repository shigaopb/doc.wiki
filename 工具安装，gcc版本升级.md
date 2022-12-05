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



编译报错解决方案：
GNU7.3.0安装-sanitizer_platform_limits_posix.cc:157:10: fatal error: sys/ustat.h: No such file or directory
【解决问题】
GNU7.3.0安装-sanitizer_platform_limits_posix.cc:157:10: fatal error: sys/ustat.h: No such file or directory
【诱发原因】
/usr/include/linux目录下没有ustat.h头文件
【深层诱因】
The obsolete function ustat is no longer available to newly linked binaries; the headers <ustat.h> and <sys/ustat.h> have been removed. This function has been deprecated in favor of fstatfs and statfs.

“The release notes for glibc 2.28”

【解决方案】
修改GNU目录下libsanitizer/sanitizer_common/sanitizer_platform_limits_posix.cc文件

// 注释该行代码（157行）
#include <sys/ustat.h> 
 
// 注释该行代码（250行）
unsigned struct_ustat_sz = sizeof(struct ustat);
 
// 添加该下列代码（250行后追加）
#if defined(__aarch64__) || defined(__s390x__) || defined (__mips64) || defined(__powerpc64__) || defined(__arch64__) || defined(__sparcv9) || defined(__x86_64__)
#define SIZEOF_STRUCT_USTAT 32
#elif defined(__arm__) || defined(__i386__) || defined(__mips__) || defined(__powerpc__) || defined(__s390__)
#define SIZEOF_STRUCT_USTAT 20
#else
#error Unknown size of struct ustat
#endif
  unsigned struct_ustat_sz = SIZEOF_STRUCT_USTAT;
