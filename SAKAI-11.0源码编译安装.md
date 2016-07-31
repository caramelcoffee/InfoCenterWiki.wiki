### 0 安装环境
操作系统：centos 7 

Mysql 源码版本：mysql-5.7.9

JDK版本：1.8

Tomcat版本：apache-tomcat-8.0.33

Maven版本：apache-maven-3.3.9

### 1 下载源码
https://github.com/sakaiproject/sakai/tree/11.0
### 2 JDK安装
#### 2.1 rpm方式安装
    [root@localhost ~]# rpm -ivh jdk-7u25-linux-i586.rpm
JDK默认安装在/usr/java中。
#### 2.2 配置环境变量
     vi + /etc/profile
向文件里面追加以下内容：

    JAVA_HOME=/usr/java/jdk1.8.0_77
    JRE_HOME=/usr/java/jdk1.8.0_77/jre
    PATH=$PATH:$JAVA_HOME/bin:$JRE_HOME/bin
    CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar:$JRE_HOME/lib
    export JAVA_HOME JRE_HOME PATH CLASSPATH

使修改生效

    [root@admin local]# source /etc/profile   //使修改立即生效 
    [root@admin local]# echo $PATH   //查看PATH值

查看系统环境状态

    [root@admin ~]# echo $PATH
    /usr/local/cmake/bin:/usr/lib64/qt-3.3/bin:/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin:/usr/java/jdk1.8.0_77/bin:/usr/java/jdk1.8.0_77/jre/bin:/root/bin

### 3 Tomcat安装配置
    
    cd /usr/local
    tar xzvf apache-tomcat-8.0.33.tar.gz
### 4 Maven安装
4.1 进入下载文件夹，找到下载的文件，运行如下命令解压

    tar -xvf  apache-maven-3.3.9-bin.tar.gz

解压后的文件夹名为apache-maven-3.3.9

4.2 使用mv命令将apache-maven-3.3.9文件夹拷贝到自己指定的文件夹，比如/usr/local/下

    mv -rf apache-maven-3.3.9 /usr/local/

4.3 配置环境变量，编辑/etc/profile文件，添加如下代码

    MAVEN_HOME=/usr/local/apache-maven-3.3.9
    export MAVEN_HOME
    export PATH=${PATH}:${MAVEN_HOME}/bin

4.4 保存文件，并运行如下命令使环境变量生效
    
    source /etc/profile

4.5 在控制台输入如下命令，如果能看到Maven相关版本信息，则说明Maven已经安装成功

    mvn -v

### 4 Mysql编译安装
####4.1 安装依赖包

    yum -y install gcc gcc-c++ ncurses ncurses-devel cmake

####4.2 下载源码包

    cd /usr/local/source
    wget http://downloads.sourceforge.net/project/boost/boost/1.59.0/boost_1_59_0.tar.gz
    wget http://cdn.mysql.com/Downloads/MySQL-5.7/mysql-5.7.9.tar.gz

####4.3 生成mysql用户及用户组

    groupadd mysql
    useradd -r -g mysql mysql

####4.4 编译&安装

`tar xzf boost_1_59_0.tar.gz`

`tar xzf mysql-5.7.9.tar.gz`

`mkdir -p /data/mysql`

`cd mysql-5.7.9`

`cmake . -DCMAKE_INSTALL_PREFIX=/usr/local/mysql 
-DMYSQL_DATADIR=/data/mysql 
-DDOWNLOAD_BOOST=1
-DWITH_BOOST=../boost_1_59_0
-DSYSCONFDIR=/etc
-DWITH_INNOBASE_STORAGE_ENGINE=1
-DWITH_PARTITION_STORAGE_ENGINE=1
-DWITH_FEDERATED_STORAGE_ENGINE=1
-DWITH_BLACKHOLE_STORAGE_ENGINE=1
-DWITH_MYISAM_STORAGE_ENGINE=1 
-DENABLED_LOCAL_INFILE=1 
-DENABLE_DTRACE=0 
-DDEFAULT_CHARSET=utf8mb4 
-DDEFAULT_COLLATION=utf8mb4_general_ci 
-DWITH_EMBEDDED_SERVER=1`

`make`

`make install`

####4.5 启动脚本，设置开机自启动

`cp /usr/local/mysql/support-files/mysql.server /etc/init.d/mysqld`

`chmod +x /etc/init.d/mysqld`

`chkconfig --add mysqld`

`chkconfig mysqld on`

####4.6 配置mysql的/etc/my.cnf

    [client]
    port = 3306
    socket = /tmp/mysql.sock
    default-character-set = utf8mb4
 
    [mysqld]
    port = 3306
    socket = /tmp/mysql.sock
    basedir = /usr/local/mysql
    datadir = /data/mysql
    pid-file = /data/mysql/mysql.pid
    user = mysql
    bind-address = 0.0.0.0
    server-id = 1
 
    init-connect = 'SET NAMES utf8mb4'
    character-set-server = utf8mb4
 
    #skip-name-resolve
    #skip-networking
    back_log = 300
 
    max_connections = 1000
    max_connect_errors = 6000
    open_files_limit = 65535
    table_open_cache = 128
    max_allowed_packet = 4M
    binlog_cache_size = 1M
    max_heap_table_size = 8M
    tmp_table_size = 16M
 
    read_buffer_size = 2M
    read_rnd_buffer_size = 8M
    sort_buffer_size = 8M
    join_buffer_size = 8M
    key_buffer_size = 4M
    thread_cache_size = 8
    query_cache_type = 1
    query_cache_size = 8M
    query_cache_limit = 2M
    ft_min_word_len = 4
 
    log_bin = mysql-bin
    binlog_format = mixed
    expire_logs_days = 30
 
    log_error = /data/mysql/mysql-error.log
    slow_query_log = 1
    long_query_time = 1
    slow_query_log_file = /data/mysql/mysql-slow.log
 
    performance_schema = 0
    explicit_defaults_for_timestamp
 
    #lower_case_table_names = 1
 
    skip-external-locking
 
    default_storage_engine = InnoDB
    #default-storage-engine = MyISAM
    innodb_file_per_table = 1
    innodb_open_files = 500
    innodb_buffer_pool_size = 64M
    innodb_write_io_threads = 4
    innodb_read_io_threads = 4
    innodb_thread_concurrency = 0
    innodb_purge_threads = 1
    innodb_flush_log_at_trx_commit = 2
    innodb_log_buffer_size = 2M
    innodb_log_file_size = 32M
    innodb_log_files_in_group = 3
    innodb_max_dirty_pages_pct = 90
    innodb_lock_wait_timeout = 120
 
    bulk_insert_buffer_size = 8M
    myisam_sort_buffer_size = 8M
    myisam_max_sort_file_size = 10G
    myisam_repair_threads = 1
 
    interactive_timeout = 28800
    wait_timeout = 28800
 
    [mysqldump]
    quick
    max_allowed_packet = 16M
 
    [myisamchk]
    key_buffer_size = 8M
    sort_buffer_size = 8M
    read_buffer = 4M
    write_buffer = 4M

####4.7 初始化数据库

    /usr/local/mysql/bin/mysqld --initialize-insecure --user=mysql --basedir=/usr/local/mysql --datadir=/data/mysql

####4.8 启动数据库

    service mysqld start

####4.9 设置root密码

    /usr/local/mysql/bin/mysql -e "grant all privileges on *.* to root@'127.0.0.1' identified by \"password\" with grant option;"
    /usr/local/mysql/bin/mysql -e "grant all privileges on *.* to root@'localhost' identified by \"password\" with grant option;"

####4.10 开放防火墙端口
    firewall-cmd --zone=public --add-port=80/tcp --permanent #开放指定端口  
    firewall-cmd --zone=public --add-port=3306/tcp --permanent
    systemctl stop firewalld.service #重启防火墙 
    systemctl start firewalld.service  

####4.11 如何设置远程登录MySQL?

    grant all on yourdb.* to yourUsername@yourHost identified by "yourPassword" with grant option;
    flush privileges;

####4.12 如何修改root密码？

    use mysql;
    update user set authentication_string=password('新密码') where user='root';
    flush privileges;

###5 编译运行
    mvn clean install sakai:deploy -Dmaven.tomcat.home=/path/to/your/tomcat -Dmaven.test.skip=true

###6 配置/运行Sakai

####6.1 增加首页自动跳转页面

在%TOMCAT_HOME%/webapps目录下创建ROOT目录（注意大小写），然后在ROOT目录下创建文件index.html，内容如下：

`<html>
<head>
  <title>Redirecting to /portal</title>
  <meta http-equiv="Refresh" content="0:URL=/portal">
</head>
<body bgcolor="#ffffff" onLoad="javascript:window.location='/portal';">
  <div style="margin:18px;width:288px;background-color:#cccc99;padding:18px;border:thin solid #666600;text-align:justify">
  <p style="margin-top:0px">
    You are being redirected to the Sakai portal. If you are not automatically redirected, use the link below to continue: <br/>
    <a href="/portal">Take me to the Sakai portal</a>
  </p>
</body>
</html>`


####6.2 增加setenv.bat/setenv.sh来设定Tomcat运行参数

Tomcat 8 Mac/Linux：

    export JAVA_OPTS="-server -Xmx1028m -XX:MaxMetaspaceSize=512m -Dorg.apache.jasper.compiler.Parser.STRICT_QUOTE_ESCAPING=false -Djava.awt.headless=true -Dcom.sun.management.jmxremote"


Tomcat 8 Windows：

    set JAVA_HOME=C:\Program Files\Java\jdk1.8.0_91
    set JAVA_OPTS=-server -Xmx1028m -XX:MaxMetaspaceSize=512m -Dorg.apache.jasper.compiler.Parser.STRICT_QUOTE_ESCAPING=false -Djava.awt.headless=true -Dcom.sun.management.jmxremote -Dfile.encoding=utf-8 -Dsun.jnu.encoding=utf-8
    set CATALINA_HOME=C:\dev_env\dev_tools\apache-tomcat-8.0.33


####6.3 配置mysql驱动

从MySQL官方网站上下载最新的MySQL JDBC库，下载的文件解压缩后可以得到mysql-connector-java-5.1.xx-bin.jar这个文件，将此文件复制到%TOMCAT_HOME%/common/lib目录下，编辑conf/catalina.properties下的common.loader=，在末尾添加

    ,"${catalina.base}/common/classes/","${catalina.base}/common/lib/*.jar"

下载地址：http://dev.mysql.com/get/Downloads/Connector-J/mysql-connector-java-5.1.39.tar.gz

####6.4 修改server.xml
修改%TOMCAT_HOME%/conf/server.xml，增加对于GET方法的UTF-8字符支持

将

`<Connector port="8080" protocol="HTTP/1.1" 
           connectionTimeout="20000" 
           redirectPort="8443" />`

修改为：

`<Connector port="8080" protocol="HTTP/1.1" URIEncoding="UTF-8" 
           connectionTimeout="20000" 
           redirectPort="8443" />`

####6.5 配置sakai.properties

在%TOMCAT_HOME%下创建sakai目录，然后在%TOMCAT_HOME%/sakai目录下创建sakai.properties文件
在sakai.properties文件中加入以下内容：

`# MySQL settings - make sure to alter as appropriate
vendor@org.sakaiproject.db.api.SqlService=mysql
driverClassName@javax.sql.BaseDataSource=com.mysql.jdbc.Driver
hibernate.dialect=org.hibernate.dialect.MySQLDialect
url@javax.sql.BaseDataSource=jdbc:mysql://127.0.0.1:3306/sakai?useUnicode=true&characterEncoding=UTF-8
validationQuery@javax.sql.BaseDataSource=show variables like 'version'
defaultTransactionIsolationString@javax.sql.BaseDataSource=TRANSACTION_READ_COMMITTED
username@javax.sql.BaseDataSource=sakai
password@javax.sql.BaseDataSource=********`

####6.6 运行sakai

Tomcat 8 Mac/Linux：

`cd apache-tomcat-8.0.33/bin
export JAVA_OPTS="-server -Xmx1028m -XX:MaxMetaspaceSize=512m -Dorg.apache.jasper.compiler.Parser.STRICT_QUOTE_ESCAPING=false -Djava.awt.headless=true -Dcom.sun.management.jmxremote"`

Tomcat 8 Windows:

在%TOMCAT_HOME%/bin目录下，运行

    startup.bat

注：apache-tomcat-8.0.36运行sakai11,会扫描%TOMCAT_HOME%/lib下不存在的jar包


![](http://pan.baidu.com/s/1nuCAFtn)

解决方案：

跳过test的jar包

    tomcat.util.scan.StandardJarScanFilter.jarsToSkip=*.jar


参考资料：https://confluence.sakaiproject.org/pages/viewpage.action?pageId=75667828