#How to install desktop for server or command 
`sudo apt-get install x-window-system-core #安装x-windows的基础`<br/>
`sudo apt-get install gdm #安装登录管理器， 还可以为kdm/xdm 在安装的时候有一个选择gdm or lightdm，如果对lightdm比较熟悉建议选择这个方便修改登录账户`<br/>
`sudo apt-get install ubuntu-desktop #安装Ubuntu的桌面， 还可以是kubuntu-desktop or xubuntu-desktop`<br/>
`sudo apt-get install gnome-core #安装GNOME的一些基础`
安装完以上步骤之后，可以直接reboot机器，此时应该会直接进入到界面登录。
#How to change the different users for login
`vim /etc/lightdm/lightdm.conf`<br/>
ADD<br/>
`greeter-show-manual-login=true`