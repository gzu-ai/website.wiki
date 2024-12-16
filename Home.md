# OKRR网站技术记录文档
## 0. 重要事项或者待办事项
* 网站持有者wys，更改端口安全组需微信扫描。
*	招募前端设计，文本人员，建议女同事，多维度看待问题。
*	请各位将初始密码修改。
*	待网站基本完工，可以尝试脚本做到自动备份到百度网盘，建议一周一次。
*	待网站基本完工，可以尝试脚本做到自动系统重启，建议一月一次
*	待网站基本完工，可以尝试脚本做到自动httpd或者ngnix重启，建议一周一次
*	后台登录权限： wys, gopher, hhb, jyt, xzt, mr
*	端口22转58769(待定)
*	端口80留用主网页
*	网站性能2核2g，带宽3mb，无法支撑运算功能
*	ip: 119.45.23.41 omega-kr.com.cn
*	2024.11.25 zx执行网站安全建设，分组/登录/等
*	数据库可根据需求自行安装，或提出要求 （前后端同事）
*	Httpd或者nginx功能请自行安装，或提出要求（前后端同事）
*	fail2ban请周期监控数据，建议一个月一次
*	ftp仅安装，vsftpd作为服务器主模块，功能未测试，如需使用，可以尝试并讨论
*	因硬件条件所限，请不要尝试X11 forward，应该不会有显示。
*	此服务器不建议配置自动系统更新
* 请不要在本服务器上安装python或者java，除非必要，如一定需要，请反向穿刺。
*	未对磁盘应用进行管制，请谨慎使用空间分配。
### 0.1 测试项目
*	fail2ban 测试通过（24.11.26 zx）
*	stp 未测试
## 1.	修改Root密码与登录权限
Discipline#3387
PermintRootLogin no
## 2.	apt update && apt upgrade && apt autoclean

## 3.	关闭ping功能，隐藏扫描（未成功）
修改sysctl.conf 加入禁止扫描语句并未能阻止扫描，甚至机器重启时，外部ping也可以有回复。

## 4.	字体(有需要可以自行安装)
安装了fonts-wqy*

fc-list :lang=zh-cn 
 ![fc-list](images/fc-list.png)

## 5. 时区正常，安装同步chrony
  ![chrony](images/chrony.png)
  ![chrony1](images/chrony1.png)
推荐：可以执行周期性的任务，例如自动清理网站内存，保证网站长久稳定。


## 6.	fail2ban模块
防止多次饱和攻击
  ![fail2ban](images/fail2ban.png)
 

（测试）调整为1分钟之内错误5次，将会被ban ip 一小时。（通过）
将配置改为1分钟内10次输入错误，ban ip 一小时。
注：内网ip共享错误次数。
 ![fail2ban1](images/fail2ban1.png)
 

## 7.	ftp vsftpd
root@VM-0-4-ubuntu:/home/gopher# apt install vsftpd ftp
启用了ftp白名单模式，白名单文件位于/etc/chroot_list

## 8. 安装 docker（）

# 版本：1.24.1126
* 1.	网站服务器购买，腾讯云 5年，基本配置2核2GB，3mb带宽，50GB。
* 2.	域名 omega-kr.com.cn 认证购买中。
* 3.	服务器版本 Ubuntu 22.04 LTS，未有更高级升级。
* 4.	基础服务，如中文字体 wqy，fail2ban, vsftpd等安装。
* 5.	时间同步完成。
* 6.	测试不完全，仅通过fail2ban测试。
* 7.	未安装网络服务如 httpd, nginx等。
* 8.	未安装功能模块，如python，java等。
* 9.	需完成GUI界面，招募文书设计人员等。

# 版本：X.XX.XXXX(大版本号.年份.月日)
