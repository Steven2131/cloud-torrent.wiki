# 安装vsftpd
> apt install vsftpd

检验是否安装成功：
> service vsftpd restart

得到命令行反馈：
```
vsftpd stop/waiting 
vsftpd start/running, process 3559
```
成功
# 以Cloud Torrent下载目录作为用户主目录
Cloud Torrent下载目录位于：/root/downloads/···（网上有些教程说是/etc/cloudtorrent/downloads）
> useradd -d /root/downloads -s /bin/bash uftp

参数解释：
```
-D, --defaults                print or change default useradd configuration
-s, --shell SHELL             login shell of the new account
```
用户新建成功

> passwd uftp

设置uftp用户的密码-->回车-->输入两次密码-->回车-->密码设置成功。

命令行反馈：
```
Enter new UNIX password:
Retype new UNIX password:
passwd: password updated successfully
```
# 设置uftp目录的权限
为方便直接使用 
> chmod 777 /root/downloads
命令将权限设置为777，当然可以根据自己需求进行设置。

附[常见的权限表示形式](https://blog.csdn.net/u013197629/article/details/73608613)：
```
-rw------- (600)   只有拥有者有读写权限。
-rw-r--r-- (644)   只有拥有者有读写权限；而属组用户和其他用户只有读权限。
-rwx------ (700)   只有拥有者有读、写、执行权限。
-rwxr-xr-x (755)   拥有者有读、写、执行权限；而属组用户和其他用户只有读、执行权限。
-rwx--x--x (711)   拥有者有读、写、执行权限；而属组用户和其他用户只有执行权限。
-rw-rw-rw- (666)   所有用户都有文件读、写权限。
-rwxrwxrwx (777)   所有用户都有读、写、执行权限。
```
# 修改/etc/vsftpd.conf配置文件
> vi /etc/vsftpd.conf

将配置文件中”anonymous_enable=YES “改为 “anonymous_enable=NO”（是否允许匿名ftp，若不允许选NO）

取消如下配置前的注释符号：

local_enable=YES（是否允许本地用户登录）

write_enable=YES（是否允许本地用户写的权限）

chroot_local_user=YES（是否将所有用户限制在主目录）

chroot_list_enable=YES（是否启动限制用户的名单）

chroot_list_file=/etc/vsftpd.chroot_list（可在文件中设置多个账号）

# 测试ftp

方法一：在浏览器中输入ftp://localhost，网页登录。

方法二：在终端中输入ftp localhost，然后输入用户名与密码实现登录。

如果登录ftp总是出现密码错误，可以将/etc/vsftpd.conf配置文件的pam_service_name=vsftpd改为pam_service_name=ftp，即可解决。



安装中出现过的问题：

在登录客户端的时候出现500 OOPS: could not read chroot() list file:/etc/vsftpd.chroot_list

这是我们在etc下缺少vsftpd.chroot_list文件，我们通过在etc目录下vi vsftpd.chroot_list创建该文件即可。

在登录客户端的时候出现500 OOPS: vsftpd: refusing to run with writable root inside chroot ()

这是因为我们在创建完vsftpd.chroot_list文件后，没有在该文件中加入我们的用户添加用户例如uftp即可。



# 卸载vsftpd

查看当前服务器中的vsftpd

rpm -qa|grep vsftpd

例如结果为：vsftpd-2.2.2-13.el6_6.1.x86_64

执行卸载

rpm -e vsftpd-2.2.2-13.el6_6.1.x86_64

返回：卸载时自动备份vsftp的用户列表文件

warning: /etc/vsftpd/vsftpd.conf saved as /etc/vsftpd/vsftpd.conf.rpmsave

warning: /etc/vsftpd/user_list saved as /etc/vsftpd/user_list.rpmsave

删除上面的文件

rm -rf /etc/vsftpd

查看vsftpd是否还在开机启动项中

chkconfig --list

查看vsftpd运行状态

service vsftpd status

返回：vsftpd: unrecognized service（无法识别vsftpd，说明卸载了vsftpd了）

# 附[参考来源](https://blog.csdn.net/w410589502/article/details/51556362)