## Linux下如何切换用户 
1.   切换用户的命令为：su username  
1.  从普通用户切换到root用户，还可以使用命令：sudo su  
1. 在终端输入exit或logout或使用快捷方式ctrl+d，可以退回到原来用户，其实ctrl+d也是执行的exit命令  
1. $表示普通用户
1. #表示超级用户，也就是root用户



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


