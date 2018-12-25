# 需求规约



- 基本介绍

    该项目为X-Lab实验室的云平台可靠性测试项目。

    ![项目需求分析](./image/requirement_specification/res_distribution.jpeg)

    上图为云平台可靠性测试项目在X-Lab的分工图。项目将收集测试数据和云平台数据提供给其他项目组。

    项目通过Rancher + Kubernetes + Docker构建微服务受测云平台Sock-shop，通过Conductor + Ansible运行测试用例，进行压力测试与故障注入。同时利用docker + Prometheus + Grafana的组合对云平台的运行情况进行监控，利用Ansible-operator向其他项目组提供数据收集接口。使用Jenkins将上述过程整合为自动化流程，最终达到测试云平台可靠性的目的。


- Kubernetes的高可用性
    - 实现目标：
      1.减少宕机时间 
      2.提⾼数据可靠性(减少意外损失) 

      不过大多数HA system只保证在单次出错的情况下的两种损失的降低.避免出现Cascading是努力的⽬标. 当出现Cascading的情况的时候，Kubernetes的高可用性目标主要保证的还是数据的安全。

- 涉及工具
  - Docker
  Docker提供了一个可移植的容器环境，能够虚拟基于Linux下的服务。利用docker，开发者可以打包他们的应用以及依赖包到一个可移植的容器中，然后发布到任何流行的 Linux 机器上。详见《Docker》

  - Kubernetes
  Kubernetes 是一个开源平台，旨在提供自动部署、扩展和运行应用程序容器。

    Kubernetes 的特点：

    - 便携性: 无论公有云、私有云、混合云还是多云架构都全面支持
    - 可扩展: 它是模块化、可插拔、可挂载、可组合的，支持各种形式的扩展
    - 自修复: 它可以自保持应用状态、可自重启、自复制、自缩放的，通过声明式语法提供了强大的自修复能力
  - Ansible
  ansible是一种自动化运维工具，基于Python开发，集合了众多运维工具（puppet、cfengine、chef、func、fabric）的优点，实现了批量系统配置、批量程序部署、批量运行命令等功能。详见《Ansible Docs Summary》。
  - Jenkins
  Jenkins是一个开源软件项目，是基于Java开发的一种持续集成工具，用于监控持续重复的工作，旨在提供一个开放易用的软件平台，使软件的持续集成变成可能。
  Jenkins可以很方便地创建构建项目计划，用户可以选择由Github、本地或者远端服务器获取构建内容，然后在指定的时间或事件发生后进行构建。用户还可以创建流水线项目，将项目地多个部分拆分成几个段，便于直观地进行管理。
  - Prometheus
  Prometheus是一套开源的监控系统，它将所有信息都存储为时间序列数据，可以实时分析系统运行的状态、执行时间、调用次数等，以找到系统的热点，为性能优化提供依据。
  - Grafana
  Grafana是一个开源的度量分析和可视化套件。它最常用于可视化基础设施和应用程序分析的时间序列数据，但也用于许多其他领域，包括工业传感器，家庭自动化，天气和过程控制。


## 项目需求分析 (Rquirement Analysis )

- Kubernetes高可用性需求规约
 针对Kubernetes的高可用性测试的目的在于收集服务器运行数据，这些数据将交由其它项目小组进行分析。在测试过程中，针对各个具体情况，提供了若干测试用例。
- 需求用例
![项目需求分析](./image/requirement_specification/RequirementSpecification.png)



OPNFV-F版本-测试改进



更多相关信息见根据OPNFV-F版本的Yardstick计划文档《Yardstick-HA-F》<br>

- 全部测试组件<br>
nova类:nova-api,nova-schedule,nova-compute,nova-flavor-list;nova-create-flavor;nova-flavor-checker<br>
Glance类：GlanceAPIServer,GlanceRegistryServer<br>
Swift类<br>
cinder类：cinder-api,cinder-schedule,cinder-volume,cinder-list<br>
Neutorn类<br>
Horizon类<br>
keystone类：Idemity,Token,Catalog,Policy<br>
ceilometer类<br>
mysql(涉及nova、flavor、glance类组件)<br><br>
- 目前经过测试的测试组件<br>
目前的测试流程中，涉及到的Openstack组件具体如下：<br>
nova-api<br>
neutron server<br>
keystone<br>
glance-api<br>
cinder api<br>
swift stat;swift-proxy<br>
nova-image-list;neutron-router-list;heat-stack-list;cinder-list<br>
nova-flavor-list;nova-create-flavor;nova-flavor-checker<br><br>
- 待测测试组件<br>
nova类:nova-schedule,nova-conductor,nova-compute<br>
Glance类：GlanceAPIServer,GlanceRegistryServer<br>
Swift类:除swift stat;swift-proxy<br>
cinder类：cinder-schedule,cinder-volume<br>
Neutorn类:除neutron-router-list;<br>
Horizon类<br>
ceilometer类<br>
mysql<br><br>
如上，是尚未经过测试的组件。针对其中的nova-schedule、nova-conductor、mysql(标粗处),我们开发了三个新的测试用例来测试这些组件。<br>以下是我们所开发测试用例对应的测试文档：<br>
nova-schedule-《yardstick_ha_tc014》<br>
nova-conductor-《yardstick_ha_tc015》<br>
mysql-《yardstick_mysql》<br>

<br>

## 用例分析(Use Case Analysis)

<img src="./image/requirement_specification/overall_usecase.png">



### Testing-Schduler相关用例

<img src="/Users/nickel/Git/Ansible_Operator.wiki/image/requirement_specification/testing_schduler.png">

#### 用例: Collect Data

**用例编号 CollectDataUC1**

#### Description

该用例允许Ansible-Operator收集被测试系统运行状态信息

#### Participants

Ansible-Operator

#### Pre-condition 

Sock-Shop已经成功运行,并且Ansible-Operator已经被成功部署

#### Process Flow

**Basic Flow**

1. Ansible-Operator调用组件对系统进行Namespce,Node,Pod,Service,Deployment相关信息描述
1. 汇总信息，形成系统信息的总体描述

#### Exceptions (Optional)

无

#### Post-condition 

无





### 运维知识图谱 相关用例

<img src="./image/requirement_specification/knowledge_graph_usecase.png">

#### 用例: Collect Data

**用例编号 CollectDataUC1**

#### Description

该用例允许Ansible-Operator收集被测试系统运行状态信息

#### Participants

Ansible-Operator

#### Pre-condition 

Sock-Shop已经成功运行,并且Ansible-Operator已经被成功部署

#### Process Flow

**Basic Flow**

1. Ansible-Operator调用组件对系统进行Namespce,Node,Pod,Service,Deployment相关信息描述
1. 汇总信息，形成系统信息的总体描述

#### Exceptions (Optional)

无

#### Post-condition 

无