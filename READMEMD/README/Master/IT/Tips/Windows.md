D:\ 
激活Windows 
irm [https://get.activated.win|iex](https://get.activated.win|iex)    powershell用adminer打开,输入该命令行,显示结果后按1 
跳过联网激活Windows11 
联网界面按 Shift+F10 打开命令提示符 
oobe\bypassnro.cmd  
删除右键 
cmd          regedit 
##### AMD
HKEY_CLASSES_ROOT\Directory\Background\shellex\ContextMenuHandlers\ACE 
##### 移动云盘
HKEY_LOCAL_MACHINE\SOFTWARE\Classes\AllFilesystemObjects\shell 删除CloudUpload和下面的ADD文件夹 
Disable/enable   system keyboard 
sc config i8042prt start= disabled 
sc config i8042prt start= auto 
或者输入sc.exe config i8042prt start= disabled 
command 
ipconfig 
systeminfo | find "System Boot Time" 
快捷键 
选择应用窗口后 win +→就会分屏在右边     win+←则会左边 
软件报错指南 
1某dll文件执行失败，可以直接删除尝试

