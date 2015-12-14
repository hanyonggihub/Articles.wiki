*ch的文档：安装docker：ch710798472.github.io/blog/edx/2015/11/26/docker-edx-install.html
ova安装：ch710798472.github.io/blog/edx/2015/11/12/cypress-ova-install.html
*种瓜的edx-platform版本的文件：git clone -b edx_cn/cypress_cn  https://github.com/easy-edx/edx-platform.git ~/edx-platform

*如果安装edx之后浏览器打开时页面css不正常，那就把tmp里的css文件拷贝到devstack/edx-platform/lms/static/css/ 目录里。

*加载别人的box需要考虑的问题：
http://stackoverflow.com/questions/22922891/vagrant-ssh-authentication-failure


*### 安装ova版的edx：
http://ch710798472.github.io/blog/edx/2015/11/12/cypress-ova-install.html
或者http://ichenfei.com/?p=38
*### 安装dock版的edx：
http://wwj718.github.io/edx-cypress-cn-install-and-use.html
*安装打包好的devstack的box：http://45.32.248.32/mooc_devstack.box

### Box的存储位置有：
http://45.32.248.32/       MT服务器
http://mirrors.edustack.org/
http://www.nlsde.buaa.edu.cn/~test/     北航自己的
http://mirrors.163.com/ubuntu-releases/
http://mirrors.163.com/ubuntu-releases/12.04/


*### edx的博客：http://wwj718.github.io/
*由于网络的原因，安装的过程中会失败，对于失败继续安装的话参考：http://datochan.me/2015/11/05/%E5%9F%BA%E4%BA%8Ecypress-devstack%E6%90%AD%E5%BB%BAOpenEDX%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83.html
（后面一串是：基于cypress-devstack搭建OpenEDX开发环境.html）
从上次是失败处重新执行需要安装ansible-playbook：
http://www.aikaiyuan.com/6299.html


### 安装前的准备：
### 1. 设置vpn
（http://jingyan.baidu.com/article/ca41422fecac111eae99eddf.html）
(http://www.nginx.cn/1596.html)linode-vpn
(http://my.oschina.net/denglz/blog/313858)  linode-vpn
(http://blog.sina.com.cn/s/blog_56ae1d580102v4tr.html)linode-vpn

行云：http://www.artlinker.net/       账号：1043399074   密码：hanyong
旗鱼：http://www.qiyuvpn.com/        账号：hanyonghan  密码：hanyong
PureVPN：enquiry@purevpn.com  或者
https://www.purevpn.com/refund-policy.php
IP:billing.purevpn.com/pptp_l2tp_hostname_list.php
   


User Name: purevpn0s1040010
Password:0tnmjgrd
速飞：http://hy.sfvpn.org/passwd       账号：hanyonghan   密码：hanyong
实验室代理：nlsdeproxy.cloudapp.net:18888
### 2. 设置显示器不关闭
### 3. 安装google浏览器
（https://www.google.com/intl/zh-CN/chrome/browser/desktop/index.html）


### 正式安装：
### 一、用户如何获得root权限
（http://www.360doc.com/content/14/1206/19/17673261_430872230.shtml
）：
1. 进入terminal
2. 输入sudo  passwd root   并设置密码，提示要你输入两次密码，自己设定密码，一定要记住，然后切换到root使用。

### 二、Ubuntu nfs 配置
（http://www.cnblogs.com/cardgames/p/4107860.html）
1. nfs server端的安装和配置
（1）安装nfs server
　　sudo apt-get install nfs-kernel-server nfs-common
（2）重启nfs server
     sudo service nfs-kernel-server restart
（3）设置nfs共享目录
　　　sudo vim /etc/exports
　　　//在文件末尾添加一行
　　　/path-to-share *(rw,sync，no_subtree_check)   //path-to-share是要共享的目录，根据自己情况修改
　　　修改完成后，重启nfs server 即可，方法见（2）！
2. nfs client端安装和配置
（1）安装nfs client
　　sudo apt-get install nfs-common
（2）查看nfs server上共享的目录
 　　showmount -e 192.168.xx.xx
（3）创建共享挂载点，并执行挂载
　　mkdir /path-to-mount
　　mount -t nfs 192.168.xx.xx:/path-to-share /path-to-mount
（4）修改/etc/fstab文件
 　  192.168.35.17:/data3/nfsroot/data3/nfsroot nfs defaults 0 0
3. 在共享目录下创建一个文件，看看另外一端能不能看到。

### 三、Ubuntu 12.04 下安装 VirtualBox
（http://www.360doc.com/content/13/1018/14/14187254_322342479.shtml）
1.下面就开始正式安装 VitrualBox 的步骤了：
　(1)、打开终端(即 terminal，快捷键为 Ctrl+Alt+T)，输入以下代码：
    sudo gedit /etc/apt/sources.list
回车，然后输入电脑账户密码，再回车。在弹出的 gedit 编辑器窗口 sources.list 文件的末尾处加入软件源，要添加的内容如下：
    deb http://download.virtualbox.org/virtualbox/debian precise contrib
添加完成后，保存，退出 sources.list 文件。
(2)、再在终端内输入如下代码以导入公钥：
     wget -q http://download.virtualbox.org/virtualbox/debian/oracle_vbox.asc -O- | sudo apt-key add -
回车，等待(视网络状况而定)。

　(3)、等终端内容跳动，等待输入时，输入以下代码以更新源（一定要更新源，不然即使安装了 VirtualBox 也无法使用）：
     sudo apt-get update
回车，等待。
　(4)、cd virtualbox存放目录，然后输入以下代码进行安装：
      sudo dpkg -i virtualbox-4.2_4.2.4-81684~Ubuntu~precise_i386.deb
或
      sudo dpkg --install virtualbox-4.2_4.2.4-81684~Ubuntu~precise_i386.deb
回车，输入密码后，等待安装结束
注意：如果需要安装libvpx1，则使用如下命令：
sudo apt-get install libvpx1

	（5）、安装 VirtualBox 扩展包
（http://www.51ou.com/browse/VirtualBox/58260.html）：
VBoxManage extpack install Oracle_VM_VirtualBox_Extension_Pack-4.3.12-93733.vbox-extpack
或者找到扩展包，双击扩展包，则系统自动调用 VirtualBox 进行安装(如果没有安装 VirtualBox，则无法安装)。

### 四、安装vagrant（http://my.oschina.net/frostz/blog/212439）
1. vagrant是ruby开发的,先装sudo apt-get install ruby rubygems
2. 然后上vagrant官网下载deb包，sudo dpkg -i vagrant_1.6.3_x86_64.deb

### 五、安装edx
（https://github.com/edx/configuration/wiki/edX-Developer-Stack#pre-requisites）




注意：
1.执行vagrant up时输入  sudo vagrant up  

2.如果出现安装ruby1.9.3，则访问http://www.xuebuyuan.com/1303770.html  
 

https://github.com/edx/configuration/wiki/edX-Developer-Stack
按上面的步骤安装，在执行完中间的步骤
curl -L https://raw.githubusercontent.com/edx/configuration/master/vagrant/release/devstack/Vagrantfile > Vagrantfile 
之后，编辑一下Vagrantfile文件，把里面的
http://files.edx.org/vagrant-images/
换成 
http://www.nlsde.buaa.edu.cn/~test/vagrant-images_
或者http://mirrors.edustack.org/
然后再执行后面的步骤

（http://mirrors.edustack.org/）  
3.如果需要安装网卡，则（http://www.cnblogs.com/Sophiawow/p/3654120.html）  
（1） 点击下载e1000e（https://downloadcenter.intel.com/download/15817）  
（2） 安装：  
      tar -zxvf e1000e-3.0.4.tar.gz  //(写这篇文章时的版本)  
      cd e1000e-3.0.4/src  
      make install //这将文件安装到/lib/modules/'uname -r'/kernel/drivers/net/e1000e/e1000e.[k]o不同版本的linux安装的位置可能不同  
      modprobe e1000e  
      insmod /lib/modules/'uname -r'/kernel/drivers/net/e1000e/e1000e.ko其中uname -r 为内核版本，命令中可以直接这样打，也可以事先查看，用实际的版本号代替，然后运行到这里就可以了。  
     重启，关机后开机等，还都能连上，说明成功了---------受了好多次教训之后的“遗留症”=_=  
### 六、安装pycharm
http://www.cnblogs.com/zhcncn/p/4027025.html








