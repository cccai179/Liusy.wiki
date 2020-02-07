# Docker
## 如何批量删除Docker中已经停止的容器
1. #删除所有未运行的容器（已经运行的删除不了，未运行的就一起被删除了）  
sudo docker rm $(sudo docker ps -a -q)
1. #根据容器的状态，删除Exited状态的容器  
sudo docker rm $(sudo docker ps -qf status=exited)

# shell
## Linux向文件末尾追加命令

1. echo后边用单引号包围要添加的内容  
echo 'add content'**>>**/home/data/test.sh  
echo 'add content'**>**/home/data/test.sh
1. 注意：>> 是追加;：> 是删除原有内容，添加

