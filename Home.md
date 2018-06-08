参考：[Cloud Torrent - 架设远程Torrent（BT种子/磁力链接）客户端](https://onebox.site/archives/268.html)
# 安装方式一（尝试失败）
小白一枚，从[cloud-torrent](https://github.com/jpillora/cloud-torrent) fork过来纯粹为了记录自己的学习过程。
## 安装
我用的digital ocean最便宜的vps，用的ubuntu，所以安装很简单，root身份或sudo运行：
> curl https://i.jpillora.com/cloud-torrent! | bash

命令解释：把二进制文件放在/usr/local/bin目录下，然后给可执行权限。

然后命令行给出的反馈信息是：
> Installing jpillora/cloud-torrent 0.8.25...
######################################################################## 100.0% 

>  Installed at /usr/local/bin/cloud-torrent

## 设置Auto Run on Reboot（尝试失败）
1. Create a new service file:
> vi /usr/lib/systemd/system/cloud-torrent.service

-- INSERT --
> i

```
[Unit]
Description=cloud-torrent

[Service]
WorkingDirectory=/root/
ExecStart=/usr/local/bin/cloud-torrent --port 8080 --config-path /root/cloud-torrent.json --title "Cloud Torrent" --log --auth "user:password"
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```
> ESC

> :wq ENTER

# 安装方式二（成功）

一键安装Docker：
```
curl -sSL https://get.docker.com/ | sh
```
然后再执行下面命令运行即可：
```
docker run --name ct -d -p 8080:63000 \
  --restart always \
  -v /root/downloads:/downloads \
  jpillora/cloud-torrent --port 63000
```
浏览器中打开IP OR DOMAIN:8080即可。

