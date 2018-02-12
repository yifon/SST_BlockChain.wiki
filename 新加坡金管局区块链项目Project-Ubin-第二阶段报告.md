1. 介绍

1.1 背景

1.1.1 项目背景

2016年下半年，在令到新加坡成为智慧金融中心的大愿景下，新加坡金融管理局（MAS）联合了若干金融和科技机构开始了一个把分布式账本技术应用在跨行支付和证券交易、清算、结算领域的试验。这个试验就叫做Project Ubin。其目的是发展出一套更高效易用的基于央行发行电子货币的金融系统以取代现有系统。

项目第一阶段成功做出了一个基于以太坊的分布式账本原型，测试了使用央行发行电子货币来进行跨行交易的可行性。第二阶段主要是研究如何运用分布式账本技术来实现关注流动性节约机制（Liquidity Saving Mechanism - LSM）的大额实时结算系统功能。第二阶段的另一个目标是了解分布式账本下大额实时结算系统如何保护交易的私密性。

1.1.2 大额实时结算系统 - RTGS

大额实时结算系统 （Real Time Gross Settlement - RTGS）顾名思义就是用来处理大额实时跨行交易结算的系统。MAS现在运行着一个叫做MAS Electronic Payment System (MEPS+)的大额实时结算系统。该系统每天约有25，000个交易，每笔交易的最大额度可以去到10亿新加坡元，每天的总交易额高达700亿新加坡元。

世界上绝大部分RTGS系统都是中心化设计，即有一个中心的服务提供方。这样就有出现单点故障的风险。RTGS交易的大额资金属性也要求系统必须能降低金融市场的流动性阻塞（liquidity gridlocks）。RTGS系统的一个关键功能就是通过流动性节约机制（Liquidity Saving Mechanism - LSM）去解决交易中出现的流动性阻塞。

下面是一个简单的流动性阻塞例子以及解决方法：
![simple gridlock](https://raw.githubusercontent.com/yifon/SST_BlockChain/master/gridlocks.JPG)
因为银行余额不足，交易1、2、3如果分别单独执行的话是不能够成功的。LSM的解决方法就是通过交易净额结算来避免流动性阻塞。传统的LSM都是通过一个中间系统来管理，因为LSM首先需要一个单一的整合视角来计算所有的交易情况。

今天，MAS既扮演跨行交易平台提供方的角色，又是MEPS+的监管者。

1.1.3 DLT
分布式账本（DLT）是一种允许不同的角色可以安全地一起管理相同数据的技术。系统参与方可以相信数据不会被篡改，并且可以控制对数据的访问。DLT是在1920/1930年代密码学的基础上发展而来。但它的真正兴起要一直到2009年比特币的发明。今天，这项技术已经进化到可以解决不同的业务问题。

对于金融行业和传统中心化结算系统来说，DLT有一些特别的适合它们的特点：

- 首先，它有潜力可以加强数据的可靠性和可追溯性。这种非中心化的数据处理和存储方法有更好的潜力避免单点故障。

- 另外，它有明确严格的账本管理和记录规则。交易记录在系统之前必须得到多个参与方的共识。这可以降低甚至去掉交易的事后查核。因为数据已经在交易过程中得到交易方的同意和验证。

- 最后，隐私和保密是金融部门的基本需求，必须要有额外的技术协议和方法来确保非中心化的数据私密性或有限访问。

下图是一个简单的有中间管理方的传统架构到没有中间方的非中心化系统转换图：
![transition](https://raw.githubusercontent.com/yifon/SST_BlockChain/master/pic/transition.JPG)

1.2 项目第二阶段的目标和方法

项目第二阶段目标是基于三个DLT平台开发出三个有特定功能的大额交易结算系统的原型。这三个平台分别是Corda、超级账本Fabric、Quorum。三个原型都会在微软的Azure云上进行项目开发。项目最重要的一个演示功能就是如何在非中心化网络下即能实现流动性节约机制LSM，又能保持交易的私密性。项目原型要达到以下六个要求：

- 实现央行发行电子货币来进行实时大额跨行交易结算

- 没有单点故障的分布式架构

- 支持不同优先级、暂停、取消的统一交易队列处理系统

- 只有相关的交易参与者才能看到交易细节

- 交易一经完成就是最终的、不可篡改的

- 支持交易净额结算，有流动性节约机制

项目第二阶段从2017年7月开始。三个工作组-Corda、Fabric、Quorum分别基于相同的目标做出了不同方案的原型。注意这次原型验证并非三种方案的量化对比。

三个方案是基于相同的用户界面完成的以便我们作评估。三个方案的原代码也可以从GitHub获取：https://github.com/project-ubin

下面开始三个方案的设计和实现说明：


2. 项目范围和系统设计

2.1 范围

如1.2 章节所述，第二阶段的关键功能性需求是在DLT上实现使用电子货币的资金转移。这包括一个有优先级的交易命令排队机制，和一个可以判断交易是否可以马上执行、延迟执行或必须要取消的系统。一个最简单的场景是交易都可以从发起方成功扣款然后转给接受方。但现实中经常会发生扣款方余额不足导致交易不能马上执行而被放到一个交易等待队列里，而其交易还可以有优先级。这些复杂性使得一些转出交易必须要等到有新的转入交易完成，或一个流动性阻塞解决方案执行后才能完成。

所有在DLT的交易必须有严格的保密性。并且在DLT完成的交易必须有法律意义上的完成和最终特性。

下图总结了项目第二阶段的功能范围。这份报告主要分析三个重点功能 - 资金转移、排队机制和流动性阻塞解决方案：
![scope](https://raw.githubusercontent.com/yifon/SST_BlockChain/master/pic/funcScop.JPG)

项目GitHub网站还讨论了系统设计的不同选项，欢迎参考：https://github.com/project-ubin


2.2 三个DLT平台的特性和设计考量

2.2.1 Corda

Corda是受区块链技术启发的，一个专门为受规管的金融机构设计的DLT平台。它可以在大量的已确认的参与机构之间记录、管理、同步商业合约，并且保持交易的隐私。

2.2.2 Hyperledger Fabric

2.2.3 Quorum

3. Key functional design

3.1 Fund transfer

3.1.1 Corda

3.1.2 Hyperledger Fabric

3.1.3 Quorum

3.2 Queue mechanism

3.2.1 Corda

3.2.2 Hyperledger Fabric

3.2.3 Quorum

3.3 Gridlock resolution

3.3.1 Corda

3.3.2 Hyperledger Fabric

3.3.3 Quorum

4 Key observations and findings

4.1 Corda

4.2 Hyperledger Fabric

4.3 Quorum

4.4 Microsoft Azure

5 Future considerations

5.1 Resilience and cloud readiness

5.2 7X24 operations

5.3 Liquidity saving mechanism (LSM)

5.4 Degree of decentralisation

5.5 Managing multi nodes

5.6 Role of central operator

6 Conclusion



