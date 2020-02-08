## chown -R
-R：对目前目录下的所有档案与子目录进行相同的拥有者变更(即以递回的方式逐个变更)  
chown -R jovyan ./CFDWind


## mkdir
* mkdir ： 如果存在上级目录不存在的情况，会无法创建下级目录, 会提出ERROR
* mkdir -p ：递归创建目录，即使上级目录不存在，会按目录层级自动创建目录

## Linux shell中2>&1的含义解释 
### A.首先了解下1和2在Linux中代表什么
在Linux系统中0 1 2是一个文件描述符
* 标准输入(stdin)	0	< 或 <<
* 标准输出(stdout)	1	>, >>, 1> 或 1>>
* 标准错误输出(stderr)	2	2> 或 2>>

我们平时使用的：  
echo "hello" > t.log  
其实也可以写成：  
echo "hello" 1> t.log

### 关于2>&1的含义
nohup java -jar app.jar >log 2>&1  
为什么2>&1一定要写到>log后面，才表示标准错误输出和标准输出都定向到log中？  

我们不妨把1和2都理解是一个指针,然后来看上面的语句就是这样的：  
本来1----->屏幕 （1指向屏幕  
执行>log后， 1----->log (1指向log)  
执行2>&1后， 2----->1 (2指向1，而1指向log,因此2也指向了log)  

有简写方式：&>log  
比如上面小节中的写法就可以简写为：  
nohup java -jar app.jar &>log &





## root权限下sudo vim /etc/sudoers提示权限不足
sudo chmod +x /etc/sudoers
sudo chmod +w /etc/sudoers

## ubuntu默认root密码
* 安装完Ubuntu后忽然意识到没有设置root密码，不知道密码自然就无法进入根用户下。到网上搜了一下，原来是这麽回事。Ubuntu的默认root密码是随机的，即每次开机都有一个新的root密码。我们可以在终端输入命令 sudo passwd，然后输入当前用户的密码，enter，终端会提示我们输入新的密码并确认，此时的密码就是root新密码。修改成功后，输入命令 su root，再输入新的密码就ok了。【转】
* 更方便进入root用户的方法：sudo -s

## 不在 sudoers 文件中。此事将被报告
使用su命令，切换到root账号，然后再调用visudo命令来添加账号。 visudo  
命令调出的vim编辑窗口中，找到如下行：root    ALL=(ALL:ALL) ALL  
在下面添加你自己的账号，后面部分和root一样即可。


## Linux下如何切换用户 
1.   切换用户的命令为：su username  
1.  从普通用户切换到root用户，还可以使用命令：sudo su  
1. 在终端输入exit或logout或使用快捷方式ctrl+d，可以退回到原来用户，其实ctrl+d也是执行的exit命令  
1. $表示普通用户
1. #表示超级用户，也就是root用户

## su username 与 su - username 的区别
1. su username ,切换用户后，不改变原用户的工作目录，及其他环境变量目录
1. su - username ,切换用户后，同时切换到新用户的工作环境中
1. env 查看环境变量可以看出显著区别，另外PATH变量在第一种方式切换用户后，都会变成PATH=/sbin:/bin:/usr/sbin:/usr/bin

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


