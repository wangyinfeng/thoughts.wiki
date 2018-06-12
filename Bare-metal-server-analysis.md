# Bare metal server的核心技术
## 解决了什么痛点问题，瞄准的发展方向是什么
- 满足部分企业IT`假上云`的需求
- 数据库或某些未经过云化改造的软件/业务的商业需求，同样为`假上云`需求
- 部分受监管要求无"中间层（hypervisor）"的应用，比如金融业务，无法信任vendor提供的各层次软件，同样属于`假上云`需求
- 异构（FPGA,GPU,xxx）需求下快速上线的诉求，避免中间层进行任何的开发，直接提供硬件能力
- 性能（存储，网络，计算）有特别诉求的应用，不能忍受hypervisor的延时，性能损耗或性能不稳定，比如大数据计算，HPC等
- 可以机柜外加个锁，摄像头，满足安全诉求

## 有别于VM的核心技术点
- 无hypervisor层消耗，提供100%的计算能力给租户
- 在AI，异构场景下，提供更好的兼容性和性能，无需通过hypervisor或使用passthrough技术，只需要硬件（绝大部分标准PCIE接口）和操作系统兼容性没问题，就能直接跑应用
- 更加稳定和可预期的性能表现，不用担心vCPU争抢，不会由于其他租户或系统的争用导致性能不稳定，几乎在所有情况下，性能表现都能够符合预期
- 更好的硬件兼容性，以及与传统IT设备的对接，比如对接磁阵设备，需要特殊的HBA卡支持。
- 相对的安全，无需担心逃逸，或hypervisor相关的漏洞，当前对硬件的安全性迷信还是高过软件，虽然intel出了天大的bug；但hypervisor的存在，也是安全的一层，即使真有无法避免的安全漏洞出现，软件层面的修复成本，总比硬件要小很多。hypervisor本身可以提供安全功能，比如提供最基本的网络隔离，安全组，包过滤等功能，bare metal要实现这些，要么在通过smart NIC卸载，要么绕到专门的硬件设备/服务器去处理，成本更高。

## 不可避免的技术缺陷
- 监控和运维的黑洞
- 硬件故障后如何迁移，尤其是本地盘
- 动态伸缩能力差，无法满足突发型的业务
- `假上云`应用单点故障，不做跨AZ部署和高可用设计，上的都是雷

## 不同vendor之间竞争力差异
- API，大厂的API能力是完备的
- 提供的能力看齐VM，如备份，使用块存储，对象存储等
- Flavor的选择余地
- 运维能力/手段
- 自定义raid，bonding

# Bare metal server的主要玩家
## 国内玩家
### 腾讯黑石
- 获取服务器时间将被缩短至 4 小时——无系统卷启动能力
- 支持升、降配 - how？
- 支持物理服务器快修和迁移
- 黑石物理服务器采购于国际信赖的一流服务器厂商，包括惠普、浪潮、戴尔、联想、华为、IBM 等，为您提供可靠的硬件环境。—— 用户是否有不同厂商服务器的需求？增加了管理复杂度
- 提供带外管理功能 —— 服务器管理网络单独通过VPN提供给租户
- 提供回收站功能
- 支持包年包月与按需的切换，按需对大客户提供
- 运维辅助组件(TsysAgent) 是黑石物理机运维管理功能的基础组件，主要用于支撑重置密码、下发 EIP 隧道配置等功能。—— 监控通过OS内部安装agent提供，agent本身对资源的消耗，以及安全影响
- 提供数据中心托管业务——瞄准大客户利旧需求？特殊用户安全需求？
- 只有线下申请服务，不能开放购买

### 阿里神龙
弹性裸金属服务器实现如下设计目标：
- Any Stack on Alibaba Cloud
- 超级计算集群

目标定义明确：看齐VM，不是先上hosting

MOC卡 
- 存储，网络卸载
- Hypervisor offloading - 啥？
- 全无盘，没有本地盘，分钟级启动，支持高效云盘和SSD云盘，最多可以挂载16块数据盘。
- 外部设备就是键盘、鼠标、显示器也是通过芯片模拟出来
- VirtlO-NIC、VirtlO-Blk

弹性裸金属服务器和SCC仅支持包年包月

当弹性裸金属服务器发生硬件故障时，支持故障转移，数据都保留在云盘中。

支持云盘、支持VPC网络、支持存储/网络设备热插拔、支持32块弹性物理网卡同时对X86、ARM、Power等CPU是兼容的
- 弹性物理网卡？MOC卡2个光口，3个电口，电口应该都是管理使用，物理光口上虚拟化网卡出来？或是直接SRIOV？
- 为什么要32个？为虚拟化提供passthrough网络接口
- 内部网络带宽？除RDMA之外，实例之间的网络带宽可以到多少？

### 金山
- 硬盘Raid 自定义，网卡Bond自定义
- 只有本地盘提供，少量flavor

### UCloud 
- 只提供数据库型和SSD型，flavor太少，均为本地盘
- 自定义raid配置

### 青云
- 提供四种通用机型，支持按需与包年包月
- 10 分钟完成 OS 部署上线 —— 本地盘启动

### HW
- HW的"专属"是否是一个好的归宿
    - 其他vendor是否有"专属"的概念，尤其是AWS和Azure两家？

## 国际玩家
### IBM/Softlayer
2005年开始做hosting，2013被IBM收购。10W+ server？

IBM is making its SoftLayer bare metal servers available to rent on an **hourly**  
typically takes less than 30 minutes to get an IBM SoftLayer bare metal server up and running.  

SALT  
S - SECURITY A - AVAILABILITY L - LATENCY T - TRANSPARENCY

20Gbps private network
- customer-configurable private VLANs
- Servers available with port speeds up to 10Gbps

20Gbps public network 
- Servers available with port speeds up to 10Gbps

Management Netwotk
- KVM(keyboard, Video, Mouse) over IP - remote BMC?
    - Remote login - how?

Image Import/Export Tool  - ？ Also work for local disk?  
Evault - 磁盘备份服务，只有大小可选，如何使用？策略，备份内容？  
500GB public bandwidth？  
提供收费OS，virus scan，硬件firewall，高级monitoring，保险增值服务  
- Business Continuance Insurance [$5.50]
- Redundant Power Supply [$11.00]

Intel TXT

SoftLayer deploys your server as configured within 2 to 4 hours - 2016

77个flavor！平均每个数据中心50-60个flavor
- SKU如何管理？订单下发后再组装上线？
- 按月订购： 部分服务器可选memory，disk，GPU
- 按小时订购：固定配置（memory，disk。。。）

对硬件的自定义控制能力 - 自定义raid，端口bond
- 界面提供JBOD，raid0，1，5，6，10选择
- API - array_type_id -(Required, integer) The RAID type. 
- API - 只有bonding true or false，没有bonding类型配置

### AWS
i3.metal - 只是i3系列中的一个，并不作为单独计算类别提供
- 25Gbps
- i3.metal 实例由 Intel Xeon E5-2686 v4 (Broadwell) 处理器提供支持，该处理器配备 36 个超线程内核、512GiB 内存和 15.2TB 基于 NVMe SSD 的实例存储。—— 只有一个flavor
- 系统盘非本地盘，挂系统卷启动，可添加EBS卷
- 可添加一个网络设备eth1
- AWS bare metal是否只为VMware on AWS提供? - no，大数据，容器，特殊的license
- 裸机实例基于 Nitro 系统、一系列由 AWS 构建的硬件卸载和服务器保护组件而构建；——可能将来hypervisor也要卸载到硬件

### Azure
Only support VMware on bare metal.

Microsoft created this new service that allows the full VMware stack on Azure bare-metal hardware, co-located with other Azure services, without the help or support of the vendor.Support by third-party partner

VMware is not happy with Microsoft and is likely going to be even more upset with this other party who is helping Microsoft.

https://azure.microsoft.com/mediahandler/files/resourcefiles/58e3ce15-a9fd-452b-9d4a-842ac5fe853f/VMware_to_Azure_migration_TCO_guidance.pdf

### inap
- powered by openstack  
- provide single or dual processors, not have V5 yet.  
- so little flavor
- only local disk, and not easy to buy
## Conclusion
- Small vendors are **dying**
- Ali与AWS方向是一致的，不是单纯卖服务器，而是未来架构的preview
- IBM，腾讯，HW是有市场就抢，只做生意不讲信念
- 能做出竞争力的，需要有硬件能力，服务器，芯片，存储，网络的**硬**能力

# Bare Metal的前途和未来
## 提供Bare Metal服务的痛与乐
云计算的key就是伸缩和自动化，而bare metal在这两方面均面临很多的挑战。


## 使用Bare Metal的痛与乐
## 相比VM是否更能挣钱，or 相比使用VM，是否更加省钱
- 公有云本质是通过规模效应降低成本，host在公有云上的bare metal，如果不存在不可预期的资源伸缩，所能够缩减的成本是有限的
    - 只需付出服务器的成本，配套的网络，存储设备成本较小
- 公有云提供了多AZ，多地域部署，对需要业务冗余或就近介入的服务有收益，且公网普遍提供多线BGP，相比自建要成本更低
- 具备更加丰富的配套服务选择，不用自行开发维护


