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

1.1.3 DLT

1.2 objectives and approach of phase2

2. scope and system designs
2.1 overall functioanl scope

2.2 workstream characterristics and design considerations

2.2.1 Corda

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



