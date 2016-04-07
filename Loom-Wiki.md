
#介绍

Loom是为了方便非Windows系统用户登陆岭南职院校园网而用Java编写的登陆客户端。支持任何可以安装J2SE环境的系统。

**使用Loom之前，请正确安装1.7或以上版本的Java运行环境（JDK，also Java Runtime Kit）**

#基本用法

##启动

启动Loom的方法有以下几种：

- 直接双击Loom文件夹里的Loom.jar
- 进入终端，切换到Loom文件夹，输入 java -jar Loom.jar 或者./run_loom.sh 直接运行（如何进入终端请自行百度）
- Windows下双击run_loom.bat

##连接

进入图形界面后，填写用户名和密码，选择已经连接到校园网的网卡，然后按“上线”即可。如果第一次上线超时，请到校园网账号管理页面查看你是否已下线。或者尝试再次登陆。

如果想通过无线路由器连接校园网，请把无线路由器设置成AP模式（具体请参考你的路由器的说明书）

#比较进阶的用法

##定时

Loom可以设置定时触发上下线。在 设置->设置定时上下线 里，以指定格式填写上线时间和下线时间（格式：HH:MM-HH:MM，前者是上线时间，后者是下线时间）并确定即可。如果输入的格式错误或者开始时间和结束时间相同的话会设置失败，所以即便你只打算自动上线或者只打算自动下线也请填写两个不同的时间。

在 设置->自动上下线方式 里可以设置三种自动上线模式

- 上线和下线
- 仅上线
- 仅下线

###关于日志

日志是方便诊断程序运行问题的文件，关掉不会影响程序运行。

如果程序不能使用，请在log文件夹里找到最新的日志文件、附上所遇到的问题的较详尽的描述发送到邮箱 kozakcuu@gmail.com ，我们会尽量并尽快分析处理。

#更加进阶的用法

##关于命令行

输入 java -jar Loom.jar -help会看到帮助文档

这里列出帮助所提到的用法

	java -jar Loom.jar -consoleMode [ip address]
	在命令行模式下运行Loom
		[ip address] 可选参数，使用指定的ip运行Loom，Loom会查找ip对应的网卡并使用已存在的配置文件运行。

	java -jar Loom.jar -graphicMode|-consoleMode -developerMode
	图形界面/命令行模式下以开发者模式运行Loom
		请注意，这样子会把所有的使用信息显示出来并输出到日志文件。

	java -jar Loom.jar -fakeIP IPAddress -fakeMAC MACAddress
	在“认证钥匙模式（Fake Mode）”下启动Loom
		“认证钥匙模式”可以让路由器登录到校园网。IPAddress改为你路由器在校园网下的IP（自动获取的），
		MACAddress改为路由器的MAC地址，Loom将自动进入这个模式。如果参数正确，你只要在电脑上使用
		Loom拨号，即可使路由器获得网络连接，也就是说，手机连接到路由器也会有网络。
		
	***请注意，此模式仅在Full-conn类型的NAT网络下生效（不过大部分路由器都是这个模式）***
	
	java -jar Loom.jar -clearFakeInfo
	清空并关闭认证钥匙模式

	java -jar Loom.jar -setAutoMode [onlineTime]-[offlineTime] [mode:both|online|offline]
	设置自动上下线模式
	    例如
	        "java -jar Loom.jar -setAutoMode 07:00-23:45"
	    或者
	        "java -jar Loom.jar -setAutoMode 07:00-23:45 both"
	    设置好后无论命令行还是图形界面，Loom会进入自动上下线模式，如果both变成online，则只会在设定的上
	    线时间自动上线，offline亦然。    
	
	java -jar Loom.jar -closeAutoMode
	关闭自动上下线模式。

在命令行下运行Loom的话，将会把Log信息输出到终端，不过这个可以在日志菜单里关掉。