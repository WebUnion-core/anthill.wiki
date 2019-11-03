应用安装位置：`/opt/software`；  
安装包放置位置：`/usr/local/src`；  
创建各自的根目录(建议用下划线开头)：`mkdir /usr/local/src/_wjt20`；  

使用yum下载依赖：`yum --installroot=/opt/software/git --releasever=/ install git`；  

查看端口进程：`netstat -tulp|grep 6379`；  

修改环境变量配置文件：`vi /etc/profile`；  
在指定位置添加如：`export PATH="$PATH:/opt/software/nodejs/bin"`；  

git安装流程(其他应用的安装方式可参考此流程)：  
1. 进入安装包存放位置：`cd /usr/local/src`；  
2. 网络下载源码包：`wget https://github.com/git/git/archive/v2.24.0-rc2.tar.gz`；  
3. 重命名下载文件(非必需操作)：`mv v2.24.0-rc2.tar.gz git.v2.24.0-rc2.tar.gz`；  
4. 解压操作：`tar zxvf git.v2.24.0-rc2.tar.gz`；  
5. 进入目录：`cd ./git-2.24.0-rc2/`；  
6. 编译下载到安装位置：`make prefix=/opt/software/git install`；  
7. 退回目录：`cd ./..`；  
8. 删除解压文件：`rm -rf ./git-2.24.0-rc2/`；  