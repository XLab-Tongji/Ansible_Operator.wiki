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



## 用例分析(Use Case Analysis)

<img src="./image/requirement_specification/overall_usecase.png">



### Testing-Schduler相关用例

<img src="./image/requirement_specification/UseCaseDiagram_TS.jpg">



#### 用例: Edit Service

**用例编号 Testing-Scheduler1**

#### Description

该用例允许Testing-Scheduler用户与系统管理员对系统的 Service进行添加/删除/编辑的操作。Service 实体在系统中被用于描述系统当前支持的任务类型。

#### Participants

Testing-Scheduler

#### Pre-condition 

Testing-Scheduler已成功部署运行，受测平台已提供对应API。

#### Process Flow

**Basic Flow**

1. 用户根据受测平台提供的API接口，新增Service，并编辑其host地址，API参数信息，请求方式，请求模板。
2. Testing-Scheduler 会将Service以文件的形式保存至后台。

#### Exceptions (Optional)

1. 在编辑Service内容时，api可以重名，可能会导致非主观批量删除操作。

#### Post-condition 



#### 用例: Edit Testcase

**用例编号 Testing-Scheduler2**

#### Description

该用例允许用户根据提前编辑好的Service信息，编辑测试用例，调用Service，执行对应的功能。

#### Participants

Testing-Scheduler

#### Pre-condition 

Testing-Scheduler 已成功部署运行，该Test Case调用的对应Service已编写并成功保存在后台。

#### Process Flow

**Basic Flow**

1. 用户先在Test Case 编写界面选择要调用的Service，并根据Service的描述填写参数信息，编写并保存Step
2. 如果选择调用压力测试相关的Service
   1. 添加Flow，对FLow进行排序并执行保存操作。
   2. 保存成功，等待压力相关测试的调用
3. 如果选择其他用途的Service
   1. 添加Flow，对Flow进行排序并执行保存操作。
   2. 保存成功。

#### Exceptions (Optional)

无

#### Post-condition 

无



#### 用例: Testing Schedule

**用例编号 Testing-Scheduler3**

#### Description

该用例允许用户运行提前编辑好的Test Case，以此来调用对应Service，完成任务编排的操作

#### Participants

Testing-Scheduler

#### Pre-condition 

Testing-Scheduler 已成功部署运行，要调用的Test Case已编写并成功保存在后台。

#### Process Flow

**Basic Flow**

1. 用户选择General 类型的Test Case并运行 
2. Testing-Scheduler 向后台发送请求并响应，完成任务编排功能。

#### Exceptions (Optional)

无

#### Post-condition 

无



#### 用例: Stress Simulation

**用例编号 Testing-Scheduler4**

#### Description

该用例允许用户根据提前编辑好的压力测试Test Case，调用对应的Service，实现对待测平台的压力注入

#### Participants

Testing-Scheduler

#### Pre-condition 

Testing-Scheduler 已成功部署运行，该压力相关Test Case已编写并成功保存在后台。

#### Process Flow

**Basic Flow**

1. 用户选择压力相关的Test Case并运行 
2. Testing-Scheduler 向后台发送请求并响应，完成对待测平台的压力模拟注入。

#### Exceptions (Optional)

无

#### Post-condition 

无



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
2. 汇总信息，形成系统信息的总体描述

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

### 自动化部署相关用例

![img](./image/requirement_specification/Automatic Deployment.png)

#### 用例：Automatic Deployment

**用例编号 AutoDeploy1**

#### Description

该用例允许运维人员通过Jenkins的Web浏览器界面自动化部署测试平台与测试工具

#### Participants

Jenkins

#### Pre-condition

Jenkins被正确部署在指定服务器上，并且其余的远程服务器配置已被添加到Jenkins系统中，运维人员成功登陆Jenkins平台

#### Process Flow

##### Basic Flow

1. 运维人员选择指定的流水线项目或单个项目进行构建
2. 如果选择构建流水线项目
   1. 清理流水线项目在上一次构建中各阶段的产物
   2. 尝试构建流水线项目，顺序执行脚本中的各阶段的各条指令
   3. 构建成功，展示各阶段的部署状态和时间
3. 如果选择构建单个项目
   1. 清理单个项目在上一次构建中的产物
   2. 尝试构建单个项目，顺序执行各条指令
   3. 构建成功

##### Alternative Flow

1. 运维人员编辑各个项目的构建脚本

#### Exception

1. 项目构建失败
2. 发送通知邮件到指定邮箱，邮件包含构建过程中输出的命令行信息

#### Post-Condition

无