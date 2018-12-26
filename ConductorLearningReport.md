# 基本概念

## 1. 基本定义

### 1.1 工作流

​	**工作流（workflows）**，由基于JSON的DSL进行定义，由若干个任务构成的任务集合。



### 1.2 任务

​	**任务（tasks）**，其中，任务是在远程机上执行的控制任务（control tasks）（fork，条件等操作）或应用任务（application tasks）（编码文件等）。

​	所有的任务在被投入工作流之前都需要先进行注册。

​	同一个任务可以被投入不同的工作流中，且被投入工作流的任务又可以分为两类：系统任务（System Tasks）和工人任务（Worker Tasks）





### 1.3 系统任务

​	**系统任务（System Tasks）**，在Conductor服务器的JVM内执行，并由Conductor直接管理，由此实现其可执行性与可扩展性。

​	**任务类型**： 

​	DYNAMIC：动态任务，基于任务中具体输入的表达式来确定的一种工人任务，而不是被静态定义。

​	DECIDE：决策任务，是一种工具实例，用于实现工作的分支的转换。

​	FORK：分支任务，将若干任务构成的任务集合进行分支，每一个子集合都将被并行处理。

​	FORK\_JOIN\_DYNAMIC：同FORK任务，不同在于，FORK\_JOIN\_DYNAMIC是用于产生动态任务集的。（但这里没有说FORK不能处理动态任务，所以到底可以吗？）

​	JOIN：合并任务，作为FORK系列任务的补充，用于合并一个或多个平行的分支

​	SUB\_WORKFLOW：嵌套任务，将一个工作流嵌套为另一工作流的子工作流任务，在具体执行的时候，它将实例化子工作流并等待其完成。

​	EVENT：事件任务，在支持的事件系统中生成一项事件（event）。（如Conductor，SQS）

除此之外，Conductor还提供了专门的API，用于创建用户自定义的任务。可以查看Github文档。





### 1.4 工人任务

​	**工人任务（Worker Tasks）**，由一个或多个应用执行在一个与Conductor相互分离的环境中。

可以用任何语言编写实现。

​	通过REST API端点与Conductor 服务器通信，以此来轮询任务并在执行完成后更新自身的状态。

​	在工作计划中，由**SIMPLE**类型来标识。

​    



## 2. 详细介绍

### 2.1 任务：



**补充说明：**Conductor 维护一个工人任务类型的注册表。因此在工人任务投入工作流之前必须注册该任务的任务类型。



**注册样例：**

```json
{
  "name": "encode_task",
  "retryCount": 3,
  "timeoutSeconds": 1200,
  "inputKeys": [
    "sourceRequestId",
    "qcElementType"
  ],
  "outputKeys": [
    "state",
    "skipped",
    "result"
  ],
  "timeoutPolicy": "TIME_OUT_WF",
  "retryLogic": "FIXED",
  "retryDelaySeconds": 600,
  "responseTimeoutSeconds": 3600
}
```



**变量说明：**

| 变量名                  | 变量描述                                                     | 备注                        |
| ----------------------- | ------------------------------------------------------------ | --------------------------- |
| name                    | Task Type                                                    | 独一无二的                  |
| retryCount              | 抛出Failure后重试次数                                        |                             |
| retryLogic              | 重试的机制和逻辑                                             | *see possible values below* |
| timeoutSeconds          | 规定任务进入IN_PROGRESS状态经过多久之后抛出TIMED_OUT         | 为0表示不设timeout          |
| timeoutPolicy           | 遇到任务timeout后的应对方式                                  | *see possible values below* |
| responseTim-eoutSeconds | 该值大于0时，此次任务更新后如果没有改变状态就将重新被安排。常用于任务轮询但由于errors或network failure而无法完成时 |                             |
| inputKeys               | 任务输入值的集合                                             |                             |
| outputKeys              | 任务输出值的集合                                             |                             |



**补充说明：**

**Retry Logic** 

​	**Fixed**：在**retryDelaySeconds** 后重新安排任务

​	**EXPONENTIAL_BACKOFF**：在**retryDelaySeconds * attempNo** 后重新安排任务

**Timeout Policy**

​	**RETRY**：重新执行任务

​	**TIME_OUT_WF**：结束并抛出**TIMED_OUT**

​	**ALERT_ONLY**：在计数器（**task_timeout**）中进行注册





### 2.2 工作流：

**样例：**  

```json
{
  "name": "encode_and_deploy",
  "description": "Encodes a file and deploys to CDN",
  "version": 1,
  "tasks": [
    {
      "name": "encode",
      "taskReferenceName": "encode",
      "type": "SIMPLE",
      "inputParameters": {
        "fileLocation": "${workflow.input.fileLocation}"
      }
    },
    {
      "name": "deploy",
      "taskReferenceName": "d1",
      "type": "SIMPLE",
      "inputParameters": {
        "fileLocation": "${encode.output.encodeLocation}"
      }

    }
  ],
  "outputParameters": {
    "cdn_url": "${d1.output.location}"
  },
  "schemaVersion": 2
}{
  "name": "encode_and_deploy",
  "description": "Encodes a file and deploys to CDN",
  "version": 1,
  "tasks": [
    {
      "name": "encode",
      "taskReferenceName": "encode",
      "type": "SIMPLE",
      "inputParameters": {
        "fileLocation": "${workflow.input.fileLocation}"
      }
    },
    {
      "name": "deploy",
      "taskReferenceName": "d1",
      "type": "SIMPLE",
      "inputParameters": {
        "fileLocation": "${encode.output.encodeLocation}"
      }

    }
  ],
  "outputParameters": {
    "cdn_url": "${d1.output.location}"
  },
  "schemaVersion": 2
}
```



**变量说明：**

| 变量名            | 描述                                     | 备注                                                         |
| ----------------- | ---------------------------------------- | ------------------------------------------------------------ |
| name              | 工作流名                                 |                                                              |
| description       | 工作流描述                               |                                                              |
| version           | 版本号，由递增的数字表示                 | 在每次开始运行时，如果没有特定标识，将使用有最高版本号的定义 |
| tasks             | 任务集合                                 |                                                              |
| output-Parameters | 用于生成工作流输出的JSON模板             | 如果没有特殊定义，输出将被定义为上一已完成任务的输出         |
| input-Parameters  | 输入参数的列表。用于标识工作流所需的输入 |                                                              |





### 2.3 流内任务：

​	**流内任务（Tasks within Workflow）**,定义了一个任务组以及任务的执行顺序。



**重要变量：**

| 变量名             | 描述                                                         | 备注                                   |
| ------------------ | ------------------------------------------------------------ | -------------------------------------- |
| name               | 任务名，必须是任务表中已注册过的项                           |                                        |
| taskRefer-enceName | 在该任务流中该任务独一无二的别名                             |                                        |
| type               | 任务类型，系统任务类型中的一项                               | 由远程工人完成执行的任务类型为SIMPLE   |
| description        | 任务描述                                                     | 可选                                   |
| optional           | 为true时，如果任务fails，工作流会继续执行，但该任务将反馈COMPLETED_WITH_ERRORS | **true** or **false**，默认情况为false |
| inputPar-ameters   | 定义任务输入的JSON模板                                       |                                        |



### 2.4 接通输入和输出

每当一个新的待执行进程被发起时，服务器都将为工作流传递输入。

工作流的输入往往是基于JSON 的payload（关键信息），格式通常为 ：

```json
${workflow.input...}
```



工作流中的每个任务都是根据inputParameters 模板来给出的。该模板往往会在工作流的定义中进行配置。

inputParameters 是包含用于在工作流的输入或输出中进行指定值定位的特殊参数的一种JSON 片段，且该定位工作往往是在执行中被进行的（？）。



上述**定位方式**如下：

**${SOURCE.input/output.JSONPath}**

| 变量名称     | 描述                                    |
| ------------ | --------------------------------------- |
| SOURCE       | 可以是工作流，也可以是任何人物的参考名  |
| input/output | 由source 的输入或输出决定               |
| JSONPath     | 用于从source 的输入或输出中提取JSON片段 |



**举例：**

预设条件：该任务从该workflow 以及一个名叫”loc_task“的任务二者的输入和输出中获取输入（input）。

```json
{
  "inputParameters": {
    "movieId": "${workflow.input.movieId}",
    "url": "${workflow.input.fileLocation}",
    "lang": "${loc_task.output.languages[0]}",
    "http_request": {
      "method": "POST",
      "url": "http://example.com/${loc_task.output.fileId}/encode",
      "body": {
        "recipe": "${workflow.input.recipe}",
        "params": {
          "width": 100,
          "height": 100
        }
      },
      "headers": {
        "Accept": "application/json",
        "Content-Type": "application/json"
      }
    }
  }
}
```



显然，来自workflow输入的 有movieId、url、recipe；

来自任务”log_task“输出的有 url 内部的fileId、以及lan（language）。



在安排任务时，Conductor 会合并两类输入，并将所有变量具象化后再将其以下述格式作为任务的输入传入。

```json
{
  "movieId": "movie_123",
  "url": "s3://moviebucket/file123",
  "lang": "en",
  "http_request": {
    "method": "POST",
    "url": "http://example.com/file_xxx_yyy_zzz/encode",
    "body": {
      "recipe": "png",
      "params": {
        "width": 100,
        "height": 100
      }
    },
    "headers": {
        "Accept": "application/json",
        "Content-Type": "application/json"
    }
  }
}
```



### 2.5 系统任务

#### 2.5.1 动态任务

**动态任务（Dynamic Task）**：基于任务中具体输入的表达式来确定的一种工人任务，而不是被静态定义



**变量**： 

| name                  | description                                                  |
| --------------------- | ------------------------------------------------------------ |
| dynamicTask-NameParam | 那些被用于调度任务的任务输入中的变量的名字。例如：如果上述变量的值为 ABC，那么下一个被调度的任务就是那个类型为’ABC‘的任务 |



**举例**：

```json
{
  "name": "user_task",
  "taskReferenceName": "t1",
  "inputParameters": {
    "files": "${workflow.input.files}",
    "taskToExecute": "${workflow.input.user_supplied_task}"
  },
  "type": "DYNAMIC",
  "dynamicTaskNameParam": "taskToExecute"
}
```

例子解释：如果工作流接受到的变量**user_supplied_task**是’user_task_2‘的话，那么下一个调度的任务即是user_task_2。



#### 2.5.2 决策任务

**决策任务（Decision）**在功能上接近于cass...switch 语句。



**基本变量：**

| name           | description                                                  |
| -------------- | ------------------------------------------------------------ |
| caseValueParam | 将要被作为一个switch 分支的那个任务的参数。                  |
| decisionCases  | Map where key is possible values of `caseValueParam` with value being list of tasks to be executed. |
| defaultCase    | 一组预设的任务列表，发现在一个决策case中没有匹配值后将执行预设的这些任务。 |



**举例：**

```json
{
  "name": "decide_task",
  "taskReferenceName": "decide1",
  "inputParameters": {
    "case_value_param": "${workflow.input.movieType}"
  },
  "type": "DECISION",
  "caseValueParam": "case_value_param",
  "decisionCases": {
    "Show": [
      {
        "name": "setup_episodes",
        "taskReferenceName": "se1",
        "inputParameters": {
          "movieId": "${workflow.input.movieId}"
        },
        "type": "SIMPLE"
      },
      {
        "name": "generate_episode_artwork",
        "taskReferenceName": "ga",
        "inputParameters": {
          "movieId": "${workflow.input.movieId}"
        },
        "type": "SIMPLE"
      }
    ],
    "Movie": [
      {
        "name": "setup_movie",
        "taskReferenceName": "sm",
        "inputParameters": {
          "movieId": "${workflow.input.movieId}"
        },
        "type": "SIMPLE"
      },
      {
        "name": "generate_movie_artwork",
        "taskReferenceName": "gma",
        "inputParameters": {
          "movieId": "${workflow.input.movieId}"
        },
        "type": "SIMPLE"
      }
    ]
  }
}
```

解释：在该工作流中，是走“Movie”路线还是走“Show”路线，取决于caseValueParam，而caseValueParam又通过值case_value_param取决于工作流的输入值movieType。



#### 2.5.3 分支任务

**分支任务（Fork）**，用于安排平行的任务集。



**参数：**

| name      | description                                                  |
| --------- | ------------------------------------------------------------ |
| forkTasks | 包含多个任务队列的队列。每一个子队列都将被并行执行。而同一子队列中的任务将以串行方式调度。 |



**举例：**

```json
{
  "forkTasks": [
    [
      {
        "name": "task11",
        "taskReferenceName": "t11"
      },
      {
        "name": "task12",
        "taskReferenceName": "t12"
      }
    ],
    [
      {
        "name": "task21",
        "taskReferenceName": "t21"
      },
      {
        "name": "task22",
        "taskReferenceName": "t22"
      }
    ]
  ]
}
```

解释：任务队列在此被分成两个任务流，第一个任务流包含任务“task11”和任务“task12”，第二个任务流包含任务“task21”和任务“task22”。task11和task21将会同时开始执行。



#### 2.5.4 动态分支

**动态分支（Dynamic Fork）**,形同FORK_JOIN 任务



**参数**：

| 变量名                          | 描述                                                         |
| ------------------------------- | ------------------------------------------------------------ |
| dynamicFork-TasksParam          | 参数的name，其指向值是包含多个并行工作流任务的配置的列表     |
| dynamicForkTasks-InputParamName | 参数的name，其值应是带有关键值（Key）的map，map用来匹配待分支任务的参考name和输入值。 |



**举例**：

```json

```



【例子补充】**taskA**的output：

```json

```



#### 2.5.5 连接任务

**连接任务（Join task）**用于一个或多个**fork** 任务分支的结束。



**参数**：

| 变量名 | 描述                                            |
| ------ | ----------------------------------------------- |
| joinOn | 任务参考名的列表，用于记录那些Join 要等待的任务 |



**举例：**

```json
{
    "joinOn": ["taskRef1", "taskRef3"]
}
```



**补充说明：任务的输出项**：

连接任务的输出形式是一个JSON 对象，该对象将会附带内容为任务参考名的关键值，以及另一个fork task 输出的值



#### 2.5.6 子工作流

**子工作流任务（Sub workflow）**允许在一个工作流中嵌套子工作流。



**参数：**

| 参数名           | 描述                                                         |
| ---------------- | ------------------------------------------------------------ |
| subWorkflowParam | 任务参考名的列表，这些参考名属于那些JOIN 任务将要等待完成的任务。 |



**举例：**

```json
{
  "name": "sub_workflow_task",
  "taskReferenceName": "sub1",
  "inputParameters": {
    "requestId": "${workflow.input.requestId}",
    "file": "${encode.output.location}"
  },
  "type": "SUB_WORKFLOW",
  "subWorkflowParam": {
    "name": "deployment_workflow",
    "version": 1
  }
}
```

**补充说明：**当执行完成之后，一个name叫做“deployment_workflow”的任务将被执行。当产生的任务完成后，原任务也将被标记为完成状态。如果子工作流以抛出fail结束，原任务也将被标记为失败，如预先配置允许，任务将进入重试阶段。





#### 2.5.7 等待任务

**等待任务（Wait Task）**可以看作是保留在IN_PROGRESS<u>注册表（？）</u>中的大门。直到任务被内部触发器标记为COMPLETED 或FAILED 状态，该任务才会在IN_PROGRESS中被移除。

调用等待任务需要把任务的type设为**WAIT** 类型。



**参数： 无特定需求**



**等待任务的内部触发器**：任务源码的末端可以用来更新一个任务的结束状态。

Contrib moudle 提供服务器持续监听的一个SQS 集成体，在该集成体中，内置系统可以把信息放置在提前配置好的队列中。当信息被监测到后，它们会被标记为COMPLETED 或FAILED 状态。



**//SQS 队列（SQS Queues）** 

//..



#### 2.5.8 HTTP

一个**HTTP 任务**被用来通过HTTP 于另一个微服务建立通讯。



**参数**：

| 参数名称     | 描述                                                      |
| ------------ | --------------------------------------------------------- |
| uri          | 服务的URI                                                 |
| method       | HTTP 方法。可以是：GET; PUT; POST; DELETE; OPTIONS; HEAD  |
| accept       | 如果需要的话，通过服务器接受header                        |
| contentType  | 文本类型。支持：text/plain，text/html 和 application/json |
| headers      | 存储随请求附加的http headers的map                         |
| body         | 请求的本体                                                |
| *vipAddress* | *When using discovery based service URLs.*                |



**HTTP 任务输出：** 

| name       | 描述                                  |
| ---------- | ------------------------------------- |
| response   | 如果回应出现时，包含该回应的JSON 本体 |
| headers    | 回应的headers                         |
| statusCode | 通过整数标识的状态                    |



**举例：**

使用vipAddress 的输入：

```json
{
  "http_request": {
    "vipAddress": "examplevip-prod",
    "uri": "/",
    "method": "GET",
    "accept": "text/plain"
  }
}
```

使用完整URL 的输入：

```json
{
    "http_request": {
        "uri": "http://example.com/",
        "method": "GET",
        "accept": "text/plain"
    }
}
```

如果请求无法被完成，或者远程服务器返回非成功状态code，该任务将被标记为FAILED。





#### 2.5.9 事件

**事件任务（Event Task）**提供向Conductor或一个内部事件系统（如SQS）发布事件（或信息）的功能。

事件任务会在为工作流或者任务创建事件时发挥巨大作用。



**参数：** 

| name | 描述                                                |
| ---- | --------------------------------------------------- |
| sink | 生成事件的限定名。如conductor 或sqs：sqs_queue_name |

**举例：**

```json
{
    "sink": 'sqs:example_sqs_queue_name'
}
```

当在Conductor下用sink创建一个事件时，事件名遵从以下结构：conductor:<workflow_name>:<task_reference_name>

对于SQS，需使用queue的name，而不是URI。因为Conductor将通过name找到URI。



**Event Task 输入：**

事件任务的输入将会被以payload的形式给出。当一条信息被传入SQS队列后（sink是sqs），这条信息的payload 将会成为任务的输入。

**Event Task 输出：**

event_produced —— 生成事件的name



# 组织架构

## 基本框架

*文档中也有涉及

![](C:\Users\Xuchen\Desktop\conductor-architecture.png)



可以看出，在用户交互的不同操作中调用的API服务是不同的。

任务流的管理由Workflows实现；工作流程或任务的定义由Metadata实现；任务的管理由Tasks实现。

基于以上依赖关系，Conductor提供Workflow, Task, Decider, Queue 四项服务。

同时，由Dynomite 作为存储后端，承担存储的功能。

**PS：**Dynomite —— 与Conductor 同为Netflix 开发的工具，根据亚马逊的Dynamo设计，是一个高可用、高性能、支持跨数据中副本的分布式存储代理层。



## 运行模式

![](C:\Users\Xuchen\Desktop\overview.png)

**文档复读：**

由Worker实现的Tasks通过API层进行通信。

Worker通过实现可由业务流程引擎调用的REST端点或实现定期检查待处理任务的轮询机制来实现此目的。

Worker是幂等无状态的功能。轮询模型允许我们处理worker背后的压力，并在可能的情况下根据队列深度提供自动可扩展性。

Conductor提供API来检查可用于自动调整工作实例的每个工作人员的工作负载大小。





# 事件处理

## 1.介绍

​	Conductor 的事件（event）在工作流之间提供了<u>松散耦合</u>（？)以及对在外部系统生产或消费的事件的支持。

具体包括：

 	1. 同时支持在外部系统（如：SQS等）或内部为Conductor 产生事件或消息。
 	2. 在发生匹配某种预设条件的事件后，可启动工作流。



​	除此之外，Conductor 提供**子工作流（SUB_WORKFLOW）**，从而实现在父工作流中嵌套子工作流。

​	**事件支持（Eventing supports）**提供了类似的功能，且不需要显式地添加依赖，同时还提供了即发即弃（**fire-and-forget**）的样式集成。





## 2. 事件任务

**事件任务（Event Task）**，提供了将事件或消息发布到Conductor或一个像SQS的内部事件系统的功能。

事件任务往往会在为工作流和任务创建基于事件的依赖项时发挥重大作用。





## 3. 事件处理程序

**事件处理程序（Event Handlers）**是事先注册的监听器，当一种匹配的事件发生时，事件处理程序将会执行下述动作中的一种：

 1. 启动一个工作流；

 2. 挂掉（fail）一项任务

 3. 完成一项任务

**PS**：事件处理程序可以被预设为监听Conductor事件或者一项内部事件（如：SQS）。

​	

**配置方式：**事件处理程序通过/event/API 配置



**结构规范：**

```json
{
    "name": "descriptive unique name", 
    "event": "event_type:event_location",
    "condition": "boolean condition",
    "actions": ["see examples below"]
}
```



**约束条件：**

​	**约束条件（condition）**是最终必须得出布尔值的表达式。Javascript 语法也可以用于评估约束条件，该评估是基于**反馈信息（payload）**的。只有当约束条件被评估位true 时，动作才算执行完成。



**举例**：

**payload：**

```json
{
    "fileType": "AUDIO",
    "version": 3,
    "metadata": {
       length: 300,
       codec: "aac"
    }
}
```

**评估处理：**

.version > 1					————		true

.version >10 					————		false

.metadata.length == 300 		————		true



**动作（Actions）**实例：

**启动一个工作流：**

```json
{
    "action": "start_workflow",
    "start_workflow": {
        "name": "WORKFLOW_NAME",
        "version": <optional>
        "input": {
            "param1": "${param1}" 
        }
    }
}
```

**完成一个任务：**

```json
{
    "action": "complete_task",
    "complete_task": {
      "workflowId": "${source.externalId.workflowId}",
      "taskRefName": "task_1",
      "output": {
        "response": "${source.result}"
      }
    },
    "expandInlineJSON": true
}
```

**挂掉（Fail）一个任务：**

```json
{
    "action": "fail_task",
    "fail_task": {
        "workflowId": "${source.externalId.worlflow}",
        "taskRefName": "task_1",
        "output": {
            "response": "${source.result}"
        }
    },
    "expandInlineJSON": true
}
```



上述内容的输入或输出均符合工作流的表达式。



# 总结：

​	总的来说，Conductor提供了完善的任务以及工作流的定义和编制管理，很好的完成了其本职工作。

​	从开发人员互动的角度看，由于Conductor 的语法实现是基于JSON的，再加上具体实现中往往依靠于具象的任务或工作，因此无论是写还是读，Conductor的代码部分都是比较易于理解的，（只要记住参数的功能描述）。除此之外，正因为其代码实现是基于JSON的，我们此次的项目（压力测试）也得以通过自定测试的实现模板，并将其通过parser翻译为JSON的具体形式。

​	从实现的角度看，可以把Conductor 看作一个**水管工**。Worker Task是直管道，工作仅仅就是完成**任务**（Task），上边让它做什么它就要做什么。而System Task则代表所有的功能性管道，掌管转弯、分支、或者合并等工作，控制水流即任务的走向和流程。当然这都是得益于系统任务中包含分支、合并、决策等多种具体的实现。（虽然目前Conductor的任务流确实像水管一样不存在循环。）

​	而这种划分在一定程度上也可以看作是管理维与具体工作维之间的划分。





# 疑问：

1. 原文档将worker tasks 又分为了System tasks 和Worker tasks，且在定义中又将系统任务中的DYNAMIC 任务描述为一种worker task ？？

   工人任务在这里到底该怎么理解或分类？


2.  vipAddress 是啥啊？
