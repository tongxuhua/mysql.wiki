
***
mysql5.6安装流程：
1. 获取安装文件 wget ftp://mirror.switch.ch/mirror/mysql/Downloads/MySQL-5.6/mysql-5.6.40.tar.gz 
2. 解压安装文件 tar -zxvf mysql-5.6.40.tar.gz
3.cmake -DCMAKE_INSTALL_PREFIX=/usr/local/mysql5.6 -DMYSQL_DATADIR=/data/mysql/data -DDEFAULT_CHARSET=utf-8 -DMYSQL_UNIX_ADDR=/tmp/mysql_5.sock
     1）如果不存在cmake依赖则安装 yum install cmake
     2）如果不存在gcc依赖，则安装 yum install gcc; yum intall gcc-c++
     需要依赖至少有 bison,gcc、gcc-c++、cmake、ncurses-devel，再次编译时删除当前目录的CMakeCache.txt文件

4.make && make install

安装就完成了！！！

***

***
> 