# Detailed Design (详细设计规约)

*(Note: Not all sections are required, just need to select some necessary sections according to your project.)*



## Process Flow Design （过程流设计）

The sequence diagram is required, to show the whole process of the system from the entry point to the end point, for each user scenario. Here gives a sample: 

![process](image/detailed_design/process_flow_sample.png)

## Algorithm Design (算法设计)

In some projects there will be some complicated algorithms. This section is used for the specification of the algorithm including the following information (all of these items are optional) :

- backgroud (surveys or proto-algorithm introduction)
- algorithm framework (flowchart of pseudocde)
- dataset
- dimensions & weight
- key steps

## Class Design (类设计)



![class](./image/detailed_design/ansibleCD.png)



**Testing-Scheduler**

![Testing-scheduler](./image/qxc/ClassDiagram_TS.png)



---
### K8sObserver

*service*

public class **K8sObserver**

To fetch descriptive information of kubernetes namespace, pod, deployment and service. 



#### Methods



> fetch_playbook_path

**fetch_playbook_path(name)**

Get the playbook file path in the system.

**returns**

The playbook path

**parameters**

String name

#### 

> get_namespace

**get_namespace()**

Get the all namespace on kubernetes

**returns**

All namespace on kubernetes

**parameters**

None



> get_svc

**get_svc(namespace)**

Get the all services on kubernetes under certain namespace

**returns**

All services on kubernetes under certain namespace

**parameters**

String namespace



> get_deployment

**get_deployment(namespace)**

Get the all deployments on kubernetes under certain namespace

**returns**

All deployments on kubernetes under certain namespace

**parameters**

String namespace



> get_pods

**get_pods(namespace)**

Get the all pods on kubernetes under certain namespace

**returns**

All pods on kubernetes under certain namespace

**parameters**

String namespace



---

### FaultInjector

*service*

public class **FaultInjector**

To execute specific fault injection on the target host machine. 



#### Methods



> inject_cpu

**inject_cpu(dto)**

Execute CPU fault injection on target machine

**returns**

The execution result

**parameters**

Dictionary dto

#### 

> inject_mem

**inject_mem(dto):**

Execute memory fault injection on target machine

**returns**

The execution result

**parameters**

Dictionary dto



> inject_io

**inject_io(dto)**

Execute I/O fault injection on target machine

**returns**

The execution result

**parameters**

Dictionary dto



------

### PrometheusObserver

*service*

public class **PrometheusObserver**

To fetch and pack the prometheus monitoring data



#### Methods



> build_entity_metrics

**build_entity_metrics(queryConfig)**

Pack the prometheus monitoring data

**returns**

The packed data

**parameters**

Dictionary queryConfig

#### 

> query_entity_metric_values

**query_entity_metric_values(metricnames, querylist, prometheusConfig, resolution, end_time, start_time)**

Grab raw monitoring data from promethues based on config

**returns**

Packed csv format data

**parameters**

List metricnames, List querylist, List prometheusConfig, List resolution, String end_time, String start_time



> run

**run(dto)**

Run the collect data and pack data in the full process

**returns**

The packed data

**parameters**

Dictionary dto



------

### Runner

*util*

public class **Runner**

Call the local ansible APIs and execute ad-hoc and play-book based task



#### Methods



> run_ad_hoc

**run_ad_hoc(self, hosts=None,module=None, args=None, register=None)**

Exectue ad-hoc task

**returns**

The execution data

**parameters**

String hosts, String module, List args, String register

#### 

> get_adhoc_result

**get_adhoc_result(self)**

Get and pack ad-hoc task execution data

**returns**

Packed json format data

**parameters**

None



> run_playbook

**run_playbook(self, playbooks, extra_vars)**

Exectue tasks based on play-book

**returns**

The execution data

**parameters**

String playbooks, List extra_vars



> get_playbook_result

**get_playbook_result(self)**

Get and pack play-book based task execution data

**returns**

Packed json format data

**parameters**

None