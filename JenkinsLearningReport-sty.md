

## Jenkins调研

###概念

Jenkins是一个广泛用于持续构建的可视化web工具，持续构建说得更直白点，就是各种项目的**"自动化"编译、打包、分发部署**。

Jenkins可以很好的支持各种语言（比如：java, c#, php等）的项目构建，也完全兼容ant、maven、gradle等多种第三方构建工具，同时也支持与github、gitbucket直接集成。



### Jenkins与Docker的自动化CI/CD

#### 流程设计

<img src="流程.png">

1. 开发人员push代码到Git仓库
1. Jenkins触发项目构建(人工或者定时)
1. Jenkins拉取代码、代码编译、打包镜像、push到镜像仓库;
1. Jenkins在Docker主机创建容器并发布



####以构建Maven项目实现自动化CI/CD为例

在这里能够顺利实施的前提是你Docker环境已经设置完毕

主页面 -> 新建任务 -> 输入任务名称，构建一个Maven项目：
![Jenkins与Docker的自动化CI/CD实战](http://i2.51cto.com/images/blog/201808/14/0b5813432d64580faf1d7a7b22daf3f6.png?x-oss-process=image/watermark,size_16,text_QDUxQ1RP5Y2a5a6i,color_FFFFFF,t_100,g_se,x_10,y_10,shadow_90,type_ZmFuZ3poZW5naGVpdGk=)



配置Git Parameter参数:
![Jenkins与Docker的自动化CI/CD实战](http://i2.51cto.com/images/blog/201808/14/41716090a210a892d5cfacf770fe5217.png?x-oss-process=image/watermark,size_16,text_QDUxQ1RP5Y2a5a6i,color_FFFFFF,t_100,g_se,x_10,y_10,shadow_90,type_ZmFuZ3poZW5naGVpdGk=)



动态获取Git仓库tag，与用户交互选择Tag发布：
![Jenkins与Docker的自动化CI/CD实战](http://i2.51cto.com/images/blog/201808/14/2d17e88751687046e1858d92008de39f.png?x-oss-process=image/watermark,size_16,text_QDUxQ1RP5Y2a5a6i,color_FFFFFF,t_100,g_se,x_10,y_10,shadow_90,type_ZmFuZ3poZW5naGVpdGk=)



指定项目Git仓库地址：
![Jenkins与Docker的自动化CI/CD实战](http://i2.51cto.com/images/blog/201808/14/834802cb7769159c1b53f372d39c5e60.png?x-oss-process=image/watermark,size_16,text_QDUxQ1RP5Y2a5a6i,color_FFFFFF,t_100,g_se,x_10,y_10,shadow_90,type_ZmFuZ3poZW5naGVpdGk=)
修改*/master为$Tag，Tag是上面动态获取的变量名，表示根据用户选择打代码版本。





设置maven构建命令选项：
![Jenkins与Docker的自动化CI/CD实战](http://i2.51cto.com/images/blog/201808/14/cc6e1bde1c2ff195fc79e2cf1451ae84.png?x-oss-process=image/watermark,size_16,text_QDUxQ1RP5Y2a5a6i,color_FFFFFF,t_100,g_se,x_10,y_10,shadow_90,type_ZmFuZ3poZW5naGVpdGk=)

利用pom.xml文件构建项目。

在Jenkins本机镜像构建与推送到镜像仓库，并SSH远程连接到Docker主机使用推送的镜像创建容器：
![Jenkins与Docker的自动化CI/CD实战](http://i2.51cto.com/images/blog/201808/14/d0c41400c300596a8f7ee249143593bb.png?x-oss-process=image/watermark,size_16,text_QDUxQ1RP5Y2a5a6i,color_FFFFFF,t_100,g_se,x_10,y_10,shadow_90,type_ZmFuZ3poZW5naGVpdGk=)
上图中，在Jenkins主机执行的Shell命令如下：

```shell
REPOSITORY=192.168.0.219:5000/solo:${Tag}
# 构建镜像
cat > Dockerfile << EOF
FROM 192.168.0.219:5000/tomcat-85:latest
RUN rm -rf /usr/local/tomcat/webapps/ROOT
COPY target/*.war /usr/local/tomcat/webapps/ROOT.war
CMD ["catalina.sh", "run"]
EOF
docker build -t $REPOSITORY .
# 上传镜像
docker push $REPOSITORY
```

上图中，SSH远程Docker主机执行的Shell命令如下：

```powershell
REPOSITORY=192.168.0.219:5000/solo:${Tag}
# 部署
docker rm -f blog-solo |true
docker image rm $REPOSITORY |true
docker container run -d --name blog-solo -v /usr/local/jdk1.8:/usr/local/jdk -p 88:8080 $REPOSITORY
```

注：容器名称blog-solo，暴露宿主机端口88，即使用宿主机IP:88访问blog-solo项目。
blog-solo项目已配置完成，开始构建：

选择tag，开始构建：

![Jenkins与Docker的自动化CI/CD实战](http://i2.51cto.com/images/blog/201808/14/ed88e957be0585d95c032c3005a97996.png?x-oss-process=image/watermark,size_16,text_QDUxQ1RP5Y2a5a6i,color_FFFFFF,t_100,g_se,x_10,y_10,shadow_90,type_ZmFuZ3poZW5naGVpdGk=)
![Jenkins与Docker的自动化CI/CD实战](http://i2.51cto.com/images/blog/201808/14/c01032179a981a4fe75b58023459b7c2.png?x-oss-process=image/watermark,size_16,text_QDUxQ1RP5Y2a5a6i,color_FFFFFF,t_100,g_se,x_10,y_10,shadow_90,type_ZmFuZ3poZW5naGVpdGk=)



点击左下角构建历史里，右击第一个查看控制台输出：
![Jenkins与Docker的自动化CI/CD实战](http://i2.51cto.com/images/blog/201808/14/e4919a78a0f709aa4a0f0acf68e2ea4f.png?x-oss-process=image/watermark,size_16,text_QDUxQ1RP5Y2a5a6i,color_FFFFFF,t_100,g_se,x_10,y_10,shadow_90,type_ZmFuZ3poZW5naGVpdGk=)

![Jenkins与Docker的自动化CI/CD实战](http://i2.51cto.com/images/blog/201808/14/404819aab7db21b53d0dffd6ad5debbc.png?x-oss-process=image/watermark,size_16,text_QDUxQ1RP5Y2a5a6i,color_FFFFFF,t_100,g_se,x_10,y_10,shadow_90,type_ZmFuZ3poZW5naGVpdGk=)

如果输出上述页面说明是正常的，页面没有加载成功样式，需要修改下项目里访问地址。







