# Detailed Design (详细设计规约)

*(Note: Not all sections are required, just need to select some necessary sections according to your project.)*



## Process Flow Design （过程流设计）

#### 用例: 故障模拟

![process](image/detailed_design/FaultInject.png)

#### 用例: 收集测试数据

![process](image/detailed_design/Prometheus.png)

#### 用例: 获取Kubernetes架构数据和运维实体数据

![process](image/detailed_design/Kubernetes.png)

## Algorithm Design (算法设计)

In some projects there will be some complicated algorithms. This section is used for the specification of the algorithm including the following information (all of these items are optional) :

- backgroud (surveys or proto-algorithm introduction)
- algorithm framework (flowchart of pseudocde)
- dataset
- dimensions & weight
- key steps

## Class Design (类设计)



![class](./image/detailed_design/ansibleCD.png)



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



___



![Testing-scheduler](./image/qxc/ClassDiagram_TS.png)



___

### BaseWorkflowTask

*service*

public class **BaseWorkflowTask**

To define the basic Workflow Task class, all other WorkflowTasks(NormalTask, SwitchTask, ParallelTask, LoopTask) derive from this class.



#### Methods



> getName

**getName(self)**

Get the name of current workflow task

**returns**

the attribute: _name

**parameters**

self



> getReferenceName

**getReferenceName(self)**

Get the referencename of current workflow task

**returns**

the attribute: _taskReferenceName

**parameters**

self



> getTaskMetaList(self)

**getTaskMetaList(self)**

Get the task meta list of the current task .

**returns**

taskFile.generateFromStep  (_jsonObj)

**parameters**

self





------

### TestStep

*service*

public class **TestStep**

To define the basic test step class, all other TestSteps(GeneralTestStep, MonitorStep, WorkloadStep) derive from this class.



#### Methods



> getId

**getId(self)**

Get Id of the current step

**returns**

the attribute: _id

**parameters**

self



> getName

**getName(self)**

Get name of the current step

**returns**

the attribute: _name

**parameters**

self



> getServiceName

**getServiceName(self)**

Get servicename of the current step

**returns**

the attribute: _serviceName

**parameters**

self



> getCallFunction

**getCallFunction(self)**

Get call function of the current step

**returns**

the attribute: _callType

**parameters**

self



> getArgs

**getArgs(self)**

Get args of the current step

**returns**

the attribute: _args

**parameters**

self



> getCurrentDir

**getCurrentDir(self)**

Get direction of the current step

**returns**

os.path.dirname

**parameters**

self





------

### TestStepManager

*service*

public class **TestStepManager**

To manage all the TestSteps. Transform the chosen step, as the WorkflowMgr can make use of it.



#### Methods



> getId

**getStepObj(self, type, service, action, args, self, _context)**

return the StepObj to the function caller.

**returns**

the subclass(id, name, service, action, args, self, _context)

**parameters**

attributes: id, name, service, action, args, self of the chosen step.





------

### FlowParser

*service*

public class **FlowParser**

To transform the chosen workflow to the format that the WorkflowFile accept.



#### Methods



> parseMainFlow

**parseMainFlow**

to parse the MainFlow.

**returns**

the paresOrderList(self, _mainFlow['orders'], self._stepObjArr)

**parameters**

self



> parseOrderList

**parseOrderList**(self, orderList, stepObjArr)

to parse the order list.

**returns**

tasks, taskMetaAllList

**parameters**

self, orderList, stepObjArr



> getNormalTaskList

**getNormalTaskList(self)**

get the normal task list.

**returns**

normalTaskDict

**parameters**

self (, stepId)





------

### WorkflowFile

*service*

public class **WorkflowFile**

To define the workflow file.



#### Methods



> getDict

**getDict(self)**

To get the dict that contain attributs: 'name', 'description', 'version', 'schemaVersion', 'tasks', 'outputParameters'.

**returns**

the dict: d.

**parameters**

self



> generateMetaData

**generateMetaData(self, flowList, stepObjArr)**

To generate the attributes: taskName, referenceName, _outputParameters

**returns**

self.getDict(), taskMetaList

**parameters**

self, flowList, stepObjArr





------

### WorkflowMgr

*service*

public class **WorkflowMgr**

To fetch the workflow message and the step list message, then push them to Client and ConductorWorker.



#### Methods



> startWorkflow

**startWorkflow(self, param={})**

to start a workflow.

**returns**

workflowId

**parameters**

self



> setTaskDefFromFile

**setTaskDefFromFile(self, taskFilePath)**

To ferch the basic messages from saved files, then define one task.

**returns**

self.setTaskDef(f.read())

**parameters**

self, taskFilePath





------

### Client

*service*

public class **Client**

To stipulate the operations that are associated with the client.



#### Methods



> get

**get(self, baseURL, baseResource)**

to define and send a get request

**returns**

resp.json()

**parameters**

self, baseURL, baseResource



> post

**post(self, resPath, querryParams, body, headers=None)**

to define and send a post request

**returns**

self.__return(resp, theHeader) 

**parameters**

self, resPath, queryParams, body, headers=None



> put

**put(self, resPath, queryParams=None, body=None, headers=None)**

to define and send a get request

**returns**

resp.json()

**parameters**

self, baseURL, baseResource



> makeUrl

**makeUrl(self, urlformat, *argv)**

to generate the url which will be used after a little while

**returns**

url

**parameters**

self, urlformat, *argv





------

### ConductorWorker

*service*

public class **ConductorWorker**

Basic worker to associate the client with conductor server.

server URL: http://localhost:8080

#### Methods



> execute

**execute(self, task, exec_function)**

to execute the workflow on conductor server

**returns**

none

**parameters**

self, task, exec_function



> poll_and_execute

**poll_and_execute(self, taskType, exec_function, domain=None)**

to monitor the conductor server, use the attribute: polled to restore the message polled from server.

**returns**

None

**parameters**

self, taskType, exec_function, domain

