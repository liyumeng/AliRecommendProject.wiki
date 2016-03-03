#特征提取程序FeatureController源码运行方法

标签（空格分隔）： 程序部署

---

FeatureController工程使用Visual Studio 2015编写，所以首先要保证电脑上已经安装了该软件。由于数据库使用的是mysql，因此要确保有可用的mysql服务器，在自己电脑上搭建或者在其他服务器上搭建都可以。
此外需要安装如下两个mysql的辅助包：

1. 下载 MySQL for Visual Studio，下载地址：http://dev.mysql.com/downloads/windows/visualstudio/1.2.html
2. 下载 mysql-connector-net-6.9.7.msi ，下载地址：https://dev.mysql.com/downloads/connector/net/

准备工作做完了，则需要将整个的工程的源码下载到本地，先将Mysql数据库搭建起来。
##搭建Mysql数据库
首先在Mysql中新建一个数据库，可以叫做AliRecommendData，然后在mysql中运行工程文件夹“Shared”下“AliRecommend2Data.sql”这个文件，可以自动创建出数据库表。
下载阿里移动算法推荐大赛公布的数据，导入到这个数据库中。

##恢复程序需要的引用包
然后在Visual Studio 2015中打开，在FeatureController工程的“引用”上点击右键，选择“管理Nuget程序包”，在打开的窗体中选择“还原程序包”。

##配置连接字符串
修改FeatureController项目下 App.Config这个文件，在其中找到`<add name="AliRecommend2DataEntities" connectionString=...`这串字符很长，在其中找到`server=localhost;user id=root;password=***;persistsecurityinfo=True;database=AliRecommendData&quot;`，填好mysql的数据库地址及密码，并将`database`的值修改为数据库的名字。

##运行程序

启动FeatureController，点击任意键开始运行程序。

![](http://liyumeng.me/static/upload/img/201603040221219682.png)


