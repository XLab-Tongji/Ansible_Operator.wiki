# Ansible Docs Summary

> ansible是一种自动化运维工具，基于Python开发，集合了众多运维工具（puppet、cfengine、chef、func、fabric）的优点，实现了批量系统配置、批量程序部署、批量运行命令等功能。



### Installation related

- ansible默认通过SSH协议管理机器，所以在一台电脑上安装好之后，就可以通过这台电脑管理一组远程的机器，在远程被管理的机器上，不需要安装运行任何软件，因此升级Ansible版本也不会有太多问题。

- 建议使用系统的软件包管理器安装Ansible

- Windos 不能被用作控制主机
- 通常使用ssh与托管节点通信，默认使用 sftp（ SSH File Transfer Protocol ）。如果 sftp 不可用，可在 ansible.cfg 配置文件中配置成 scp 的方式。

> 详细安装过程参见 https://ansible-tran.readthedocs.io/en/latest/docs/intro_installation.html

使用SSH Key 来授权：

```bash
$ ssh-agent bash
bash-3.2$ ssh-add ~/.ssh/id_rsa
```

Ansible 默认使用SSH Key，所以需要将自己的 public SSH Key 添加到系统中的 `~/.ssh/authorized_keys` 中

Ansible会默认假定使用 SSH Key，也可以使用密码，通过在需要的地方添加 `–ask-pass` 选项来启用密码验证。如果使用了sudo 特性，当sudo需要密码时，也同样适当的提供了–ask-sudo-pass选项。

#####配置文件的位置

```bash
/etc/ansible/ansible.cfg
```

##### 主机清单配置文件

```bash
[webservers]      // 主机组名，包含下面的主机
192.168.1.100
192.168.1.110
[manager]
192.168.1.101
```

##### 主要程序的位置(mac 下)

```bash
/usr/local/bin/ansible
/usr/lcoal/bin/ansible-playbook
/usr/local/bin/ansible-doc
```



### Inventory

- Ansible 可同时操作属于一个组的多台主机，组和主机之间的关系通过 inventory 文件配置。默认的文件位置为 `/etc/ansible/hosts` 。除默认文件外，还可以同时使用多个 inventory 文件，也可以从动态源，或云上拉取 inventory 配置信息。

- 一个典型配置文件如下：

  ```bash
  mail.example.com
  
  [webservers]
  foo.example.com
  bar.example.com
  
  [dbservers]
  one.example.com
  two.example.com
  three.example.com
  ```

  - 方括号[]中是组名,用于对系统进行分类，便于对不同系统进行个别的管理.

  - 一个系统可以属于不同的组，比如一台服务器可以同时属于 webserver组 和 dbserver组。这时属于两个组的变量都可以为这台主机所用

  - 如果有主机的SSH端口不是标准的22端口,可在主机名之后加上端口号,用冒号分隔

    ```bash
    badwolf.example.com:5309
    ```

  - 一组相似的 hostname ，可简写如下:

    ```
    [webservers]
    www[01:50].example.com
    ```

  - 数字的简写模式中,01:50 也可写为 1:50，意义相同。同时也可以定义字母范围的简写模式:

    ```
    [databases]
    db-[a:f].example.com
    ```

  - 对于每一个host，还可以选择连接类型和连接用户名

    ```bash
    [targets]
    
    localhost              ansible_connection=local
    other1.example.com     ansible_connection=ssh        ansible_ssh_user=root
    other2.example.com     ansible_connection=ssh        ansible_ssh_user=root
    ```

- 主机变量

  可以为每台主机分配变量，这些定义的变量可以在playbook中使用

  ```bash
  [atlanta]
  host1 http_port=80 maxRequestsPerChild=808
  host2 http_port=303 maxRequestsPerChild=909
  ```

- 组的变量

  可以定义属于整个组的变量

  ```bash
  [atlanta]
  host1
  host2
  
  [atlanta:vars]
  ntp_server=ntp.atlanta.example.com
  proxy=proxy.atlanta.example.com
  ```

- 在 inventory 主文件中保存所有的变量并不是最佳的方式，还可以保存在独立的文件中（注意：这里指的是将变量保存在独立的文件中，而不是将主机配置文件单独保存），这些独立文件与 inventory 文件保持关联，这些独立文件的格式为YAML（inventory主文件格式为ini）

  关于这部分的详细配置参照：https://ansible-tran.readthedocs.io/en/latest/docs/intro_inventory.html#host-group



### ad-hoc 任务

- ad-hoc 使用 `/usr/bin/ansible` 来运行

- Ansible提供两种方式去完成任务，一是 ad-hoc 命令，一是写 Ansible playbook。前者可以解决一些简单的任务，后者解决较复杂的任务。ansible ad-hoc 相对于 sensible playbook 来说，类似于在命令行敲入shell命令和写shell scripts两者之间的关系。比如说因为圣诞节要来了，想要把所有实验室的电源关闭，我们只需要执行一行命令就可以达成这个任务，而不需要写 playbook 来做这个任务。

- 一个例子：

  使用ansible命令行工具来重启Atlanta组中所有的web服务器，每次重启10个。

  执行如下命令：

  ```bash
  $ ansible atlanta -a "/sbin/reboot" -f 10
  # 这个命令中,atlanta是一个组,这个组里面有很多服务器,”/sbin/reboot”命令会在atlanta组下 的所有机器上执行.这里ssh-agent会fork出10个子进程(bash),以并行的方式执行reboot命令.如前所说“每次重启10个” 即是以这种方式实现.
  # -f 10 选项表示使用10个并行的进程，也可在配置文件中指出，这个选项的默认值为5。如果同时操作的主机数比较多的话, 可以调整到一个更大的值。如果主机数大于设置的并发进程数，Ansible会自行协调, 花得时间会更长一点
  
  # 在执行 /usr/bin/ansible 时,默认是以当前用户的身份去执行这个命令.如果想以指定的用户执行 /usr/bin/ansible, 请添加 “-u username”选项,如下:
  
  $ ansible atlanta -a "/usr/bin/foo" -u username -f 10
  
  # 如果想通过 sudo 去执行命令,如下:
  $ ansible atlanta -a "/usr/bin/foo" -u username --sudo [--ask-sudo-pass]
  ```

- ansible有许多模块,默认是 `command`,也就是命令模块,我们可以通过 `-m` 选项来指定不同的模块.在前面所示的例子中, 因为我们是要在 Atlanta 组下的服务器中执行 reboot 命令,所以就不需要显示的用这个选项指定 `command` 模块,使用默认设定就OK了

  command 模块不支持 shell 变量,也不支持管道等 shell 相关的东西.如果你想使用 shell相关的这些东西, 请使用`shell` 模块

  ```bash
  $ ansible raleigh -m shell -a 'echo $TERM'
  # 使用 Ansible ad hoc 命令行接口时(与使用 Playbooks 的情况相反),尤其注意 shell 引号的规则. 比如在上面的例子中,如果使用双引号”echo $TERM”,会求出TERM变量在当前系统的值,而我们实际希望的是把这个命令传递到其它机器执行.
  ```

- Ansible 能够以并行的方式同时 SCP 大量的文件到多台机器. 命令如下:

  ```bash
  $ ansible atlanta -m copy -a "src=/etc/hosts dest=/tmp/hosts"
  ```

  若使用 playbooks, 则可以利用 `template` 模块来做到更进一步的事情。

  使用 `file` 模块也可以创建目录,与执行 `mkdir -p` 效果类似:

  ```bash
  $ ansible webservers -m file -a "dest=/path/to/c mode=755 owner=mdehaan group=mdehaan state=directory"
  ```

  删除目录(递归的删除)和删除文件:

  ```bash
  $ ansible webservers -m file -a "dest=/path/to/c state=absent"
  ```

- Ansible 提供对 yum 和 apt 的支持.这里是关于 yum 的示例.

  确认一个软件包已经安装,但不去升级它:

  ```bash
  $ ansible webservers -m yum -a "name=acme state=present"
  ```

  确认一个软件包的安装版本:

  ```bash
  $ ansible webservers -m yum -a "name=acme-1.5 state=present"
  ```

  确认一个软件包还没有安装:

  ```bash
  $ ansible webservers -m yum -a "name=acme state=absent"
  ```

  对于不同平台的软件包管理工具,Ansible都有对应的模块.

- 使用 ‘user’ 模块可以方便的创建账户,删除账户,或是管理现有的账户:

  ```bash
  $ ansible all -m user -a "name=foo password=<crypted password here>"
  
  $ ansible all -m user -a "name=foo state=absent"
  ```

- 直接使用 git 部署 webapp([Deploying From Source Control](https://ansible-tran.readthedocs.io/en/latest/docs/intro_adhoc.html#id12)):

  ```bash
  $ ansible webservers -m git -a "repo=git://foo.example.org/repo.git dest=/srv/myapp version=HEAD"
  ```

  因为Ansible 模块可通知到 change handlers ,所以当源码被更新时,我们可以告知 Ansible 这个信息,并执行指定的任务, 比如直接通过 git 部署 Perl/Python/PHP/Ruby, 部署完成后重启 apache.

- 确认某个服务在所有的webservers上都已经启动:

  ```
  $ ansible webservers -m service -a "name=httpd state=started"
  ```

  或是在所有的webservers上重启某个服务(注:可能是确认已重启的状态?):

  ```
  $ ansible webservers -m service -a "name=httpd state=restarted"
  ```

  确认某个服务已经停止:

  ```
  $ ansible webservers -m service -a "name=httpd state=stopped"
  ```



### Pattern

- ansible 的指令格式：

  ```bash
  $ ansible <pattern_goes_here> -m <module_name> -a <arguments>
  # 一个例子：
  $ ansible webservers -m service -a "name=httpd state=restarted"
  ```

  一个pattern通常关联到一系列组(主机的集合) –如上示例中,所有的主机均在 “webservers” 组中.

  不管怎么样,在使用Ansible前,我们需事先告诉Ansible哪台机器将被执行. 能这样做的前提是需要预先定义唯一的 host names 或者 主机组.

- 如下的patterns等同于目标为仓库(inventory)中的所有机器:

  ```ini
  all
  *
  ```

  也可以写IP地址或系列主机名:

  ```ini
  one.example.com
  one.example.com:two.example.com
  192.168.1.50
  192.168.1.*
  ```

  如下patterns分别表示一个或多个groups。多组之间以冒号分隔表示或的关系。这意味着一个主机可以同时存在多个组

  ```ini
  webservers
  webservers:dbservers
  ```

  也可以排队一个特定组,如下实例中,所有执行命令的机器必须隶属 webservers 组但同时不在 phoenix组:

  ```ini
  webservers:!phoenix
  ```

- 可以不必严格定义groups,单个的host names, IPs , groups都支持通配符:

  ```ini
  *.example.com
  *.com
  ```

  Ansible同时也支持通配和groups的混合使用:

  ```ini
  one*.com:dbservers
  ```

  在高级语法中,你也可以在group中选择对应编号的server:

  ```ini
  webservers[0]
  ```



### Playbooks

#### 概念

- playbooks 是配置管理系统与多机器部署系统的基础。Playbooks 可用于声明配置，更强大的地方在于：在 playbooks 中可以编排有序的执行过程，甚至做到在多组机器间来回有序地执行特别指定的步骤。并且可以同步或异步地发起任务。

- 在https://github.com/ansible/ansible-examples中查看成套的playbooks示例

- Playbooks 的格式是YAML，由一个或多个 `plays` 组成。它的内容是一个以 `plays` 为元素的列表。

- 在 play 之中,一组机器被映射为定义好的角色。在 ansible 中，play 的内容，被称为 tasks。在基本层次的应用中，一个任务是一个对 ansible 模块的调用

- 例子：

  ```yaml
  ---
  - hosts: webservers
    vars:
      http_port: 80
      max_clients: 200
    remote_user: root
    tasks:
    - name: ensure apache is at the latest version
      yum: pkg=httpd state=latest
    - name: write the apache config file
      template: src=/srv/httpd.j2 dest=/etc/httpd.conf
      notify:
      - restart apache
    - name: ensure apache is running
      service: name=httpd state=started
    handlers:
      - name: restart apache
        service: name=httpd state=restarted
  ```



#### hosts & user

可以为 playbook 中的每一个 play，分别选择操作的目标机器，且以哪个用户身份去完成要执行的步骤

- hosts 行的内容是一个或多个组或主机的 patterns，以逗号为分隔符

  remote_user 就是账户名:

   ```yaml
  --- 
  - hosts: webservers   
    remote_user: root 
   ```

- 在每一个 task 中,可以定义自己的远程用户：

  ```yaml
  ---
  - hosts: webservers
    remote_user: root
    tasks:
      - name: test connection
        ping:
        remote_user: yourname
  ```

- 支持从 sudo 执行命令:

  ```yaml
  ---
  - hosts: webservers
    remote_user: yourname
    sudo: yes
    
  # 可以仅在一个 task 中,使用 sudo 执行命令,而不是在整个 play 中使用 sudo:
  ---
  - hosts: webservers
    remote_user: yourname
    tasks:
      - service: name=nginx state=started
        sudo: yes
  # 登陆后,sudo 到不同的用户身份,而不是使用 root:
  ---
  - hosts: webservers
    remote_user: yourname
    sudo: yes
    sudo_user: postgres
  ```



#### tasks

每一个 play 包含了一个 task 列表（任务列表）。一个 task 在其所对应的所有主机上（通过 host pattern 匹配的所有主机）执行完毕之后，下一个 task 才会执行。很重要的一点是：在一个 play 之中，所有 hosts 会获取相同的任务指令。

- 在运行 playbook 时（从上到下执行）,如果一个 host 执行 task 失败，这个 host 将会从整个 playbook 的 rotation 中移除。如果发生执行失败的情况，请修正 playbook 中的错误，然后重新执行即可。

- 每个 task 的目标在于执行一个 moudle, 通常是带有特定的参数来执行.在参数中可以使用变量（variables）.

- modules 具有 `幂等` 性,意思是如果再一次执行 moudle（译者注:比如遇到远端系统被意外改动,需要恢复原状）,moudle 只会执行必要的改动,只会改变需要改变的地方.所以重复多次执行 playbook 也很安全.
- 对于 command module 和 shell module,重复执行 playbook,实际上是重复运行同样的命令.如果执行的命令类似于 ‘chmod’ 或者 ‘setsebool’ 这种命令,这没有任何问题.也可以使用一个叫做 ‘creates’ 的 flag 使得这两个 module 变得具有”幂等”特性 （不是必要的）.
- 每一个 task 必须有一个名称 name,这样在运行 playbook 时,从其输出的任务执行信息中可以很好的辨别出是属于哪一个 task 的. 如果没有定义 name,‘action’ 的值将会用作输出信息中标记特定的 task.
- 如果要声明一个 task,以前有一种格式: “action: module options” （可能在一些老的 playbooks 中还能见到）.现在推荐使用更常见的格式:”module: options” ,本文档使用的就是这种格式.

- 例子：

  service moudle 使用 key=value 格式的参数,这也是大多数 module 使用的参数格式:

  ```yaml
  tasks:
    - name: make sure apache is running
      service: name=httpd state=running
  ```

  比较特别的两个 modudle 是 command 和 shell ,它们不使用 key=value 格式的参数,而是这样:

  ```yaml
  tasks:
    - name: disable selinux
      command: /sbin/setenforce 0
  ```

  使用 command module 和 shell module 时,我们需要关心返回码信息,如果有一条命令,它的成功执行的返回码不是0, 你或许希望这样做:

  ```yaml
  tasks:
    - name: run this command and ignore the result
      shell: /usr/bin/somecommand || /bin/true
  ```

  或者是这样:

  ```yaml
  tasks:
    - name: run this command and ignore the result
      shell: /usr/bin/somecommand
      ignore_errors: True
  ```

  如果 action 行看起来太长,你可以使用 space（空格） 或者 indent（缩进） 隔开连续的一行:

  ```yaml
  tasks:
    - name: Copy ansible inventory file to client
      copy: src=/etc/ansible/hosts dest=/etc/ansible/hosts
              owner=root group=root mode=0644
  ```

  在 action 行中可以使用变量.假设在 `vars` 那里定义了一个变量 ‘vhost’ ,可以这样使用它:

  ```yaml
  tasks:
    - name: create a virtual host file for {{ vhost }}
      template: src=somefile.j2 dest=/etc/httpd/conf.d/{{ vhost }}
  ```



#### handlers

module 具有”幂等”性,所以当远端系统被人改动时,可以重放 playbooks 达到恢复的目的. playbooks 本身可以识别这种改动,并且有一个基本的 event system（事件系统）,可以响应这种改动.

- （当发生改动时）’notify’ actions 会在 playbook 的每一个 task 结束时被触发,而且即使有多个不同的 task 通知改动的发生, ‘notify’ actions 只会被触发一次.

- 举例来说,比如多个 resources 指出因为一个配置文件被改动,所以 apache 需要重新启动,但是重新启动的操作只会被执行一次.

- 例子:当一个文件的内容被改动时,重启两个 services:

  ```yaml
  - name: template configuration file
    template: src=template.j2 dest=/etc/foo.conf
    notify:
       - restart memcached
       - restart apache
  # ‘notify’ 下列出的即是 handlers.
  ```

- Handlers 也是一些 task 的列表,通过名字来引用,它们和一般的 task 并没有什么区别.Handlers 是由通知者进行 notify, 如果没有被 notify,handlers 不会执行.不管有多少个通知者进行了 notify,等到 play 中的所有 task 执行完成之后,handlers 也只会被执行一次.

  接上面的例子：

  ```
  handlers:
      - name: restart memcached
        service:  name=memcached state=restarted
      - name: restart apache
        service: name=apache state=restarted
  ```

- Handlers 最佳的应用场景是用来重启服务,或者触发系统重启操作.除此以外很少用到了.





TO DO:

- Roles 

- Include

- Variables
- 条件选择
- 循环