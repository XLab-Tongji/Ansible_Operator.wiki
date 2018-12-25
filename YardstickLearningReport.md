## Yardstick

### 1.Architecture overview

~~~
Yardstick Use-Case View shows two kinds of users. One is the Tester who will do testing in cloud, the other is the User who is more concerned with test result and result analyses.

For testers, they will run a single test case or test case suite to verify infrastructure compliance or bencnmark their own infrastructure performance. Test result will be stored by dispatcher module, three kinds of store method (file, influxdb and http) can be configured. The detail information of scenarios and runners can be queried with CLI by testers.

For users, they would check test result with four ways.

If dispatcher module is configured as file(default), there are two ways to check test result. One is to get result from yardstick.out ( default path: /tmp/yardstick.out), the other is to get plot of test result, it will be shown if users execute command “yardstick-plot”.

If dispatcher module is configured as influxdb, users will check test result on Grafana which is most commonly used for visualizing time series data.

If dispatcher module is configured as http, users will check test result on OPNFV testing dashboard which use MongoDB as backend.
1.两种用户 测试人员以及结果分析人员
2.对于测试人员，可使用单个测试用例或测试套件进行测试，结果有三种存储方式 File InfluxDB Http
3.对于结果分析人员则有四种方式得到结果 
yardstick.out/  yardstick-plot/ Grafana/ OPNFV Dashboard

~~~

<img src="Use_case.png" width="70%">

### 2.Logical Overview

下面是一些定义，描述了Yardstick最重要的一些类:

**TaskCommands：** yardstick task 子命令的处理程序

**HeatContext：**将yaml文件的上下文部分转换成HOT（HOT是用来部署OpenStack）

**Runner ：**TaskCommands 用 Runner运行指定的场景

**TestScenario：** 测试场景，比如测试Pktgen（网络测试工具）

**Dispatcher：** 分发测试结果，按照用户定义的方式

~~~
TaskCommands is the “yardstick task” subcommand’s main entry. It takes yaml file (e.g. test.yaml) as input, and uses HeatContext to convert the yaml file’s context section to HOT. After Openstack heat stack is deployed by HeatContext with the converted HOT, TaskCommands use Runner to run specified TestScenario. During first runner initialization, it will create output process. The output process use Dispatcher to push test results. The Runner will also create a process to execute TestScenario. And there is a multiprocessing queue between each runner process and output process, so the runner process can push the real-time test results to the storage media. TestScenario is commonly connected with VMs by using ssh. It sets up VMs and run test measurement scripts through the ssh tunnel. After all TestScenaio is finished, TaskCommands will undeploy the heat stack. Then the whole test is finished.

TaskCommands是“标尺任务”子命令的主要条目。它将yaml文件（例如test.yaml）作为输入，并使用HeatContext将yaml文件的上下文部分转换为HOT。在HeatContext使用转换后的HOT部署Openstack热堆后，TaskCommands使用Runner来运行指定的TestScenario。在第一次运行初始化期间，它将创建输出过程。输出过程使用Dispatcher来推送测试结果。 Runner还将创建一个执行TestScenario的过程。并且在每个运行程序进程和输出进程之间存在多处理队列，因此运行程序进程可以将实时测试结果推送到存储介质。 TestScenario通常使用ssh与VM连接。它通过ssh隧道设置VM并运行测试测量脚本。完成所有TestScenaio后，TaskCommands将取消部署热量堆栈。然后整个测试结束。
~~~



<img src="Logical_view.png">

### 3. Example **opnfv_yardstick_tc045.yaml**

~~~yaml
##############################################################################
# Copyright (c) 2017 14_ykl@tongji.edu.cn and others.
#
# All rights reserved. This program and the accompanying materials
# are made available under the terms of the Apache License, Version 2.0
# which accompanies this distribution, and is available at
# http://www.apache.org/licenses/LICENSE-2.0
##############################################################################
---

schema: "yardstick:task:0.1"
description: >
    Yardstick TC045 config file;
    HA test case: Control node Openstack service down - neutron-server.
{% set file = file or '/etc/yardstick/pod.yaml' %}
{% set attack_host = attack_host or "node1" %}
{% set attack_process = attack_process or "neutron-server" %}

scenarios:
-
  type: ServiceHA
  options:
    attackers:
    - fault_type: "kill-process"
      process_name: "{{ attack_process }}"
      host: {{attack_host}}

    monitors:
    - monitor_type: "openstack-cmd"
      command_name: "openstack router list"
      monitor_time: 10
      monitor_number: 3
      sla:
        max_outage_time: 5
    - monitor_type: "process"
      process_name: "{{ attack_process }}"
      host: {{attack_host}}
      monitor_time: 30
      monitor_number: 3
      sla:
        max_recover_time: 30

  nodes:
    {{attack_host}}: {{attack_host}}.LF

  runner:
    type: Duration
    duration: 1
  sla:
    outage_time: 5
    action: monitor


context:
  type: Node
  name: LF
  file: {{file}}
~~~

