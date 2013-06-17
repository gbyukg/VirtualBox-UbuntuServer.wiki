### 安装前准备必要
apt-get install binutils binutils-multiarch libc6-i386 libstdc++6 lib32stdc++6

### 安装db2
今天安装了db2，忙了好一阵子，上网找资料等，终于装好了，下面就把我的步骤跟大家分享一下。


 第一步:检查程序包及其版本

 compat-libstdc++-7.3-2.96.118.i386.rpm

在linux的安装盘上,找到后使用rpm -i compat-libstdc++-7.3-2.96.118.i386.rpm 安装即可
第二步:配置 Linux 内核参数
        /etc/sysctl.conf文件，添加内核参数
$ kernel.msgmni =1024

$ kernel.sem = 250 256000  32 1024

使更改激活：sysctl –p

第三步:安装

       sh db2_install

       按照提示做

第四步：创建用户

       /usr/sbin/groupadd db2iadm1
       /usr/sbin/groupadd db2fadm1
       /usr/sbin/useradd –m -g db2iadm1 –d /home/db2inst1 db2inst1
       /usr/sbin/useradd –m -g db2fadm1 –d /home/db2fenc1 db2fenc1

第五步：创建实例

$ /opt/IBM/db2/V8.1/instance/db2icrt –a server –u db2fenc1 db2inst1

第六步：产品许可证

$ /opt/IBM/db2/V8.1/adm/db2licm -a /mnt/cdrom/db2/license/db2pe.lic

第七步：允许SMS的多页分配

        /opt/IBM/db2/V8.1/cfg/db2ln

第八步：添加DB2端口

        SU - root

        vi /etc/services 加入下面一行

        db2inst1   50000/tcp

第九步：DB2 配置

        su – db2inst1

        db2set DB2_EXTENDED_OPTIMIZATION=ON

 db2set DB2_DISABLE_FLUSH_LOG=ON

 db2set AUTOSTART=YES

 db2set DB2_STRIPED_CONTAINERS=ON

 db2set DB2_HASH_JOIN=Y

 db2set DB2COMM=tcpip

 db2set DB2_PARALLEL_IO=*

 db2set DB2CODEPAGE=819


 #Update dbm cfg

 db2 update dbm cfg using SVCENAME db2inst1

 db2 update dbm cfg using INDEXREC ACCESS

第十步：运行DB2

        db2start

第十一步：创建库

        db2 "CREATE DATABASE test1 ALIAS test1 USING CODESET ISO8859-1 TERRITORY CN"
以后就可以创建表和对表操作了，如 db2 "select * from tbl"

### 安装apache
sudo apt-get install build-essential autoconf automake libtool make autoconf-archive gnu-standards autoconf-doc gettext

安装 pcre
之后就可编译apache源码


### 安装php

sudo apt-get install libxml2-dev libjpeg-dev libcurl4-gnutls-dev libpng-dev libxpm-dev libfreetype6-dev libt1-dev libmcrypt-dev

install zlib : http://www.zlib.net/

编译php
./configure --prefix=/document/soft/php --with-apxs2=/document/soft/apache/bin/apxs --with-mysql=/usr/include/mysql --with-config-file-path=/document/soft/php --with-mysql=mysqlnd --with-mysqli=mysqlnd --with-pdo-mysql=mysqlnd --with-zlib --with-IBM_DB2=/home/db2inst1/sqllib/include --enable-sockets --enable-ftp

language
language config file : /etc/default/local

Configuring Locales

The Easy Way

Install debconf (i.e. run apt-get update then apt-get install debconf, as root)
Run dpkg-reconfigure locales as root
The Hard Way

Edit /etc/locale.gen as root. If /etc/locale.gen does not exist, create it. An example /etc/locale.gen is below.
Run /usr/sbin/locale-gen as root
A sample /etc/locale.gen

# This file lists locales that you wish to have built. You can find a list
# of valid supported locales at /usr/share/i18n/SUPPORTED. Other
# combinations are possible, but may not be well tested. If you change
# this file, you need to rerun locale-gen.
#
# XXX GENERATED XXX
#
# NOTE!!! If you change this file by hand, and want to continue
# maintaining manually, remove the above line. Otherwise, use the command
# "dpkg-reconfigure locales" to manipulate this file. You can manually
# change this file without affecting the use of debconf, however, since it
# does read in your changes.

en_US.UTF-8 UTF-8