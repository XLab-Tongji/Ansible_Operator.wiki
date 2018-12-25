## HA Guide 读书笔记 

#### Author:  1551177 宋天佑

#### 1.Introduction to HA System

**1.1 实现目标:**

- 减少宕机时间
- 提高数据可靠性(减少意外损失)

不过大多数HA system只保证在单次出错的情况下的两种损失的降低. Cascading的情况是努力的目标.当出现Cascading的情况的时候 主要保证的还是数据的安全



**1.2 Redundancy and failover:**

类似RAID 利用冗余来提高系统的可靠性，HA系统通常能够达到99.99%的时间正常运行,剩下的时间为宕机时间。



**1.3 Stateless or stateful:**

1. Stateful 有状态服务表示先后的请求是有关联的，后续的请求依赖于之前的服务
1. Stateless 无状态服务 一次处理请求所需的全部信息，服务器本身不存储任何信息



**1.4 Active/passive HA:**

系统采用主/备用机来提供服务，当主设备故障时，再将备用机启用服务。典型地，可以采用 CRM 软件比如 Pacemaker 来控制主备设备之间的切换，并提供一个虚机 IP 来提供服务。



**1.5 Active/active HA:**

系统在集群内所有服务器上运行同样的负载。以数据库为例，对一个实例的更新，会被同步到所有实例上。这种配置下往往采用负载均衡软件比如 HAProxy 来提供服务的虚拟 IP。



**1.6 Clusters and quorums:**

quorum表示使集群正常运转的最小节点数。一个集群系统最好有奇数个节点n，这样就能保证quorum的数量为floor(n/2) + 1. 在测试环境下可以尝试不使用quorum机制，但是在生产环境下quorum机制是必须的。



**1.7 Single-controller high availability mode**

一种用来学习HA模式的情况，没有备用controller去实现failover,一种假的HA mode.但是可以通过添加Controller来实现真正的HA模式。



#### 2.Configuring the basic environment

**2.1 Configure NTP :**

NTP( Network Time Protocol ): 用于同步它所有客户端时钟的服务。NTP服务器将本地系统的时钟与一个公共的NTP服务器同步然后作为时间主机提供服务，使本地网络的所有客户端能同步时钟。



**2.2 Installing Memcached:**

<img src="./image/HAGuide/Memcached.png">

Memcached基本简介:

~~~
Memcached是一种基于内存的key-value存储，用来存储小块的任意数据（字符串、对象）。这些数据可以是数据库调用、API调用或者是页面渲染的结果。

Memcached简洁而强大。它的简洁设计便于快速开发，减轻开发难度，解决了大数据量缓存的很多问题。它的API兼容大部分流行的开发语言。

本质上，它是一个简洁的key-value存储系统。
一般的使用目的是，通过缓存数据库查询结果，减少数据库访问次数，以提高动态Web应用的速度、提高可扩展性。
~~~

其主要用来存储一些ephemeral data 比如 tokens. 以此提高读取web应用的速度.



#### 3.Configuring the shared services

此步骤是搭建集群的数据库服务

**3.1 Configure Galera Cluster: **

Galera集群为MySQL提供一种同步复制解决方案，可以提高MySQL服务的可用性和性能。 所有Galera集群节点是完全相同的并且完全代表集群，允许不受限制的透明的mysql客户端访问，并充当单个分布式MySQL服务器.

<img src="./image/HAGuide/Galera 2.jpg">

上图是从官方手册里截取的Galera原理图, 描述了事务从本地开始执行，然后进行写集发送，写集验证再到写集提交的整个过程:

- **本地执行: ** 事务执行的初级阶段，在本地执行完普通的mysql操作。
- **写集发送: ** 在执行完之后进入到提交状态，每个节点都会维持一个执行队列。在执行过程中只有一个节点可以发送全局广播数据，为了保证各个节点的最终一致性，必须使用类tcp的滑动窗口来进行限制。
- **写集验证:** 对当前要执行的事务进行验证，主要是测试数据库中被影响的keys，最后确定是否验证通过。
- **写集提交: ** 验证完成之后就可以对所有实例发送广播进行更改。



使用Galera集群有很多适合HA OpenStack集群的功能, 比如:

~~~
1. 同步复制
2. 真正的multi-master，即所有节点可以同时读写数据库
3. 自动的节点成员控制，失效节点自动被清除
4. 新节点加入数据自动复制
5. 真正的并行复制，行级
6. 用户可以直接连接集群，使用感受上与MySQL完全一致
~~~

<img src="./image/HAGuide/Galera 1.jpg">



但使用Galera集群明显的问题是牺牲了性能:

~~~
1、每个节点独立、异步执行会导致节点不一致性（每个节点其实是维护一个队列），为了保证各个节点的最终一致性，必须使用类tcp的滑动窗口来进行限制，实现原理如下： 
整个galera cluster中，同时只有一个节点可以广播消息（数据），每个节点都会获得广播消息的机会（获得机会后也可以不广播），当慢节点的待执行队列超过一定长度后，它会广播一个FC_PAUSE消息，所以节点收到消息后都会暂缓广播消息，直到该慢节点的待执行队列长度减小到一定长度后，galera cluster数据同步又开始恢复

2、问题1导致的下一个问题是，节点中的最大的tps值取决于速度最慢的那个节点，所以各个节点的能力平衡很重要 

3、由于galera同步复制在每个写事务提交时都增加了replicate trx和certification test的开销，因此性能远远低于异步MySQL实例（异步MySQL可以使用各种手段来提高提交tps）
~~~



**3.2 Configuring InnoDB: **

Galera Cluster需要设置一下默认的存储引擎为InnoDB.

<img src="./image/HAGuide/InnoDB.png">

顺便拓展一下Mysql常用的两种存储引擎：InnoDB与Myisam 其区别大致可以表现为：

~~~
1）InnoDB支持事务，MyISAM不支持，这一点是非常之重要。事务是一种高级的处理方式，如在一些列增删改中只要哪个出错还可以回滚还原，而MyISAM就不可以了。

2）MyISAM适合查询以及插入为主的应用，InnoDB适合频繁修改以及涉及到安全性较高的应用

3）InnoDB支持外键，MyISAM不支持

4）从MySQL5.5.5以后，InnoDB是默认引擎

5）InnoDB不支持FULLTEXT类型的索引

6）InnoDB中不保存表的行数，如select count(*) from table时，InnoDB需要扫描一遍整个表来计算有多少行，但是MyISAM只要简单的读出保存好的行数即可。注意的是，当count(*)语句包含where条件时MyISAM也需要扫描整个表

7）对于自增长的字段，InnoDB中必须包含只有该字段的索引，但是在MyISAM表中可以和其他字段一起建立联合索引

8）清空整个表时，InnoDB是一行一行的删除，效率非常慢。MyISAM则会重建表
~~~

因为Galera Cluster并不支持非事务型存储引擎，所以InnoDB存储引擎可以说是使用Galera Cluster的首选了。



**3.3 Configuring wsrep replication: **

Galera Cluster是MySQL封装了具有高一致性，支持多点写入的同步通信模块Galera而做的，它是建立在MySQL同步基础之上的，使用Galera Cluster时，应用程序可以直接读、写某个节点的最新数据，并且可以在不影响应用程序读写的情况下，下线某个节点，因为支持多点写入，使得Failover变得非常简单。

<img src="./image/HAGuide/wrest.png">

然而所有的Galera Cluster，都是对Galera所提供的接口API做了封装，这些API为上层提供了丰富的状态信息及回调函数，通过这些回调函数，做到了真正的多主集群，多点写入及同步复制，这些API被称作是Write-Set Replication API，简称为wsrep API。

通过这些API，Galera Cluster提供了基于验证的复制，是一种乐观的同步复制机制，一个将要被复制的事务（称为写集），不仅包括被修改的数据库行，还包括了这个事务产生的所有Binlog，每一个节点在复制事务时，都会拿这些写集与正在APPLY队列的写集做比对，如果没有冲突的话，这个事务就可以继续提交，或者是APPLY，这个时候，这个事务就被认为是提交了，然后在数据库层面，还需要继续做事务上的提交操作。



**3.3 Configuring HAProxy: **

对于Galera Cluster来说, 每一个实例都有一个独立的IP.  而对于集群来说负载均衡是一个基本的要求。Galera是将HAProxy作为其前端的负载均衡组件:

~~~
HAProxy load balances incoming requests and exposes just one IP address for all the clients.

HAProxy 对于客户的请求进行负载均衡处理，选择一个可用的节点IP进行服务。但对所有的客户来说只访问一个IP即可。
~~~



在加上haproxy之后，负载的问题被解决，但另一个问题又来了，即服务单点的问题。如果一旦这个haproxy机器挂掉(或网络原因)。虽然,mysql服务器没挂，但整个服务也是不可用了。前端程序不会自动退回到去访问原始的mysql(甚至由于防火墙的问题，它也不能访问)。这时候就要用到另一个东西，保证haproxy不会成为单点，即KeepAlived。



**3.4 Configuring KeepAlived: **

保证服务不会单点的作法就是加机器，但加机器就会出现多个ip，如何保证前端程序使用单个ip又能保证后端的实际处理机器为多台，这就是KeepAlived的作用。

我们为了保证haproxy的高可用，已经又加了一个机器，即为haproxyA和haproxyB（相当于原来的2个mysql机器，又加了2台haproxy机器)。

<img src="./image/HAGuide/keepAlived.jpg" width="50%">



KeepAlived不提供任何处理能力，实际上最终的处理落在能够处理信息的程序上。因此，我们需要将KeepAlived和HaProxy部署在一起，即KeepAlived负责抢ip，接收前端的请求，在接收到了请求之后，由系统自动将请求分发到同一个机器上的HaProxy上进行处理。即一个机器有2个IP，ip1负责接收请求,ip2负责实际的信息处理(比喻而已，就是如何监听请求和端口处理程序)

在KeepAlived的配置之上，在单个时刻只有1台机器在进行工作，另一个机器在进行准备，可以理解为这里的服务能力只有1半。好在KeepAlived和HaProxy所占用资源都较小，费用不高。



**3.5 Configure OpenStack services to use RabbitMQ HA queues:**

首先介绍下RabbitMQ：

~~~
RabbitMQ是一个由erlang开发的AMQP（Advanced Message Queue ）的开源实现。
AMQP 的出现其实也是应了广大人民群众的需求，虽然在同步消息通讯的世界里有很多公开标准（如 COBAR的 IIOP ，或者是 SOAP 等），但是在异步消息处理中却不是这样，只有大企业有一些商业实现（如微软的 MSMQ ，IBM 的 Websphere MQ 等），因此，在 2006 年的 6 月，Cisco 、Redhat、iMatix 等联合制定了 AMQP 的公开标准。
~~~



为什么在HA方案中要使用RabbitMQ呢？

~~~
Consider that, while exchanges and bindings survive the loss of individual nodes, queues and their messages do not because a queue and its contents are located on one node. 

If we lose this node, we also lose the queue. 

Mirrored queues in RabbitMQ improve the availability of service since it is resilient to failures.

考虑下面的的情况，尽管通过交换以及联合可以预防单个节点失效所带来的数据损失。所有的数据和状态都会在集群内所有的节点上被复制，但消息quene是一个例外，默认的情况下，消息只会存在于它被创建的节点上，但是它们在所有节点上可见和可访问。

如果我们损失了一个节点，则那个节点上的消息队列也会相应被损失。此时镜像服务队列成为了高可用性的一种解决方案。
~~~

在阅读参考资料的时候发现Active/passive HA与Active/active HA方案的解决方案是不同的，因为之间我们使用了multi master的方案，所以这里使用了镜像队列的解决方案。

Queue中的消息每个节点都会存在一份 copy, 这个在单个节点失效的情况下，整个集群仍旧可以提供服务。但是由于数据需要在多个节点复制，在增加可用性的同时，系统的吞吐量会有所下降。



#### 4.Configuring controller:

**4.1 Configuring Pacemaker**

之前提到了Active/Passive HA，系统采用主和备用机器来提供服务，系统只在主设备上提供服务。在主设备故障时，备设备上的服务被启动来替代主设备提供的服务。通常可以采用 CRM 软件 Pacemaker 来控制主备设备之间的切换，并提供一个虚机 IP 来提供服务。

**CRM**全称 Cluster Resources Manager, 其可以为整个集群带来很多的益处:

~~~
1. Awareness of other applications in the stack
2. Awareness of instances on other machine
3. A shared implementation and calculation of quorum
4. Data integrity through fencing (a non-responsive process does not imply it is not doing anything)
5. Automated recovery of failed instances
~~~

基于以上原因，推荐使用CRM软件比如PaceMaker对集群节点进行管理.

<img src="./image/HAGuide/PaceMaker1.jpg">

如图所示为PaceMaker集群的架构

- Pacemaker - 资源管理器(CRM)，负责启动和停止服务，而且保证它们是一直运行着的以及某个时刻某服务只在一个节点上运行（避免多服务同时操作数据造成的混乱）。
- Corosync - 消息层组件（Messaging Layer），管理成员关系、消息和仲裁。
- Resource Agents - 资源代理，实现在节点上接收 CRM 的调度对某一个资源进行管理的工具，这个管理的工具通常是脚本，所以我们通常称为资源代理。 



#### 5. 疑问

<img src="./image/HAGuide/PaceMaker.jpg">









## 附录

### OpenStack设计与实现 读书笔记

#### 1.OpenStack 体系结构

- **IaaS: ** 通过互联网提供基础的计算资源其包括处理能力，存储空间，网络等.

- **OpenStack**属于IaaS的范畴，其完成的功能主要是管理物理主机上虚拟出来的虚拟机，包括虚拟机的创建、迁移、关闭、虚拟存储的创建与维护、虚拟网络的管理等.

- OpenStack主要由6个核心组件构成:

  **Compute, Object Storage, Identity, Block Storage, Network, Image**

- Compute的项目代号是**Nova,** 其根据需求提供虚拟机服务，比如创建虚拟机或者对虚拟机做热迁移等

- Object Storage的代号是 **Swift,** 它允许存储或者检索对象，也可以认为他允许存储或检索文件，它能以低成本的方式用RESTful API管理大量无数据结构。

- Identity的项目代号是**Keystone,** 为所有的OpenStack服务提供身份验证与授权，跟踪用户以及他们的权限，提供一个可用服务以及API的列表

- BlockStorage的项目代号是**Cinder,**  提供块存储服务.

- Network的项目代号是**Neutron,** 用于提供网络连接服务，允许用户创建自己的虚拟网络并连接各种网络设备的接口

- Image Service的项目代号是**Glance,** 提供一个虚拟镜像的存储，查询和检索的服务。



#### 2.OpenStack 环境搭建

我是在PD Ubuntu 16.04虚拟机环境下进行的搭建其主要搭建过程为:

**创建OpenStack用户 ---> 安装并下载devstack ---> 创建并修改local.conf文件**

其中我使用的local.conf文件的配置如下:

```python
[[local|localrc]]

# use TryStack git mirror
GIT_BASE=http://git.trystack.cn
NOVNC_REPO=http://git.trystack.cn/kanaka/noVNC.git
SPICE_REPO=http://git.trystack.cn/git/spice/spice-html5.git

#OFFLINE=True
RECLONE=True

# Define images to be automatically downloaded during the DevStack built process.
DOWNLOAD_DEFAULT_IMAGES=False
IMAGE_URLS="http://download.cirros-cloud.net/0.3.5/cirros-0.3.5-x86_64-disk.img"

HOST_IP=192.168.1.107


# Credentials
DATABASE_PASSWORD=woyaoxuehuilinux
ADMIN_PASSWORD=woyaoxuehuilinux
SERVICE_PASSWORD=woyaoxuehuilinux
SERVICE_TOKEN=woyaoxuehuilinux
RABBIT_PASSWORD=woyaoxuehuilinux

HORIZON_BRANCH=master
KEYSTONE_BRANCH=master
NOVA_BRANCH=master
NEUTRON_BRANCH=master
GLANCE_BRANCH=master
CINDER_BRANCH=master


#keystone
KEYSTONE_TOKEN_FORMAT=UUID

##Heat
HEAT_BRANCH=master
enable_service h-eng h-api h-api-cfn h-api-cw


## Swift
SWIFT_BRANCH=master
ENABLED_SERVICES+=,s-proxy,s-object,s-container,s-account
SWIFT_REPLICAS=1
SWIFT_HASH=011688b44136573e209e


# Enabling Neutron (network) Service
disable_service n-net
enable_service q-svc
enable_service q-agt
enable_service q-dhcp
enable_service q-l3
enable_service q-meta
enable_service q-metering
enable_service neutron

## Neutron options
Q_USE_SECGROUP=True
FLOATING_RANGE="192.168.1.0/24"
FIXED_RANGE="10.0.0.0/24"
Q_FLOATING_ALLOCATION_POOL=start=192.168.1.102,end=192.168.1.110
PUBLIC_NETWORK_GATEWAY="192.168.1.2"
Q_L3_ENABLED=True
PUBLIC_INTERFACE=eth0
Q_USE_PROVIDERNET_FOR_PUBLIC=True
OVS_PHYSICAL_BRIDGE=br-ex
PUBLIC_BRIDGE=br-ex
OVS_BRIDGE_MAPPINGS=public:br-ex

# #VLAN configuration.
Q_PLUGIN=ml2
ENABLE_TENANT_VLANS=True

# Logging
LOGFILE=/opt/stack/logs/stack.sh.log
VERBOSE=True
LOG_COLOR=True
SCREEN_LOGDIR=/opt/stack/logs
```

其中: 

`HOST_IP=192.168.1.107`  是自己的主机IP

下面修改的为 openstack dashboard或者数据库的密码

```
DATABASE_PASSWORD=woyaoxuehuilinux
ADMIN_PASSWORD=woyaoxuehuilinux
SERVICE_PASSWORD=woyaoxuehuilinux
SERVICE_TOKEN=woyaoxuehuilinux
RABBIT_PASSWORD=woyaoxuehuilinux
```