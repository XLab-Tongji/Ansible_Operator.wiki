# OPNFV读书笔记

1551719 张文喆



## 1. OPNFV是什么

要想了解OPNFV是什么，得先理解NFV。

### NFV

NFV是网络功能虚拟化（Network functions virtualization）的简写，在了解它之前，还要先了解SDN。SDN是软件定义网络（Software Defined Network）的简写，它的出现始于移动网络和云计算的兴起，在很大程度上提高了消费者和企业对网络的要求。最重要的是需求开始变得灵活，比方说移动网络使得流量开始变得不可预知，不再局限于一个区域，可能用户早上在A地使用网络服务，下午就到达B地使用网络服务了。在传统IT架构中，如果业务需求发生变动，那么就需要修改各种网络设备的配置以适应新需求，而这是一件非常繁琐的事情。用户需要灵活性和稳定性。于是SDN应用而生，SDN所做的是将网络设备上的控制权分离出来，摆脱对底层网络设备的依赖，屏蔽它们的差异，使用户可以自定义网络路由和传输规则策略。好的，以上这段话我并不能很好地理解，不过我的理解是，SDN使得我们可以使用软件以一种简单的方式，根据需求动态地调整提供网络服务的能力，而不像在传统架构下，需要手动对每台专用硬件进行调整。这里有一个有趣地[小故事](http://www.sohu.com/a/226701553_160923)讲解SDN。

这是SDN的架构图

![img](http://5b0988e595225.cdn.sohucs.com/images/20180329/4ed9b6a2a7b2450181f0f20e10ab00c0.jpeg)

可以看到SDN接手了对专用硬件的管理和配置，但是从专用硬件本身来说，本身就是一个“累赘”，因为它们用途单一，价格昂贵。而且，事实上，这些专用硬件的功能，传统计算机硬件（X86架构计算机）同样可以实现。随着传统计算机性能的提升，这些传统的专用网络功能也可以进行虚拟化和整合了。也就是NFV。

> NFV enables complex network functions to be performed on compute nodes in data centers. A network function performed on a compute node is called a Virtualized Network Function (VNF). So that VNFs can behave as a network, NFV also adds the mechanisms to determine how they can be chained together to provide control over traffic within a network. 
>
> NFV可以在数据中心的计算节点上执行复杂的网络功能。在计算节点上运行的网络功能称为虚拟网络功能（VNF）。因此，多个VNF可以像网络一样运行，NFV有机制来确定它们如何链接在一起，以提供对网络中的流量进行控制。

这是NFV出现之后的网络架构

![1538909629295](./image/zwz/1538909629295.png)

像管理云计算资源一样管理网络资源，这听起来就很困难，但是可以想象一旦成功之后会有多大的收益。

### OPNFV

OPNFV是Open Platform for Network Functions Virtualization的缩写，官网对自身的定义是

> Open Platform for NFV (OPNFV) facilitates the development and evolution of NFV components across various open source ecosystems. Through system level integration, deployment and testing, OPNFV creates a reference NFV platform to accelerate the transformation of enterprise and service provider networks. 

我认为，OPNFV就是NFV的一个跨平台框架，使用它可以快速地部署NFV服务。我在*深入理解OPNFV*一书（英文名*Understanding OPNFV*）中看到这样一句话

> 平均而言，OPNFV每六个月发布一次主要版本，版本号以河流命名。 最新的版本多瑙河（Danube，即第4版）的亮点包括压力测试的引入，MANO的集成，数据面加速技术的支持以及CI和测试框架的显著改进。

看起来压力测试的台子已经搭好了，我们的工作就是写一些测试用例了。

还有一个很有趣的地方，那就是OPNFV不构建产品，也就是说不为特定应用构建任何特定的软件组合。我的理解是，OPNFV就是一个超市，里面有各类商品（组件）。超市本身不会强制要求你买什么商品，最多只会保证商品质量（进行扩展测试）。当然会有一些商家（供应商）做一些大礼包（发行版）来卖，里面包含了各类你需要的商品。OPNFV被称为开源项目里的“中游项目”，它的“上游”是新功能开发，“下游”则是集成和测试。



## 2. OPNFV的上游项目

直接来看一个组织架构图

![1538911513168](./image/zwz/1538911513168.png)

下面逐个进行介绍。

### 1. MANO（NFV管理和编排）

MANO是用于管理和协调虚拟化网络功能（VNF）和其他软件组件的架构框架，用于与专用物理设备分离并移动到虚拟机（VM）时促进服务的部署和连接，在整个网络需要时负责部署、连接功能和服务。

当前与OPNFV集成的MANO项目有三个：

1. ONAP
2. OpenBaton
3. OpenStack Tacker

### 2. VIM（虚拟化基础设施管理器）

VIM负责创建和管理虚拟计算和虚拟存储等基础资源。VIM可以使用SDN控制器（见 下一节）来创建虚拟网络。（严格来说，SDN控制器是VIM的一部分） 

当前，OPNFV使用OpenStack作为主要的VIM。OpenStack已经在上一篇读书笔记中记录下了。

### 3. SDN Controller（软件定义网络控制器）

SDN控制器主要是以软件的方式定义物理网络和虚拟网络的控制平面。在SDN之前，使用路由协议对交换机或路由器进行配置，而这些协议不允许对交换机或路由器进行 较细粒度控制。SDN控制器负责建立overlay网络，overlay网络是建立在为虚拟机提供连接的物理网络之上的，并可以通过路由器或网关与外部进行通信。 

OPNFV包括了五种SDN控制器。

1. OpenStack Neutron
2. OpenDaylight
3. ONOS
4. OpenContrail
5. OVN

### 4. NFVI计算

此层提供运行虚拟机或容器的数据面。这些计算实例由OpenStack Nova调度，即创建和删除。

1. KVM

   基于内核的虚拟机（KVM）是一个虚拟机管理程序，它是Linux内核的一部分，可以用它来创建虚拟机。

2. LXD

   OPNFV还集成了LXD，一种来自Canonical的系统容器技术，在框架级别，LXD类似于Docker。它使用与Docker相同的底层隔离机制来提供容器的隔离。

3. libvirt/HostOS

   OPNFV支持Ubuntu，CentOS和SUSE作为运行管理程序的主机操作系统。libvirt是一个虚拟化API，用于管理在主机操作系统上运行的管理程序。它一端与VIM通讯，另一端与KVM或LXD进行通信。

### 5. NFVI存储

OPNFV集成Ceph，Ceph软件定义存储，通过添加存储服务器水平扩展存储。 

### 6. NFVI虚拟交换

虚拟交换机和路由器提供虚拟网络或overlay层来连接虚拟机或容器，这些都由SDN控制器管理。

1. OVS

   它在主机Linux操作系统中实现了一个虚拟交换机，为虚拟机之间提供虚拟网络。

2. vRouter

   OpenContrail带有自己的虚拟网络技术，在虚拟机管理程序中运行的vRouter。 它类似于OVS，也可以执行转发，因此名称为vRouter。

3. FD.io

   Fast Data项目（FD.io）核心引擎是来自思科的矢量分组处理引擎（VPP），是OVS的高性能替代品。

4. ODP



## 3. OPNFV自动化部署

为了测试同一层次上的多个软件项目，也为了适应配置中的许多变化，如高可用性、服务功能链（SFC）等，OPNFV提出了**场景**这个概念。

场景是一些组件和它们的配置的特定组合，使用了如下的符号进行标识：

![1538912955464](./image/zwz/1538912955464.png)

例如，`os-odl_l2fdio-ha,Fuel`，即表示使用Fuel安装的高可用模式的拥有ODL L2 SDN控制器和具备FD.io功能的OpenStack。本次实验室项目主要是测试OPNFV在高可用性方面的稳定性，所以要盯紧这个`ha`标识。

OPNFV提供了多种安装工具用于部署一个场景所需的所有软件，以及配置这些软件。每个安装工具的基本机制是类似的：

> 安装工具首先在一个指定的“跳转服务器（jumphost）”上安装一个应用程序，该应用程序负责在指定的计算节点和控制节点上运行、下载、安装和配置所有必需的软件，以完成一个场 的完整部署。这也为在该场景上运行测试准备好了环境。安装工具的使用是通过CI流水线完全自动化的进行的。

书中提及的安装工具共有四种：

1. Fuel
2. Apex
3. JOID
4. Compass

我打算先使用Compass进行部署，因为这是华为公司提供的安装工具，或许能够获得一点帮助？



## 4. OPNFV测试

从范围上对OPNFV的测试用例进行分类，那么可以划分为三类：功能，性能和合规性。我们本次要进行的高性能测试属于稳定性测试（大概），应该归于功能或性能测试一类。

### 1. 功能测试

功能测试使用Functest进行，处理OPNFV中各种部署场景的验证和功能测试的工具和实际测试用例。

### 2. 性能测试

性能测试使用Yardstick及一些子项目完成。

1. **Yardstick**

   Yardstick是一个完全的性能测试项目，其基于ETSI参考测试用例集。

2. VSPERF

   如果从吞吐量、抖动，每秒数据包和处理延迟来衡量，虚拟交换机（如OVS）是影响VNF性能的一个主要方面。因此，VSPERF项目测量vSwitch及相关的虚拟和物理网 络端口的性能。

3. Cperf

   用于测试SDN控制器的性能。

4. Storperf

   用于测试外部块存储的性能。

5. QTIP

   正如MIPS或TPC-C试图通过一个单一的数字来测量基础设施的性能，QTIP也尝试对NVFI的计算（一部分的存储和网络也在路标中）性能进行相同的测量。QTIP是一个Yardstick插件，它从五个不同类别的测试中收集指标：整数，浮点数，内存，深度 包检测和加密速度。

6. **Bottlenecks**

   Bottlenecks项目试图在开发阶段而不是生产环境中发现系统性能限制。Bottlenecks与Yardstick进行了集成。与Qtip的创建新的基准的目标相反，Bottlenecks的目标是使用各种现有的基准和指标来衡量网络，存储，计算，中间件和应用程序的性能是否满足用户的要求。整个过程被用户设置的“实验配置文件”驱动。Bottlenecks基于这些配置文件驱动测试，并完全自动的设置基础架构，创建工作负载，运行测试和收集结果。

7. Dovetail

   通过运行Functest和Yardstick的这些测试，Dovetail构成了商业产品的合规性验证项目（CVP）的基础。