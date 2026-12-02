# V2ray搭建教程，vps搭建v2ray方法，vpn搭建v2ray 一键搭建代码
视频教程：▶ https://youtu.be/T5ZIAU9K2Do

### 搭建步骤：
### 1、Vultr注册账号：https://www.vultr.com/?ref=9827682
### 2、选择VPS服务器
### 3、打开搭建工具 FinalShell
FinalShell：[点击下载>>](https://kjfx.lanzoui.com/iqm6Uosbzha)
备用下载（含MAC版）：[点击下载>>](http://www.hostbuf.com/t/988.html)
### 4、V2ray一键安装代码

    bash <(curl -s -L https://git.io/v2ray-setup.sh)

**放行端口**

    iptables -I INPUT -p tcp --dport 8080 -j ACCEPT

**BBR加速**

    echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
    echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
    sysctl -p

### 5、科学上网软件下载：
Windows（v2rayN）：[点击下载>>](https://github.com/2dust/v2rayN/releases/latest/download/v2rayN-windows-64.zip)<br>
MAC（v2rayN）：[点击下载>>](https://github.com/2dust/v2rayN/releases/latest)<br>
Android（v2rayNG）：[点击下载>>](https://github.com/2dust/v2rayNG/releases/download/2.3.15/v2rayNG_2.3.15_arm64-v8a.apk)<br>
IOS（shadowrocket）：https://github.com/ttcn/AppleID
