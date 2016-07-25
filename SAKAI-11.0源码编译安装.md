### 1.下载源码
https://github.com/sakaiproject/sakai/tree/11.0
### 2.JDK安装
#### 2.1 rpm方式安装
    [root@localhost ~]# rpm -ivh jdk-7u25-linux-i586.rpm
JDK默认安装在/usr/java中。
#### 2.2配置环境变量
修改系统环境变量文件
     vi + /etc/profile
向文件里面追加以下内容：
    JAVA_HOME=/usr/java/jdk1.7.0_25
    JRE_HOME=/usr/java/jdk1.7.0_25/jre
    PATH=$PATH:$JAVA_HOME/bin:$JRE_HOME/bin
    CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar:$JRE_HOME/lib
    export JAVA_HOME JRE_HOME PATH CLASSPATH
使修改生效
    [root@admin local]# source /etc/profile   //使修改立即生效 
    [root@admin local]#        echo $PATH   //查看PATH值
查看系统环境状态
    [root@admin ~]# echo $PATH
    /usr/local/cmake/bin:/usr/lib64/qt-3.3/bin:/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin:/usr/java/jdk1.7.0_25/bin:/usr/java/jdk1.7.0_25/jre/bin:/root/bin
### 3.Tomcat安装配置
https://confluence.sakaiproject.org/pages/viewpage.action?pageId=75667828
### 4.Mysql编译安装

