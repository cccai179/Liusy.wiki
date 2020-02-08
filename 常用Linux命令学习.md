# Docker
## 如何批量删除Docker中已经停止的容器
1. #删除所有未运行的容器（已经运行的删除不了，未运行的就一起被删除了）  
sudo docker rm $(sudo docker ps -a -q)
1. #根据容器的状态，删除Exited状态的容器  
sudo docker rm $(sudo docker ps -qf status=exited)

## 如何删除本地docker images镜像
1. 查看本地docker镜像  
sudo docker images
1. 删除docker镜像
sudo docker rmi dockerid
> 当有关联的docker容器时，无法删除；需要先删除docker容器

## Docker run 命令  
docker run ：创建一个新的容器并运行一个命令  
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]  
1. 使用docker镜像nginx:latest以后台模式启动一个容器,并将容器命名为mynginx。  
docker run --name mynginx -d nginx:latest  

1. 使用镜像nginx:latest以交互模式启动一个容器,在容器内执行/bin/bash命令。    
runoob@runoob:~$ docker run -it nginx:latest /bin/bash  
root@b8573233d675:/# 


# shell
## Linux查看用户列表
cat /etc/passwd 可以查看所有用户的列表  
cat /etc/group 查看用户组  
w 可以查看当前活跃的用户列表  

groups 查看当前登录用户的组内成员  
groups gliethttp 查看gliethttp用户所在的组,以及组内成员  
whoami 查看当前登录用户名  

一个简明的layout命令  
cat /etc/passwd|grep -v nologin|grep -v halt|grep -v shutdown|awk -F":" '{ print $1"|"$3"|"$4 }'|more  

## 添加用户：useradd    

-g：指定用户所属的用户组  
-G：指定用户所属的附加组  
-d：指定用户主目录，如果目录不存在，使用-m创建主目录  
-s：指定用户登录的壳牌，默认使用/斌/庆典，使用/ sbin目录/ nologin的，则不可登录系统  
-u：指定用户号  
-c：发表评论，指定描述信息  

## 删除用户和主目录、设置用户密码
1. userdel -r usertest
1. passwd username


## Linux向文件末尾追加命令

1. echo后边用单引号包围要添加的内容  
echo 'add content'**>>**/home/data/test.sh  
echo 'add content'**>**/home/data/test.sh
1. 注意：>> 是追加;：> 是删除原有内容，添加

## bash -c  
用法:bash -c "cmd string"  
通常使用shell去运行脚本，两种方法 bash xxx.sh，另外一种就是bash -c "cmd string"


