CMake从工程目录下的CMakeLists.txt开始处理


cmake_minimum_required()
project()
set()
include_directories()
add_subdirectory()
link_directories()

构建过程：
1、设置编译选项
2、指定构建配置
3、指定头文件
4、生成静态库
5、生成动态库
6、指定外部lib库
7、生成可执行目标文件
8、指定文件存放目录
