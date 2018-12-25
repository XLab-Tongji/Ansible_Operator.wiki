## 云计算平台

NIST对云计算平台的定义：

> 云计算是一种资源的服务模式，该模式可以实现随时随地、便捷地按需地从可配置计算资源共享池中获取所需的资源（如网络、服务器、存储、应用及服务），资源能够快速供应并释放，大大减少了资源管理工作开销，你甚至可以再也不用理会那些令人头痛的传统服务供应商了

经典云计算架构包括：IaaS(Infrastructure as a Service，基础设施即服务)、PaaS(Platform as a service，平台即服务)、SaaS(Software as a Service，软件即服务)。

- IaaS层为基础设施运维人员服务，提供计算、存储、网络及其他基础资源，云平台使用者可以在上面部署和运行包括操作系统和应用程序在内的任意软件，无需再为基础设施的管理而分心
- PaaS层为应用开发人员服务，提供支撑应用所需的软件运行时环境、相关工具与服务，如数据库服务、日志服务、监控服务等，让应用开发者可以专注于核心业务的开发。
- SaaS层为一般用户服务，提供了一套完整可用的软件系统，让一般用户无需关注技术细节，只需通过浏览器、应用客户端等方式就能使用部署在云上的应用服务。

![](./image/lk/cloud.png)

缺点：

- IaaS的发展主要以虚拟机为最小粒度的资源调度单位，出现了资源利用率低、调度分发缓慢、软件栈环境不统一等一系列问题
- PaaS通常在应用架构选择、支持的软件环境服务方面有较大的限制，这带来了应用与平台无法解耦、应用运行时环境局限性强、运维人员控制力下降的问题



使用容器部署应用的优点：

传统部署应用程序的方式，一般是使用操作系统自带的包管理器在主机上安装应用依赖，之后再安装应用程序。这无疑将应用程序的可执行文件、应用的配置、应用依赖库和应用的生命周期与宿主机操作系统进行了紧耦合。在此情境下，可以通过构建不可改变的虚拟机镜像版本，通过镜像版本实现可预测的发布和回滚，但是虚拟机实在是太重量级了，且镜像体积太庞大，便捷性差。

使用容器部署的方式是基于操作系统级虚拟化而不是硬件级虚拟化方法来部署容器。容器之间彼此隔离并与主机隔离：它们具有自己的文件系统，不能看到彼此的进程，并且它们所使用的计算资源是可以被限制的。它们比虚拟机更容易构建，并且因为它们与底层基础架构和主机文件系统隔离，所以它们可以跨云和操作系统快速分发。

由于容器体积小且启动快，因此可以在每个容器镜像中打包一个应用程序。这种一对一的应用镜像关系拥有很多好处。使用容器，不需要与外部的基础架构环境绑定, 因为每一个应用程序都不需要外部依赖，更不需要与外部的基础架构环境依赖。完美解决了从开发到生产环境的一致性问题。

![](./image/lk/diff.png)

容器同样比虚拟机更加透明，这有助于监测和管理。尤其是容器进程的生命周期由基础设施管理，而不是由容器内的进程对外隐藏时更是如此。最后，每个应用程序用容器封装，管理容器部署就等同于管理应用程序部署。



## Docker

> Docker：以Docker容器为资源分割和调度的基本单位，封装整个软件运行时环境，为开发者和系统管理员设计的，用于构建、发布和运行分布式应用的平台。

![](./image/lk/eco.png)

#### 容器技术的好处：

- 持续部署与测试
- 跨云平台支持
- 环境标准化和版本控制
- 高资源利用率与隔离
- 容器跨平台性与镜像
- 易于理解且易用
- 应用镜像仓库

#### Docker 容器本质上是宿主机上的进程:

- 通过namespace实现了资源隔离
- 通过cgroups实现了资源限制
- 通过写时复制机制(copy-on-write)实现了高效的文件操作

#### 背后的内核知识[namespace]

Linux 内核提供了6种namespace隔离的系统调用：

![](./image/lk/namespace.png)

实际上，Linux内核实现namespace 的一个主要目的，就是实现轻量级虚拟化(容器)服务。在同一个namespace下的进程可以感知彼此的变化，而对外界的进程一无所知。这样就可以让容器中的进程产生错觉，仿佛自己置身于一个独立的系统环境中，以达到独立和隔离的目的。

总结：namesapce 通过系统调用构建一个相对隔离的shell环境，也可以称之为简单的“容器”

##### Network

network namespace 主要提供了关于网络资源的隔离，包括网络设备、IPv4和IPv6协议栈、IP路由表、防火墙、/proc/net目录、/sys/class/net目录、套接字(socket)等。一个物理的网络设备最多存在于一个network namespace中，可以通过创建veth pair（虚拟网络设备对：有两端，蕾丝管道，如果数据从一端传入另一端也能接收到，反之亦然）在不同的network namespace间创建通道，以达到通信的目的。

network namespace指的未必是真正的网络隔离，而是把网络独立出来，给外部用户一种透明的感觉，仿佛在与一个独立网络实体进行通信。为了达到该目的，容器的经典做法就是创建一个veth pair，一端放置在新的namespace中，通常命名为eth0，一端放在原先的namespace中连接物理设备，再通过把多个设备接入网桥或原来的路由转发，来实现通信的目的。

Docker 网络示意图：

![](./image/lk/net.png)

####背后的内核知识[cgroups]

cgroups 不仅可以限制被namespace隔离起来的资源，还可以为资源设置权重、计算使用量、操控任务（进程或线程）启停等：

> cgroups是Linux内核提供的一种一种机制，这种机制可以根据需求把一系列系统任务及其子任务整合（或分隔）到按资源划分等级的不同组内，从而为系统资源管理提供一个统一的框架

本质上来说，cgroups是内核附加在程序上的一系列钩子(hook)，通过程序运行时对资源的调度出发相应的钩子以达到资源追踪和限制的目的。

从单个任务的资源控制到操作系统层面的虚拟化，cgroups提供了以下四大功能。

- 资源限制：cgroups可以对任务使用的资源总额进行吸纳之，如设定应用运行时使用内存的上限，一旦超过这个配额就发出OOM(Out of Memory)提示。
- 优先级分配：通过分配的CPU时间片数量及磁带IO带宽大小，实际上就相当于控制了任务运行的优先级。
- 资源统计：cgoups可以统计系统的资源使用量，如CPU使用时长、内存用量等，这个功能非常适用于计费。
- 任务控制：cgroups可以对任务执行挂起、恢复等操作。

#### Docker架构

Docker 使用了传统的client-server架构模式。用户通过Docker client与Docker daemon建立通信，并将请求发送给后者。而Docker的后端是松耦合结构，不同模块各司其职，有机组合，完成用户的请求。

#### Docker镜像

Docker镜像是一个只读的Docker容器模版，含有启动Docker容器所需的文件系统结构及其内容，因此是启动一个Docker容器的基础。Docker镜像的文件内容以及一些运行Docker容器的配置文件组成了Docker容器的静态文件系统运行环境。

rootfs 是Docker容器在启动时内部进程可见的文件系统，即Docker容器的根目录。rootfs通常包含一个操作系统运行所需的文件系统，例如可能包含典型的类Unix操作系统中的目录系统，如/dev、/proc、/bin、/etc、/lib、/usr、/tmp及运行Docker容器所需的配置文件、工具等。Docker daemon为Docker容器挂载rootfs时，将rootfs设为只读模式，在挂载完毕之后，利用联合挂载(union mount)技术在已有的只读rootfs上再挂载一个读写层。这样，可读写层处于Docker容器文件系统的最顶层，其下可能联合挂载多个只读层，只有在Docker容器运行过程中文件系统发生变化时，才会把变化的文件内容写到可读写层，并隐藏只读层中的老版本文件。



## 命令

命令结构图：

![](./image/lk/cmd.png)

- 查找镜像：`docker search <name>`

- 启动容器：`run <options> <image-name>`

  - 将容器内的端口暴露给宿主机：`-p <host-port>:<container-port>` 

    > `docker run -d --name redisHostPort -p 6379:6379 redis:latest`
    >
    > 默认暴露在0.0.0.0, 也可暴露于特定端口，如 *-p 127.0.0.1:6379:6379*
    >
    > 如果`docker run -d --name redisDynamic -p 6379 redis:latest`, 即没有指定宿主机的端口地址，则暴露于一个随机的端口，可通过`docker port <friendly-name> <port>` 或者 `docker ps` 查看

  - 挂载数据卷： `-v <host-dir>:<container-dir>` 

- 有关运行中容器的细节 `docker inspect <friendly-name|container-id>`

- 容器输出到standard error 或 standard out 中的内容`docker logs <friendly-name|container-id>`



---

- 生成docker镜像：`docker build -t <build-directory>` ，其中 -t 代表镜像的别名和标签（一般是版本号），例如：`docker build -t webserver-image:v1 .`

- http访问docker：`curl docker`

- 选择基础镜像：`FROM <image-name>:<tag>`，建议选用一个指定的镜像版本，不要使用`latest`
- 将宿主机的文件拷贝进镜像内：`COPY <src> <dest>`
- 执行指令：`RUN <command>`
- 暴露端口：`EXPOSE <port>`，可以一次性暴露多个端口：`EXPOSE 80 433` 或 `EXPOSE 7000-8000`

- 当容器运行时执行命令：`CMD ["cmd", "-a", "arga value", "-b", "argb-value"]` ， 例如：`CMD ["nginx", "-g", "daemon off;"]`

- Dockerfile示例：

  ```dockerfile
  FROM node:10-alpine
  
  RUN mkdir -p /src/app
  
  WORKDIR /src/app
  
  COPY package.json /src/app/package.json
  
  RUN npm install
  
  COPY . /src/app
  
  EXPOSE 3000
  
  CMD ["npm", "start"]
  ```

- docker run 时设置环境变量：

  ```bash
  $ docker run -d --name my-production-running-app -e NODE_ENV=production -p 3000:3000 my-nodejs-app
  ```



---

- Onbuild : 第一次docker build的时候不执行，而是在该镜像被用于构建其他镜像时执行

  - 用于构建基础镜像的dockerfile

    ```dockerfile
    FROM node:7
    RUN mkdir -p /usr/src/app
    WORKDIR /usr/src/app
    ONBUILD COPY package.json /usr/src/app/
    ONBUILD RUN npm install
    ONBUILD COPY . /usr/src/app
    CMD [ "npm", "start" ]
    ```

  - 用刚刚构建的基础镜像构建新的docker镜像

    ```dockerfile
    FROM node:7-onbuild
    EXPOSE 3000
    ```



---

- dockerignore: 用法等同gitignore，在`docker build . `的时候忽略某些文件



---

- 创建数据容器，并将容器的 `/config` 作为数据卷：`docker create -v /config --name dataContainer busybox`

- 将宿主机内的文件拷贝到容器中 `docker cp config.conf dataContainer:/config/`

- 将数据卷挂在到其他容器中(理解是：在数据卷容器中启动新的容器)，其中，新的容器对应的数据卷路径若存在，则将被覆盖

  ```bash
  $ docker run --volumes-from dataContainer ubuntu ls /config
  ```

  注：如果ubuntu容器中/config存在的话则被覆盖

  ```bash
  $ docker run --volumes-from dataContainer ubuntu ls /config
  config.conf
  ```

- 如果需要把数据容器移到其他宿主机上，则需要Export / Import

  ```bash
  $ docker export dataContainer > dataContainer.tar
  ```

  将数据容器导入到docker内：

  ```bash
  $ docker import dataContainer.tar
  ```



---

- 连接另一个容器：`--link <container-name|id>:<alias>` ，在这个操作中，docker会进行两步操作：

  - 设置相关环境变量

  ```bash
  $ docker run --link redis-server:redis alpine env
  PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
  HOSTNAME=daabade5b990
  REDIS_PORT=tcp://172.18.0.2:6379
  REDIS_PORT_6379_TCP=tcp://172.18.0.2:6379
  REDIS_PORT_6379_TCP_ADDR=172.18.0.2
  REDIS_PORT_6379_TCP_PORT=6379
  REDIS_PORT_6379_TCP_PROTO=tcp
  REDIS_NAME=/xenodochial_goldwasser/redis
  REDIS_ENV_GOSU_VERSION=1.10
  REDIS_ENV_REDIS_VERSION=4.0.11
  REDIS_ENV_REDIS_DOWNLOAD_URL=http://download.redis.io/releases/redis-4.0.11.tar.gz
  REDIS_ENV_REDIS_DOWNLOAD_SHA=fc53e73ae7586bcdacb4b63875d1ff04f68c5474c1ddeda78f00e5ae2eed1bbb
  HOME=/root
  ```

  - 更新Hosts文件

  ```bash
  $ docker run --link redis-server:redis alpine cat /etc/hosts
  127.0.0.1       localhost
  ::1     localhost ip6-localhost ip6-loopback
  fe00::0 ip6-localnet
  ff00::0 ip6-mcastprefix
  ff02::1 ip6-allnodes
  ff02::2 ip6-allrouters
  172.18.0.2      redis cf73c6d878ec redis-server
  172.18.0.3      b502ee333988
  ```



---

- 创建network：`docker network create backend-network`

- 启动容器并与已创建的network连接，

  ```bash
  $ docker run -d --name=redis --net=backend-network redis
  ```

> 注意：network 不会像 link 那样添加新的环境变量和更改hosts文件，而是通过一个嵌入在docker内的DNS nameserver来进行转换，这个DNS server地址被赋值给所有容器，所有容器均可以通过`127.0.0.11`来访问这个DNS server。当容器试图通过别名来访问其他容器时，DNS server会返回正确容器的IP地址，例如：
>
> ```bash
> $ docker run --net=backend-network alpine ping -c1 redis
> PING redis (172.19.0.2): 56 data bytes
> 64 bytes from 172.19.0.2: seq=0 ttl=64 time=0.077 ms
> 
> --- redis ping statistics ---
> 1 packets transmitted, 1 packets received, 0% packet loss
> round-trip min/avg/max = 0.077/0.077/0.077 ms
> ```

- 将正在运行的容器与已经创建的network连接

  ```bash
  $ docker network connect frontend-network redis
  ```

- 赋予接入network的容器别名

  ```bash
  $ docker network connect --alias db frontend-network2 redis
  ```

> 注意，当使用link时，link所赋予的别名仅在创建link的容器内有效，而network所赋予的别名使得在整个network内均可以使用这个别名查询到对应的IP地址，例如：
>
> ```bash
> $ docker run --net=frontend-network2 alpine ping -c1 db
> PING db (172.21.0.2): 56 data bytes
> 64 bytes from 172.21.0.2: seq=0 ttl=64 time=0.096 ms
> 
> --- db ping statistics ---
> 1 packets transmitted, 1 packets received, 0% packet loss
> round-trip min/avg/max = 0.096/0.096/0.096 ms
> ```

- 列出宿主机上的所有network：`docker network ls`

- 查看已连接到network的容器以及他们的IP地址，例：

  ```bash
  $ docker network inspect frontend-network
  ```

- 与network断开连接，例：

  ```bash
  $ docker network disconnect frontend-network redis
  ```



---

- 利用数据卷，使得容器可访问宿主机上的某个目录：

  ```bash
  $ docker run  -v /docker/redis-data:/data --name r1 -d redis redis-server --appendonly yes
  # redis-server --appendonly yes 即令redis开启持久化存储
  $ cat data | docker exec -i r1 redis-cli --pipe
  # data中的内容为：SET Key0 Value0
  # 即将data中的数据作为redis pipe的输入流，执行插入数据
  $ ls /docker/redis-data
  appendonly.aof
  # redis容器中的数据在本地可被访问
  ```

- 已经被挂载在某个容器上的数据卷仍可被其他容器挂载：

  ```bash
  $ docker run  -v /docker/redis-data:/backup ubuntu ls /backup
  appendonly.aof
  ```

- 通过`--volumes-from` 指令，可以将其他容器内挂载数据卷的映射关系应用在新启动的容器内，而不必知晓其路径关系，避免因为路径错误而出错

  ```bash
  $ docker run --volumes-from r1 -it ubuntu ls /data
  appendonly.aof
  ```

- 可以为数据卷添加只读限制：

  ```bash
  $ docker run -v /docker/redis-data:/data:ro -it ubuntu rm -rf /data
  rm: cannot remove '/data/appendonly.aof': Read-only file system
  ```



---

- Docker会追踪标准输出(Standard Out)以及标准错误输出(Standard Error outputs)，可通过docker client访问

  ```bash
  $ docker run -d --name redis-server redis
  19feb06aec93c7b04b42e5affd17eecdf5785730c43076600a120810b3e0614c
  $ docker logs redis-server
  1:C 07 Oct 17:58:18.958 # oO0OoO0OoO0Oo Redis is starting oO0OoO0OoO0Oo
  1:C 07 Oct 17:58:18.959 # Redis version=4.0.11, bits=64, commit=00000000, modified=0, pid=1, just started
  # ...... other logs
  ```

- 默认情况下，log采用JSON格式存储在宿主机上，这可能会导致log文件过大填满硬盘

- 可将log重定向到Syslog：

  ```bash
  $ docker run -d --name redis-syslog --log-driver=syslog redis
  ```

- 关闭logging：

  ```bash
  $ docker run -d --name redis-none --log-driver=none redis
  ```

- 检查某个容器采用的log配置(logginig configurtion):

  ```bash
  $ docker inspect --format '{{ .HostConfig.LogConfig }}' redis-server
  {json-file map[]}
  $ docker inspect --format '{{ .HostConfig.LogConfig }}' redis-syslog
  {syslog map[]}
  $ docker inspect --format '{{ .HostConfig.LogConfig }}' redis-none
  {none map[]}
  ```



---

- 当容器发生错误终止时(exit with a non-zero exit code)，docker可以自动尝试重启容器一定次数，参数为`--restart=on-failure:#` ，例子(当错误退出时重启三次)：

  ```bash
  $ docker run -d --name restart-3 --restart=on-failure:3 scrapbook/docker-restart-example
  ```

- 可以在logs中查看信息

  ```bash
  $ docker logs restart-3
  Mon Oct 8 04:49:56 UTC 2018 Booting up...
  Mon Oct 8 04:49:58 UTC 2018 Booting up...
  Mon Oct 8 04:50:00 UTC 2018 Booting up...
  Mon Oct 8 04:50:01 UTC 2018 Booting up...
  ```

- docker也可以一直尝试重启容器，直到被显式地停止:

  ```bash
  $ docker run -d --name restart-always --restart=always scrapbook/docker-restart-example
  ```



----

- 当启动容器时，可以为容器添加标签，一个容器可以被添加上若干个标签，`-l =<value>` ，例：

  ```bash
  $ docker run -l user=12345 -d redis
  # 为容器添加一个id为12345的user标签
  ```

- 当添加多个标签时，可以从文件输入标签，每个标签占一行，例：

  ```bash
  $ echo 'user=123461' >> labels && echo 'role=cache' >> labels
  $ cat labels
  user=123461
  role=cache
  $ docker run --label-file=labels -d redis
  a6caf3a1350e4856f805fdb0314b7196fa7cad3e216e9c99b0c85ddf5bd26d55
  ```

- 在写Dockerfile的时候可以通过 `LABEL` 来赋予docker镜像标签，其中，当要赋予多个标签时，需要用 `\` 来进行分隔，例：

  ```bash
  LABEL vendor=Katacoda \ com.katacoda.version=0.0.5 \ com.katacoda.build-date=2016-07-01T10:47:29Z \ com.katacoda.course=Docker
  ```

- 利用inspect来查看容器或镜像的metadata：

  ```bash
  $ docker inspect -f "{{json .Config.Labels }}" rd
  {"com.katacoda.created":"automatically","com.katacoda.private-msg":"magic","user":"scrapbook"}
  $ docker inspect -f "{{json .ContainerConfig.Labels }}" katacoda-label-example
  {"com.katacoda.build-date":"2015-07-01T10:47:29Z","com.katacoda.course":"Docker","com.katacoda.private-msg":"HelloWorld","com.katacoda.version":"0.0.5","vendor":"Katacoda"}
  ```

- 利用lable来查看容器进程或镜像，注意标签值是大小写敏感的，例：

  ```bash
  $ docker ps --filter "label=user=scrapbook"
  CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
  5c6bee48f985        redis               "docker-entrypoint.s…"   27 minutes ago      Up 27 minutes       6379/tcp            rd
  $ docker images --filter "label=vendor=Katacoda"
  REPOSITORY               TAG                 IMAGE ID            CREATED             SIZE
  katacoda-label-example   latest              9df5508251c4        26 minutes ago      84.1MB
  ```

- 在启动daemon实例时，也可以为其添加标签

  ```bash
  docker -d \
    -H unix:///var/run/docker.sock \
    --label com.katacoda.environment="production" \
    --label com.katacoda.storage="ssd"
  ```



---

- 利用一个YAML文件可以编排docker容器的启动，任何在`docker run` 中跟着的参数都可以作为属性写在这个YAML文件中，格式为：

  ```yaml
  container_name:
    property: value
      - or options
  ```

- 例子(在这个例子中，先是利用DockerFile构造了镜像，然后利用镜像启动了web容器，另外再利用redis基础镜像启动了一个redis容器)：

  ```bash
  web:
    build: .
  
    links:
      - redis
  
    ports:
      - "3001"
      - "8000"
  
  redis:
    image: redis:alpine
    volumes:
      - /var/redis/data:/data
  ```

- 利用`up` 指令启动编排好的容器，当启动其中某一个特定容器时，可以指定容器名`up <name>` 。例：

  ```bash
  $ docker-compose up -d
  ```

- 查看启动的容器：

  ```bash
  $ docker-compose ps
  ```

- 查看log：

  ```bash
  $ docker-compose logs
  ```

- 可以控制启动的docker容器数量，当少于要求时，会启动多个容器，当多于要求时，会将多启动的容器停止和移除，例子：

  ```bash
  $ docker-compose scale web=3
  WARNING: The scale command is deprecated. Use the up command with the --scale flag instead.
  Starting tutorial_web_1 ... done
  Creating tutorial_web_2 ... done
  Creating tutorial_web_3 ... done
  $ docker-compose scale web=1
  WARNING: The scale command is deprecated. Use the up command with the --scale flag instead.
  Stopping and removing tutorial_web_2 ... done
  Stopping and removing tutorial_web_3 ... done
  ```

- 可以停止和移除所有编排好的容器，例：

  ```bash
  $ docker-compose stop
  Stopping tutorial_web_1   ...
  Stopping tutorial_web_1   ... done
  Stopping tutorial_redis_1 ... done
  $ docker-compose rm
  Going to remove tutorial_web_1, tutorial_redis_1
  Are you sure? [yN] y
  Removing tutorial_web_1   ... done
  Removing tutorial_redis_1 ... done
  ```



---

- 查看运行中的容器的状态，命令会启动一个新的terminal，ctrl + c退出，例子：

  ```bash
  $ docker stats nginx
  ```

- 当启动了一定数量容器时，可以利用如下指令查看所有容器的状态：

  ```bash
  $ docker ps -q | xargs docker stats
  ```

  或者：

  ```bash
  $ docker stats $(docker ps -q)
  ```



---

- 多阶段构造(Multi-Stage Docker Image)，利用中间步骤生成的镜像作为基础镜像，来一步一步生成最终的镜像，例子(首先创建一个golang基础镜像，再把其二进制文件拷贝进经过优化的第二个镜像，这样在最终生成的镜像中不包括开发所需要的golang环境)：

  ```bash
  # First Stage
  FROM golang:1.6-alpine
  
  RUN mkdir /app
  ADD . /app/
  WORKDIR /app
  RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o main .
  
  # Second Stage
  FROM alpine
  EXPOSE 80
  CMD ["/app"]
  
  # Copy from first stage
  COPY --from=0 /app/main /app
  ```



---

- 利用`--format` 来控制docker ps的输出，例：

  ```bash
  $ docker ps --format '{{.Names}} container is using {{.Image}} image'
  clever_villani container is using redis image
  $ docker ps --format 'table {{.Names}}\t{{.Image}}'
  NAMES               IMAGE
  clever_villani      redis
  ```

- 也可在inspect中进行规范输出：

  ```bash
  $ docker ps -q | xargs docker inspect --format '{{ .Id }} - {{ .Name }} - {{ .NetworkSettings.IPAddress }}'
  d0e6d55473972788d5d4e53a45183af4ab4058babd8aaaa8405e088e6f094f43 - /clever_villani - 172.18.0.2
  ```



---

- swarm模式会将docker切换为多宿主机集群意识引擎(multi-host cluster-aware engine)。第一个初始化为Swarm Mode的节点会成为manager，当新节点加入时，新节点则能在manager节点和worker节点中进行转换。为了保证高可用性，需要在生产环境中启动3-5个manager。

- 当swarm mode启动后，如果一个宿主机挂了，则在该宿主机上运行的容器将会被重新分配至其他可用的节点

- 通过向manager节点请求token，可以将一个节点加入集群

  ```bash
  # 新加入的worker节点：
  $ token=$(docker -H 172.17.0.118:2345 swarm join-token -q worker) && echo $token
  SWMTKN-1-4b77svzqxdrpkwwdtaq1fe1iucl965b3ujgce0rjy1uhlohbrq-9rd9215e0a8arf2r14lvibxta
  $ docker swarm join 172.17.0.118:2377 --token $token
  This node joined a swarm as a worker.
  ```

  ```bash
  # manager节点：
  $ docker node ls
  ID                            HOSTNAME            STATUS              AVAILABILITY        MANAGER STATUS      ENGINE VERSION
  u7a429m4n3j4wd3qf3faqo5d6 *   host01              Ready               Active              Leader              18.03.1-ce
  ofn1dp4thozldmm5zudgp1i2i     host02              Ready               Active                                  18.03.1-ce
  ```

- 可以通过Overlay Network创建一个network，可供所有宿主机上的容器访问，其本质是一个Virtual Extensible LAN (VXLAN)。例子创建了一个叫做skynet的overlay network，所有注册了该网络的容器均可访问，而不管这些容器实际上部署在哪一个节点

  ```bash
  $ docker network create -d overlay skynet
  ```

- service是比container更高层级的概念

  >  A service allows you to define how applications should be deployed at scale. By updating the service, Docker updates the container required in a managed way.

- 启动一个docker service，并运行两个应用实例

  ```bash
  $ docker service create --name http --network skynet --replicas 2 -p 80:80 katacoda/docker-http-server
  dma7sjv1vzps4hof78ddpcmai
  overall progress: 2 out of 2 tasks
  1/2: running   [==================================================>]
  2/2: running   [==================================================>]
  verify: Service converged
  ```

- 查看某一service启动的task：

  ```bash
  $ docker service ps http
  ID                  NAME                IMAGE                                NODE                DESIRED STATE       CURRENT STATE            ERROR           PORTS
  i5qaftzfqqql        http.1              katacoda/docker-http-server:latest   host02              Running             Running 11 minutes ago
  hr1reepv33sq        http.2              katacoda/docker-http-server:latest   host01              Running             Running 11 minutes ago
  ```

- 查service configuration

  ```bash
  $ docker service inspect --pretty http
  ```

- 在节点上查看在该节点上运行的task，这里self指manager节点

  ```bash
  $ docker node ps self
  ```

- 查看某个节点上运行的task，示例(此例子中查看manager节点运行task)：

  ```bash
  $ docker node ps $(docker node ls -q | head -n1)
  ID                  NAME                IMAGE                                NODE                DESIRED STATE       CURRENT STATE            ERROR           PORTS
  hr1reepv33sq        http.2              katacoda/docker-http-server:latest   host01              Running             Running 22 minutes ago
  aq4aiacdgtjs        http.4              katacoda/docker-http-server:latest   host01              Running             Running 4 minutes ago
  ```



> - **Node**: A Node is an instance of the Docker Engine connected to the Swarm. Nodes are either managers or workers. Managers schedules which containers to run where. Workers execute the tasks. By default, Managers are also workers.
> - **Services**: A service is a high-level concept relating to a collection of tasks to be executed by workers. An example of a service is an HTTP Server running as a Docker Container on three nodes.
> - **Load Balancing**: Docker includes a load balancer to process requests across all containers in the service.

- 调整某个service运行的task的数量：

  ```bash
  $ docker service scale http=5
  http scaled to 5
  overall progress: 5 out of 5 tasks
  1/5: running
  2/5: running
  3/5: running
  4/5: running
  5/5: running
  verify: Service converged
  ```
