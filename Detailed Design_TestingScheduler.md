# Detailed Design (详细设计规约)

*(Note: Not all sections are required, just need to select some necessary sections according to your project.)*



## Process Flow Design （过程流设计）

![process](./image/detailed_design/TestingScheduler.png)



## Class Design (类设计)





![Testing-scheduler](E:/%23ImportantFiles/CodeProject/Ansible_Operator.wiki/image/qxc/ClassDiagram_TS.png)





------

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

