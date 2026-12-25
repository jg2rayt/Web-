# 深入 Linux IPC：进程地址空间隔离背后，6 种通信机制原理与实战.md
## 前言
在 Linux 操作系统中，每一个进程都拥有独立的虚拟地址空间，内核通过 MMU（内存管理单元）完成地址映射，天然实现进程之间的内存隔离。**进程不能直接读写另一个进程的内存**，这是操作系统安全机制，同时也带来一个核心问题：多个进程如何交换数据、同步状态、传递事件？进程间通信（IPC，Inter-Process Communication）就是用来解决这个问题的整套机制。

很多开发人员在使用 IPC 时，只停留在 API 调用层面，不清楚不同 IPC 的内核实现差异，选型时经常踩坑：管道只能单向通信、信号无法携带大数据、共享内存缺少同步机制等。本文将深入剖析 Linux 下 6 种主流 IPC：**管道、命名管道、信号、消息队列、共享内存、信号量**，讲解底层原理、优缺点、适用场景，并附带核心实战要点，帮助大家在多进程开发中做出合理方案选型。

> 说明：Socket 也属于 IPC（本地域套接字 Unix Socket），常用来进程通信，本文聚焦传统经典6种IPC，文末会简单对比本地套接字作为扩展参考。

## 一、底层基础：进程地址空间隔离
Linux 创建进程时，调用 `fork()`，子进程会复制父进程的虚拟地址空间，但**物理内存是写时复制（COW）**。
- 虚拟地址：每个进程看到0~4G（32位）或更大的地址范围，相同虚拟地址指向不同物理内存；
- 隔离特性：进程访问自己地址空间，MMU 映射到专属物理页；尝试访问其他进程内存，会触发缺页异常/段错误；
- IPC 的本质：**借助内核作为中间媒介，让两个独立进程完成数据传递或者状态同步**。

所有 IPC 机制都离不开内核参与：要么内核开辟一块公共缓冲区，要么内核负责转发事件，要么内核维护同步计数器。

## 二、6种IPC原理与实战详解
### 1. 管道（Anonymous Pipe，匿名管道）
#### 原理
匿名管道是最古老的IPC，由 `pipe()` 系统调用创建，在内核中创建一块环形缓冲区，返回两个文件描述符：fd[0]读端、fd[1]写端。
> 核心限制：**只支持有亲缘关系进程（父子进程）通信**。因为管道没有名字，fork之后，子进程继承父进程打开的文件描述符，才能访问同一内核缓冲区。
> 单向通信：数据只能从写端流向读端，半双工；如果需要双向通信，必须创建两根管道。

内核环形缓冲区默认大小一般4096字节（可通过`ulimit -p`查看）。当缓冲区满，写操作阻塞；缓冲区为空，读操作阻塞（默认阻塞模式）。

#### 特点
✅ 优点：使用简单，系统原生，开销小；
❌ 缺点：仅父子进程、半双工、无持久化，进程全部退出管道自动销毁；只能流式字节流，没有消息边界。

#### 实战要点
1. fork之后，父、子进程各自关闭不需要的文件描述符，防止管道无法收到EOF；
2. 大数据传输注意缓冲区阻塞问题；
3. 管道传输是字节流，需要自己做数据分包。

### 2. 命名管道（FIFO）
#### 原理
命名管道解决匿名管道**只能亲缘进程通信**的短板。使用 `mkfifo` 创建一个存在于文件系统的管道文件。
FIFO 文件只是一个入口，**数据依然存放在内核缓冲区，磁盘上不会存储真实数据**。任意进程只要拥有该文件读写权限，就可以打开FIFO完成通信，无关进程也能互通。

同样是半双工、字节流模型，阻塞行为和匿名管道一致。

#### 特点
✅ 优点：支持无亲缘进程通信，使用文件系统接口，上手简单；
❌ 缺点：依旧字节流、有缓冲区上限，进程全部退出后缓冲区数据丢失。

#### 实战要点
1. open FIFO时，读端、写端必须都打开，否则会阻塞等待另一端打开；
2. 多进程写FIFO：短写（PIPE_BUF以内）保证原子写入；超过PIPE_BUF，数据会交叉错乱。

### 3. 信号（Signal）
#### 原理
信号是**异步事件通知机制**，属于轻量级IPC。内核用来向进程传递事件（中断、异常、用户触发信号）。
进程可以注册信号处理函数，当信号发送过来时，进程会暂停当前代码执行，跳转到信号回调函数处理。
信号本质是传递一个**事件编号**，早期信号只能传递编号；Linux扩展实时信号（RT signal），可以附带少量附加数据（siginfo），但**不适合传输大块业务数据**。

常见信号：SIGINT(2) Ctrl+C、SIGKILL(9)强制杀死、SIGCHLD子进程退出通知。

#### 特点
✅ 优点：开销极低，异步通知；
❌ 缺点：信号不可靠（传统信号会丢失）；携带数据能力极弱；信号处理函数内部有严格的函数安全限制（只能调用可重入函数）。

#### 实战要点
1. 业务场景只用来做**事件通知**，不要用来传业务数据；
2. 实时信号支持排队，普通信号不排队，多次发送容易丢失；
3. 信号处理函数禁止使用printf、malloc这类非可重入函数，容易造成程序崩溃。

### 4. System V 消息队列（Message Queue）
#### 原理
消息队列是内核维护的消息链表。通过 `msgget` 创建队列，`msgsnd` 发送消息，`msgrcv` 读取消息。
和管道字节流最大区别：**消息队列是带类型的消息单元**，每条消息包含消息类型+消息数据。读取时可以按消息类型选择性读取，不用按顺序全部读取。

消息队列随内核持久化：进程退出，消息队列和里面的数据依然存在，需要手动调用 `msgctl` 删除，或者系统重启销毁。

#### 特点
✅ 优点：支持无亲缘进程；面向消息，自带消息边界；支持按类型筛选读取；独立于进程存在；
❌ 缺点：内核有全局消息大小、队列上限；拷贝开销（用户态→内核态→另一个用户态两次拷贝）；System V IPC接口老旧。

#### 实战要点
1. 注意系统内核参数限制，大量消息会触发容量限制阻塞；
2. 多进程读写场景，消息类型可以简单实现消息路由；
3. 程序退出记得清理消息队列，否则会一直占用内核资源。

> 补充：POSIX消息队列（mq_open）是新版实现，支持通知，接口更现代化，很多嵌入式和服务器开发会优先选用。

### 5. 共享内存（Shared Memory）
#### 原理
共享内存是**性能最高**的IPC。内核开辟一块物理内存区域，将这块物理内存映射到多个进程各自的虚拟地址空间。
多个进程可以直接在自己用户态地址读写这片内存，**数据不需要在内核缓冲区中转，没有用户态内核态的数据拷贝**。这是它性能碾压其他IPC的根本原因。

⚠️ 致命短板：共享内存**本身不带任何同步互斥机制**。多个进程同时读写共享内存会产生竞态条件，引发数据错乱。共享内存必须搭配信号量、互斥锁来做同步保护。

#### 特点
✅ 优点：数据无拷贝，吞吐量最高，适合大文件/大量数据传输；
❌ 缺点：无同步机制，需要额外引入同步原语；需要手动管理内存边界。

#### 实战要点
1. 共享内存 + 信号量/互斥锁 是标准组合；
2. 多进程修改共享数据，必须加锁，读多写少场景也要考虑内存可见性；
3. 区分 System V 共享内存（shmget）与 POSIX 共享内存（shm_open，基于tmpfs）。

### 6. 信号量（Semaphore）
#### 原理
信号量**不负责传递业务数据**，它是IPC同步工具。内核维护一个整型计数器，核心操作 P（申请，减1）、V（释放，加1）。
- P操作：计数器>0，计数器减1；等于0，进程阻塞；
- V操作：计数器加1，唤醒等待的进程。

分为二元信号量（值0/1，等价互斥锁，保护临界资源）、计数信号量（控制可同时访问资源的进程数量）。在多进程共享内存场景，信号量用来保护共享区域，防止并发访问冲突。

#### 特点
✅ 优点：实现多进程互斥、同步；
❌ 缺点：不传输数据；System V信号量接口复杂；操作是原子的，但使用不当容易死锁。

#### 实战要点
1. P/V操作必须成对，防止资源永久锁住；
2. 进程异常崩溃时，System V信号量不会自动恢复，需要设置SEM_UNDO，进程退出自动撤销操作，避免死锁。

## 三、6种IPC横向对比表
| IPC类型 | 通信对象 | 数据形式 | 数据拷贝 | 持久化 | 核心用途 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| 匿名管道 | 父子亲缘进程 | 字节流 | 2次拷贝 | 进程销毁消失 | 父子进程简单流式传输 |
| FIFO命名管道 | 任意进程（有权限） | 字节流 | 2次拷贝 | 进程销毁消失 | 无关进程简单字节通信 |
| 信号 | 任意进程 | 事件标记，少量附加信息 | 无数据拷贝 | 瞬时事件 | 异步事件通知 |
| SystemV消息队列 | 任意进程 | 带类型消息 | 2次拷贝 | 内核持久化 | 结构化消息传递 |
| 共享内存 | 任意进程 | 自定义内存块 | 无数据拷贝 | 内核持久化 | 海量高性能数据传输 |
| 信号量 | 任意进程 | 计数器 | 无数据 | 内核持久化 | 多进程同步、互斥 |

## 四、IPC选型决策思路
1. **只需要简单事件通知，不需要传数据** → 信号；
2. **父子进程简单传少量流式数据** → 匿名管道；
3. **两个无关进程简单字节流通信** → FIFO；
4. **需要结构化消息、按类型读取，数据量中等** → POSIX消息队列；
5. **大数据、高吞吐，追求极致性能** → 共享内存 + 信号量/互斥锁；
6. **多进程访问临界资源，需要互斥同步** → 信号量；

> 扩展补充：本地域Unix Socket，不属于传统6种IPC，但工程高频使用，支持数据流/数据报，稳定性强，支持双向通信，很多服务本地进程通信优先Unix Socket。缺点相比共享内存，存在数据拷贝。

## 五、常见踩坑总结
1. 共享内存最容易犯的错误：忘记同步锁，并发读写直接出现脏数据；
2. 信号处理函数随意调用非可重入函数，偶现崩溃；
3. System V IPC（消息队列、共享内存、信号量）不会随进程退出自动清理，长期运行服务容易残留内核对象，耗尽系统资源；
4. 管道/FIFO阻塞模式下，如果一端关闭，另一端读写会收到EOF/SIGPIPE信号，程序需要捕获处理；
5. 消息队列、管道都有缓冲区上限，不做限流会阻塞进程。

## 结尾
Linux 进程间通信的根基，就是进程地址空间隔离。所有IPC机制本质都是内核提供的“跨进程数据/状态通道”。没有万能的IPC方案，高性能往往需要额外同步开销；简单易用的管道、信号，又有功能和场景限制。理解内核层面的实现逻辑，而不是只调用API，才能在高并发、多进程项目中，选择稳定、高效的IPC方案，规避隐蔽的并发Bug。



https://www.lediaocha.com/r/5owgry
https://www.lediaocha.com/r/xor1pq
https://www.lediaocha.com/r/pw6r5o
https://www.lediaocha.com/r/mpmvx5
https://www.lediaocha.com/r/oxov1m
https://www.lediaocha.com/r/97lqzo
https://www.lediaocha.com/r/2gpxz8
https://www.lediaocha.com/r/gp5nw0
https://www.lediaocha.com/r/vx186k
https://www.lediaocha.com/r/z98pk4
https://www.lediaocha.com/r/4wmknr
https://www.lediaocha.com/r/nqw4g9
https://www.lediaocha.com/r/5owgqy
https://www.lediaocha.com/r/xor1lq
https://www.lediaocha.com/r/pw6rvo
https://www.lediaocha.com/r/mpmvk5
https://www.lediaocha.com/r/pw6r2x
https://www.lediaocha.com/r/mpmv69
https://www.lediaocha.com/r/oxovlq
https://www.lediaocha.com/r/97lq5e
https://www.lediaocha.com/r/2gpx5k
https://www.lediaocha.com/r/gp5nrk
https://www.lediaocha.com/r/vx18p5
https://www.lediaocha.com/r/z98poo
https://www.lediaocha.com/r/4wmk5y
https://www.lediaocha.com/r/nqw49p
https://www.lediaocha.com/r/5owg56
https://www.lediaocha.com/r/xor1mk
https://www.lediaocha.com/r/pw6rnx
https://www.lediaocha.com/r/mpmvz9
https://www.lediaocha.com/r/oxovnq
https://www.lediaocha.com/r/97lq4e
https://www.lediaocha.com/r/2gpx4k
https://www.lediaocha.com/r/gp5n2k
https://www.lediaocha.com/r/vx18n5
https://www.lediaocha.com/r/z98pno
https://www.lediaocha.com/r/4wmk4y
https://www.lediaocha.com/r/nqw4np
https://www.lediaocha.com/r/5owg46
https://www.lediaocha.com/r/xor1nk
https://www.lediaocha.com/r/pw6rqx
https://www.lediaocha.com/r/mpmvn9
https://www.lediaocha.com/r/oxoveq
https://www.lediaocha.com/r/97lqye
https://www.lediaocha.com/r/2gpxyk
https://www.lediaocha.com/r/gp5nek
https://www.lediaocha.com/r/vx18o5
https://www.lediaocha.com/r/z98p2o
https://www.lediaocha.com/r/4wmkyy
https://www.lediaocha.com/r/nqw4ep
https://www.lediaocha.com/r/5owgy6
https://www.lediaocha.com/r/xor19k
https://www.lediaocha.com/r/pw6rzx
https://www.lediaocha.com/r/mpmvq9
https://www.lediaocha.com/r/oxovrq
https://www.lediaocha.com/r/97lqge
https://www.lediaocha.com/r/2gpxwk
https://www.lediaocha.com/r/gp5n6k
https://www.lediaocha.com/r/vx18w5
https://www.lediaocha.com/r/z98plo
https://www.lediaocha.com/r/4wmk6y
https://www.lediaocha.com/r/nqw4vp
https://www.lediaocha.com/r/5owg96
https://www.lediaocha.com/r/xor16k
https://www.lediaocha.com/r/pw6rmx
https://www.lediaocha.com/r/mpmve9
https://www.lediaocha.com/r/pw6rm8
https://www.lediaocha.com/r/mpmvel
https://www.lediaocha.com/r/oxov0y
https://www.lediaocha.com/r/97lq0w
https://www.lediaocha.com/r/2gpxvr
https://www.lediaocha.com/r/gp5n1r
https://www.lediaocha.com/r/vx182o
https://www.lediaocha.com/r/z98pvv
https://www.lediaocha.com/r/4wmkzo
https://www.lediaocha.com/r/nqw4p7
https://www.lediaocha.com/r/5owgwx
https://www.lediaocha.com/r/xor1r7
https://www.lediaocha.com/r/pw6r68
https://www.lediaocha.com/r/mpmvml
https://www.lediaocha.com/r/oxovoy
https://www.lediaocha.com/r/97lqlw
https://www.lediaocha.com/r/2gpxpr
https://www.lediaocha.com/r/gp5n5r
https://www.lediaocha.com/r/vx181o
https://www.lediaocha.com/r/z98p8v
https://www.lediaocha.com/r/4wmkmo
https://www.lediaocha.com/r/nqw4w7
https://www.lediaocha.com/r/5owg6x
https://www.lediaocha.com/r/xor1v7
https://www.lediaocha.com/r/pw6ro8
https://www.lediaocha.com/r/mpmv0l
https://www.lediaocha.com/r/oxovwy
https://www.lediaocha.com/r/97lqkw
https://www.lediaocha.com/r/2gpxmr
https://www.lediaocha.com/r/gp5n8r
https://www.lediaocha.com/r/vx18go
https://www.lediaocha.com/r/z98pqv
https://www.lediaocha.com/r/4wmkoo
https://www.lediaocha.com/r/nqw4m7
https://www.lediaocha.com/r/5owg1x
https://www.lediaocha.com/r/xor187
https://www.lediaocha.com/r/pw6rl8
https://www.lediaocha.com/r/mpmvol
https://www.lediaocha.com/r/oxov9y
https://www.lediaocha.com/r/97lq8w
https://www.lediaocha.com/r/2gpxqr
https://www.lediaocha.com/r/gp5nyr
https://www.lediaocha.com/r/vx18ro
https://www.lediaocha.com/r/z98pev
https://www.lediaocha.com/r/4wmkgo
https://www.lediaocha.com/r/nqw467
https://www.lediaocha.com/r/5owg2x
https://www.lediaocha.com/r/xor1k7
https://www.lediaocha.com/r/pw6r08
https://www.lediaocha.com/r/mpmv5l
https://www.lediaocha.com/r/pw6r0y
https://www.lediaocha.com/r/mpmv58
https://www.lediaocha.com/r/oxovp5
https://www.lediaocha.com/r/97lqv5
https://www.lediaocha.com/r/2gpx6y
https://www.lediaocha.com/r/gp5nz1
https://www.lediaocha.com/r/vx18lg
https://www.lediaocha.com/r/z98p11
https://www.lediaocha.com/r/4wmkv7
https://www.lediaocha.com/r/nqw4rx
https://www.lediaocha.com/r/5owgzn
https://www.lediaocha.com/r/xor1g5
https://www.lediaocha.com/r/pw6rey
https://www.lediaocha.com/r/mpmv18
https://www.lediaocha.com/r/oxov85
https://www.lediaocha.com/r/97lqx5
https://www.lediaocha.com/r/2gpx2y
https://www.lediaocha.com/r/gp5nx1
https://www.lediaocha.com/r/vx189g
https://www.lediaocha.com/r/z98pz1
https://www.lediaocha.com/r/4wm077
https://www.lediaocha.com/r/nqwy0x
https://www.lediaocha.com/r/5owmxn
https://www.lediaocha.com/r/xorxy5
https://www.lediaocha.com/r/pw6yxy
https://www.lediaocha.com/r/mpmy78
https://www.lediaocha.com/r/oxoym5
https://www.lediaocha.com/r/97l9m5
https://www.lediaocha.com/r/2gpk0y
https://www.lediaocha.com/r/gp5oq1
https://www.lediaocha.com/r/vx1k7g
https://www.lediaocha.com/r/z98r01
https://www.lediaocha.com/r/4wm0w7
https://www.lediaocha.com/r/nqwyqx
https://www.lediaocha.com/r/5owmon
https://www.lediaocha.com/r/xorxo5
https://www.lediaocha.com/r/pw6ywy
https://www.lediaocha.com/r/mpmyp8
https://www.lediaocha.com/r/oxoyx5
https://www.lediaocha.com/r/97l975
https://www.lediaocha.com/r/2gpkgy
https://www.lediaocha.com/r/gp5op1
https://www.lediaocha.com/r/vx1kxg
https://www.lediaocha.com/r/z98r91
https://www.lediaocha.com/r/4wm0e7
https://www.lediaocha.com/r/nqwyxx
https://www.lediaocha.com/r/5owmen
https://www.lediaocha.com/r/qo9q7v
https://www.lediaocha.com/r/0nek76
https://www.lediaocha.com/r/wwv8yl
https://www.lediaocha.com/r/0nek74
https://www.lediaocha.com/r/wwv8yn
https://www.lediaocha.com/r/66ow8l
https://www.lediaocha.com/r/ln0x90
https://www.lediaocha.com/r/kgp5om
https://www.lediaocha.com/r/1pnk29
https://www.lediaocha.com/r/r6lyr6
https://www.lediaocha.com/r/8v96nn
https://www.lediaocha.com/r/e85mgq
https://www.lediaocha.com/r/ypz8m5
https://www.lediaocha.com/r/7p6omw
https://www.lediaocha.com/r/qo9qr0
https://www.lediaocha.com/r/0nek24
https://www.lediaocha.com/r/wwv8pn
https://www.lediaocha.com/r/66ow0l
https://www.lediaocha.com/r/ln0x60
https://www.lediaocha.com/r/kgp5rm
https://www.lediaocha.com/r/1pnkg9
https://www.lediaocha.com/r/r6lyq6
https://www.lediaocha.com/r/8v968n
https://www.lediaocha.com/r/e85m4q
https://www.lediaocha.com/r/ypz8y5
https://www.lediaocha.com/r/7p6o9w
https://www.lediaocha.com/r/qo9q40
https://www.lediaocha.com/r/0nek14
https://www.lediaocha.com/r/wwv87n
https://www.lediaocha.com/r/66ow7l
https://www.lediaocha.com/r/ln0xq0
https://www.lediaocha.com/r/kgp54m
https://www.lediaocha.com/r/1pnky9
https://www.lediaocha.com/r/r6ly16
https://www.lediaocha.com/r/8v96ln
https://www.lediaocha.com/r/e85mqq
https://www.lediaocha.com/r/ypz8o5
https://www.lediaocha.com/r/7p6ovw
https://www.lediaocha.com/r/qo9q10
https://www.lediaocha.com/r/0neky4
https://www.lediaocha.com/r/wwv8mn
https://www.lediaocha.com/r/66owel
https://www.lediaocha.com/r/ln0x80
https://www.lediaocha.com/r/kgp52m
https://www.lediaocha.com/r/1pnke9
https://www.lediaocha.com/r/r6lyz6
https://www.lediaocha.com/r/8v96xn
https://www.lediaocha.com/r/e85mxq
https://www.lediaocha.com/r/ypz8q5
https://www.lediaocha.com/r/7p6oxw
https://www.lediaocha.com/r/qo9qg0
https://www.lediaocha.com/r/0nekv4
https://www.lediaocha.com/r/wwv8gn
https://www.lediaocha.com/r/0nekv0
https://www.lediaocha.com/r/wwv8gv
https://www.lediaocha.com/r/66owgv
https://www.lediaocha.com/r/ln0x1k
https://www.lediaocha.com/r/kgp5xg
https://www.lediaocha.com/r/1pnkxg
https://www.lediaocha.com/r/r6lyv1
https://www.lediaocha.com/r/8v96ee
https://www.lediaocha.com/r/e85mzo
https://www.lediaocha.com/r/ypz85k
https://www.lediaocha.com/r/7p6o1z
https://www.lediaocha.com/r/qo9qvn
https://www.lediaocha.com/r/0nekx0
https://www.lediaocha.com/r/wwv8xv
https://www.lediaocha.com/r/66owxv
https://www.lediaocha.com/r/ln0xvk
https://www.lediaocha.com/r/kgp55g
https://www.lediaocha.com/r/1pnkkg
https://www.lediaocha.com/r/r6lyy1
https://www.lediaocha.com/r/8v966e
https://www.lediaocha.com/r/e85mmo
https://www.lediaocha.com/r/ypz88k
https://www.lediaocha.com/r/7p6ooz
https://www.lediaocha.com/r/qo9qqn
https://www.lediaocha.com/r/0nekk0
https://www.lediaocha.com/r/wwv88v
https://www.lediaocha.com/r/66owwv
https://www.lediaocha.com/r/ln0xxk
https://www.lediaocha.com/r/kgp50g
https://www.lediaocha.com/r/1pnkqg
https://www.lediaocha.com/r/r6ly21
https://www.lediaocha.com/r/8v96oe
https://www.lediaocha.com/r/e85moo
https://www.lediaocha.com/r/ypz8ek
https://www.lediaocha.com/r/7p6owz
https://www.lediaocha.com/r/qo9qln
https://www.lediaocha.com/r/0nek60
https://www.lediaocha.com/r/wwv8ev
https://www.lediaocha.com/r/66owmv
https://www.lediaocha.com/r/ln0xmk
https://www.lediaocha.com/r/kgp5zg
https://www.lediaocha.com/r/1pnk6g
https://www.lediaocha.com/r/r6lye1
https://www.lediaocha.com/r/8v96me
https://www.lediaocha.com/r/e85mlo
https://www.lediaocha.com/r/ypz87k
https://www.lediaocha.com/r/7p6o0z
https://www.lediaocha.com/r/qo9qzn
https://www.lediaocha.com/r/0nekq0
https://www.lediaocha.com/r/wwv84v
https://www.lediaocha.com/r/0nekq9
https://www.lediaocha.com/r/wwv842
https://www.lediaocha.com/r/66ow26
https://www.lediaocha.com/r/ln0xl6
https://www.lediaocha.com/r/kgp592
https://www.lediaocha.com/r/1pnkwx
https://www.lediaocha.com/r/r6lym2
https://www.lediaocha.com/r/8v96gg
https://www.lediaocha.com/r/e85mp0
https://www.lediaocha.com/r/ypz8kn
https://www.lediaocha.com/r/7p6ok2
https://www.lediaocha.com/r/qo9q09
https://www.lediaocha.com/r/0nekm9
https://www.lediaocha.com/r/wwv8l2
https://www.lediaocha.com/r/66owr6
https://www.lediaocha.com/r/ln0x56
https://www.lediaocha.com/r/kgp512
https://www.lediaocha.com/r/1pnkrx
https://www.lediaocha.com/r/r6ly52
https://www.lediaocha.com/r/8v96rg
https://www.lediaocha.com/r/e85m60
https://www.lediaocha.com/r/ypz80n
https://www.lediaocha.com/r/7p6o72
https://www.lediaocha.com/r/qo9q59
https://www.lediaocha.com/r/0nek89
https://www.lediaocha.com/r/wwv852
https://www.lediaocha.com/r/66owz6
https://www.lediaocha.com/r/ln0x26
https://www.lediaocha.com/r/kgp5q2
https://www.lediaocha.com/r/1pnk4x
https://www.lediaocha.com/r/r6ly02
https://www.lediaocha.com/r/8v967g
https://www.lediaocha.com/r/e85m00
