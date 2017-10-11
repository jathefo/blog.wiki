# 1. shadowsocks安装与设置
参考如下安装指南：
https://github.com/shadowsocks/shadowsocks-qt5/wiki/%E5%AE%89%E8%A3%85%E6%8C%87%E5%8D%97

设置其实也很简单，如下：

![](images/pic1.png)

# 2. 安装chromium或chrome浏览器
这个就不多说了吧
# 3. switchomega安装与配置
当然一开始就不能翻过去怎么能获取switchomega插件呢？其实这个问题简单。
已经有了代理帐号了，可以先设置全局代理访问不就解决了么。我用的ubuntu系统，所以我的方式是命令行运行如下命令：
$chromium-browser --proxy-server="socks5://localhost:1080"
其他系统参考吧。
好，接下来就是安装switchomega插件了。在google商店里可以直接搜索安装。
重点在switchomega的配置上。
## 3.1 配置代理服务器

![](images/pic2.png)

这一步配置完，其实就可以通过代理联网了。但是此时所有的访问都会通过代理走，内网的访问就会变得慢一些，这时就需要下面的配置。
## 3.2 自动切换

![](images/pic3.png)

1. 选择AutoProxy
2. 在Rule List URL中输入如下网址：
https://raw.githubusercontent.com/gfwlist/gfwlist/master/gfwlist.txt
3. 点击Download Profile Now，下载规则
4. 修改切换规则，Rule list rules用proxy(就是前面设置的代理服务器)，默认用直连的方式联网
记得保存。。。
至此switchomega插件的配置就完成了。