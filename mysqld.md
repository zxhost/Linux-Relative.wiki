编译安装MySQL-5.5

cmake的重要特性之一是其独立于源码(out-of-source)的编译功能，即编译工作可以在另一个指定的目录中而非源码目录中进行，这可以保证源码目录不受任何一次编译的影响，因此在同一个源码树上可以进行多次不同的编译，如针对于不同平台编译。

编译安装MySQL-5.5


一、安装cmake

跨平台编译器

# tar xf cmake-2.8.8.tar.gz
# cd cmake-2.8.8
# ./bootstrap
# make 
# make install



二、编译安装mysql-5.5.25a

1、使用cmake编译mysql-5.5
cmake指定编译选项的方式不同于make，其实现方式对比如下：
./configure           cmake .
./configure --help    cmake . -LH or ccmake .



指定安装文件的安装路径时常用的选项：
-DCMAKE_INSTALL_PREFIX=/usr/local/mysql
-DMYSQL_DATADIR=/data/mysql
-DSYSCONFDIR=/etc


默认编译的存储引擎包括：csv、myisam、myisammrg和heap。若要安装其它存储引擎，可以使用类似如下编译选项：
-DWITH_INNOBASE_STORAGE_ENGINE=1
-DWITH_ARCHIVE_STORAGE_ENGINE=1
-DWITH_BLACKHOLE_STORAGE_ENGINE=1
-DWITH_FEDERATED_STORAGE_ENGINE=1

若要明确指定不编译某存储引擎，可以使用类似如下的选项：
-DWITHOUT_<ENGINE>_STORAGE_ENGINE=1
比如：
-DWITHOUT_EXAMPLE_STORAGE_ENGINE=1
-DWITHOUT_FEDERATED_STORAGE_ENGINE=1
-DWITHOUT_PARTITION_STORAGE_ENGINE=1

如若要编译进其它功能，如SSL等，则可使用类似如下选项来实现编译时使用某库或不使用某库：
-DWITH_READLINE=1
-DWITH_SSL=system
-DWITH_ZLIB=system
-DWITH_LIBWRAP=0

其它常用的选项：
-DMYSQL_TCP_PORT=3306
-DMYSQL_UNIX_ADDR=/tmp/mysql.sock
-DENABLED_LOCAL_INFILE=1
-DEXTRA_CHARSETS=all
-DDEFAULT_CHARSET=utf8
-DDEFAULT_COLLATION=utf8_general_ci
-DWITH_DEBUG=0
-DENABLE_PROFILING=1



如果想清理此前的编译所生成的文件，则需要使用如下命令：
make clean
rm CMakeCache.txt


2、编译安装

# groupadd -r mysql
# useradd -g mysql -r -d /data/mydata mysql
# tar xf mysql-5.5.25a.tar.gz 
# cd mysql-5.5.25a
# cmake . -DCMAKE_INSTALL_PREFIX=/usr/local/mysql \
          -DMYSQL_DATADIR=/mydata/data \
          -DSYSCONFDIR=/etc \
		  -DWITH_INNOBASE_STORAGE_ENGINE=1 
          -DWITH_ARCHIVE_STORAGE_ENGINE=1 \
          -DWITH_BLACKHOLE_STORAGE_ENGINE=1 \
		  -DWITH_READLINE=1 \
		  -DWITH_SSL=system \
		  -DWITH_ZLIB=system \
		  -DWITH_LIBWRAP=0 \
		  -DMYSQL_UNIX_ADDR=/tmp/mysql.sock \
		  -DDEFAULT_CHARSET=utf8 \
          -DDEFAULT_COLLATION=utf8_general_ci
# make 
# make install

#chown -R :mysql ./
#scripts/mysql_install_db --user=mysql --datadir=mydata/data    初始化
#cp support-files/my-large.conf /etc/my.cnf
#cp support-files/mysql.server /etc/init.d/mysqld
启动mysqld

修改PATH，命令可执行。

>show engines ----查看安装的存储引擎，
修改cnf将data 添加到文件中，一定的。

删除用户不安全的，
drop user ''@'127.0.0.1'
drop user ''@'localhost.localdomain'
drop user 'root'@'::1'
修改密码

现在是用户密码链接，
如果不输入一些指令，在家目录下创建.my.cnf
[client]
user='root'
password='zxhost'
host='localhost'

MySQL用户密码修改：
1、# mysqladmin -u USERNAME -h HOSTNAME password 'NEW_PASS' -p
2、mysql> SET PASSWORD FOR 'USERNAME'@'HOST'=PASSWORD('new_pass'); 
3、mysql> UPDATE mysql.user SET PASSWORD=PASSWORD('new_pass') WHERE CONDITION;

MySQL客户端工具：
	mysql
	mysqldump
	mysqladmin
	mysqlcheck
	mysqlimport

	[client]  ------上面的工具都读取配置文件中这个区域，

	-u USERNAME
	-h HOST
	-p ''
	--protocol {tcp|socket|pipe|memory}
	--port PORT



MyISAM:
	每表三个文件：
		.frm: 表结构
		.MYD：表数据
		.MYI：表索引

InnoDB：
	所有表共享一个表空间文件；
	建议：每表一个独立的表空间文件；
		.frm: 表结构
		.ibd: 表空间（表数据和表索引）
		.db.opt:定义当前数据库的默认字符集语法。
[mysqld]		
innodb_file_per_table = 1		
重启mysqld,为每一个表打开一个表空间，

mysql> 

mysql 
	--user, -u
	--host, -h
	--password, -p
	--port
	--protocol
	--database DATABASE, -D   链接数据库，将某个库设置默认，

其它选项：



mysql>
	交互式模式
	批处理模式(脚本模式)
		mysql < init.sql

mysql>
	命令两类：
		客户端命令
		服务器语句：有语句结束符，默认;
			\d: 定义语句结束符
			//
    status 查看服务器状态，
	客户端命令：
		\c: 提前终止语句执行
		\g: 无论语句结束符是什么，直接将此语句送至服务器端执行；
		\G: 无论语句结束符是什么，直接将此语句送到服务器端执行，而且结果以竖排方式显示；
		\! COMMAND: 执行shell命令
		\W: 语句执行结束后显示警告信息；
		\#: 对新建的对象，支持补全功能；


mysql>
	->   语句没有结束
	'>
	">
	`> 符号没有完全，，符号的后一段。

补全：
	名称补全
	-A/--no-auto-rehash/--disable-auto-rebash.
	\# ,rehash 开启命令补全。


服务器端命令获取帮助：
	help KEYWORD

mysql --html /--xml 将查询内容复制到web页面中，显示就是HTML数据了。很有意思，很强大。

# mysqladmin [options] command [arg] [command [arg]] ...

# mysqladmin -uroot -p password 'NEW_PASS' 
    create DATABASE      创建
	drop DATABASE        删除
	ping                是否在线
	processlist          连接数线程列表
	status              服务器状态，
		--sleep N：显示频率
		--count N: 显示多个状态   ------------状态下的子选项。
	extended-status: 显示状态变量
	variables: 显示服务器变量
	flush-privileges: 让mysqld重读授权表, 等同于reload；
	flush-status: 重置大多数的服务器状态变量 -------有用。
	flush-logs: 二进制和中继日志滚动，错误日志不修改
	flush-hosts: 清除主机的内部信息，由于太多的链接错误导致无法登录了，
	flush-threads:重置线程缓存池。
	refresh: 相当于同时执行flush-hosts和flush-logs
	shutdown: 关闭mysql服务器进程
	version: 服务器版本及当前状态信息；

	start-slave: 启动复制，启动从服务器复制线程；
		SQL thread
		IO thread
	stop-slave: 关闭复制；