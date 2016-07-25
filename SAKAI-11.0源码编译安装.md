### 1.下载源码
https://github.com/sakaiproject/sakai/tree/11.0
### 2.JDK安装
#### 2.1 rpm方式安装
    [root@localhost ~]# rpm -ivh jdk-7u25-linux-i586.rpm
JDK默认安装在/usr/java中。
#### 2.2配置环境变量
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
### 4.Maven安装
4.1 进入下载文件夹，找到下载的文件，运行如下命令解压

    tar -xvf  apache-maven-3.3.9-bin.tar.gz

解压后的文件夹名为apache-maven-3.3.9

4.2 使用mv命令将apache-maven-3.3.9文件夹拷贝到自己指定的文件夹，比如/usr/local/下

    mv -rf apache-maven-3.0.3 /usr/local/

4.3 配置环境变量，编辑/etc/profile文件，添加如下代码

    MAVEN_HOME=/usr/local/apache-maven-3.3.9
    export MAVEN_HOME
    export PATH=${PATH}:${MAVEN_HOME}/bin

4.4 保存文件，并运行如下命令使环境变量生效
    
    source /etc/profile

4.5 在控制台输入如下命令，如果能看到Maven相关版本信息，则说明Maven已经安装成功

    mvn -v
### 4.Mysql编译安装

