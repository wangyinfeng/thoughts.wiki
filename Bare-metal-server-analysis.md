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
# Bare metal server的主要玩家
## 国内玩家
### 腾讯黑石
### 阿里神龙
### 金山
### UCloud 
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
- AWS bare metal是否只为VMware on AWS提供?
### Azure
Only support VMware on bare metal.

Microsoft created this new service that allows the full VMware stack on Azure bare-metal hardware, co-located with other Azure services, without the help or support of the vendor.Support by third-party partner

VMware is not happy with Microsoft and is likely going to be even more upset with this other party who is helping Microsoft.

https://azure.microsoft.com/mediahandler/files/resourcefiles/58e3ce15-a9fd-452b-9d4a-842ac5fe853f/VMware_to_Azure_migration_TCO_guidance.pdf

### Google

### inap
- powered by openstack  
- provide single or dual processors, not have V5 yet.  
- so little flavor
- only local disk, and not easy to buy

**died already**

小服务商无法与巨头竞争，无法定制芯片，研发加速卸载硬件，无法获取网络，存储厂商的vip支持，没有生产服务器的能力（OCP这是美好的愿望，也是巨头的游戏）

# Bare Metal的前途和未来
## 提供Bare Metal服务的痛与乐
## 使用Bare Metal的痛与乐
## 相比VM是否更能挣钱，or 相比使用VM，是否更加省钱
