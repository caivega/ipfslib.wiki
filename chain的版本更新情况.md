2020.11.13: 0.5.2-dev, 532476773efc3c9eb62149b63b45bdcc11698cff
  * 增加启动参数 -verify, 默认为false, 直接装载快照，启动时不一一验证区块，当设置为true时，会像以前一样，启动时会从0开始一一装载并验证区块
  * 增加检测节点及共识运行负载情况，实时调节交易处理速率，保持区块链共识稳定性
  * 增加reset功能，当时判断规则为超过6个区块没有响应，节点就会进行reset操作，重新加入共识网络, 待测试验证
  * 增加订阅account及token(现在只有coin)的功能，文档已经更新（见wiki右边chain rpc文档），例如jt_subscribe["account", "jHb9CJAWyB4jr91VRWn96DkukG4bwdtyTh"], jt_subscribe["token", "TEST"]等

2020.11.14: 0.5.2-dev, c707d4ada0df82b5cca5d270befda7df3b3a6213
  * fixed the bugs, [#123](https://github.com/caivega/ipfslib/issues/123), [#121](https://github.com/caivega/ipfslib/issues/121), [#119](https://github.com/caivega/ipfslib/issues/119), [#118](https://github.com/caivega/ipfslib/issues/118), [#106](https://github.com/caivega/ipfslib/issues/106), [#105](https://github.com/caivega/ipfslib/issues/105), [#102](https://github.com/caivega/ipfslib/issues/102), [#101](https://github.com/caivega/ipfslib/issues/101)
  * 重构了RPC接口及Websocket接口对参数类型与内容的验证部分相关代码
  * 解决了同步时节点异常关闭导致的快照不完整后，后续同步区块验证不过的问题

2020.11.17: 0.5.2-dev, 40e7b904af8f335b8d615af73fcb4e2a29eb8f98
  * fixed the bugs, [#102](https://github.com/caivega/ipfslib/issues/102), [#61](https://github.com/caivega/ipfslib/issues/61), [#127](https://github.com/caivega/ipfslib/issues/127), [#129](https://github.com/caivega/ipfslib/issues/129), [#128](https://github.com/caivega/ipfslib/issues/128)

2020.11.19: 0.5.2-dev, 0ae6efcd17aa78ea4fc6676ff56a0f1b48afe377
  * fixed the bugs, [#125](https://github.com/caivega/ipfslib/issues/125)
  * 重构了银关，理顺了底层币与发行币的帐本结构及发行相关的代码     
    > 现在底层币与发行币，都可以通过jt_getCurrency查询币及其发行情况，同时在genesis block可以定义底层币的属性
  * 修复reset consensus发现的问题，待测试验证

2020.11.20: 0.5.3-dev, 4727458b5547b7e8226c76e5c486b91c5f0ea551
  * fixed the bugs, [#17](https://github.com/caivega/ipfslib/issues/17)
  * 完善subscribe功能，关于这个功能，具体可以了解 [#131](https://github.com/caivega/ipfslib/issues/131) 

2020.11.23: 0.5.3-dev, 929ee3bec363e330cbbc8afa2c96ff2bfa9f4cbc
  * 修复reset consensus发现的问题，待测试验证

2020.11.24: 0.5.3-dev, 3e0bc7042e5984d3ecab3c1f5c11509c0f116ed6
  * 修复reset consensus发现的问题，待测试验证

2020.11.26: 0.5.3-dev, c28c5dec9061f6eaf693d62c3c16df9cac3988d3
  * 完善subscribe功能的all及local币的支持，具体见 [#131](https://github.com/caivega/ipfslib/issues/131) 
  * 修复websocket的有些请求出错没有返回的问题

2020.11.30: 0.5.3-dev, b8b3a47bbb6a950fe6b30c5840ef3521eb3046b9
  * 修复节点不论什么原因处于非共识状态时，交易处理与发送网络消息将尽量不影响其他节点，以保证整个网络的稳定性

2020.12.04: 0.5.3-dev, c4ea988576d56f7dd021956ae488a82d0a37ed80
  * fixed the bugs, [#133](https://github.com/caivega/ipfslib/issues/133), [#134](https://github.com/caivega/ipfslib/issues/134), [#136](https://github.com/caivega/ipfslib/issues/136)

2020.12.05: 0.5.3-dev, ee7cce7b3503965e6eb8a637dae9989b79d6ffa7
  * fixed the bugs, [#20](https://github.com/caivega/ipfslib/issues/20)

2020.12.07: 0.5.3-dev, 4bf84706d7386af784899a6678814ed8f7a8a74a
  * fixed the bugs, [#50](https://github.com/caivega/ipfslib/issues/50), [#55](https://github.com/caivega/ipfslib/issues/55)
  * 修复有时交易处理信息不返回或者返回比较慢的问题

2020.12.08: 0.5.3-dev, 908883e888359c62d84ae208687013680625d077
  * fixed the bugs, [#137](https://github.com/caivega/ipfslib/issues/137)

2020.12.09：0.5.3-dev, e13440cfe317f8e64723aeb598f88d522012696f
  * fixed the bugs, [#94](https://github.com/caivega/ipfslib/issues/94), [#138](https://github.com/caivega/ipfslib/issues/138)
  * 修复subscribe与unsubscribe返回响应信息及参数验证问题
  * 增加区块交易数平滑处理算法，交易在区块间分布更加合理
  * 增加日期到jt_version返回的版本号中，例如"v0.5.3 dev-20201209"

2020.12.10: 0.5.3-dev, 13609a6bc8b38d85f0f2e2824dae6714819b5233
  * fixed the bugs, [#139](https://github.com/caivega/ipfslib/issues/139)
  * 增加程序自身hash(sha1)到jt_version返回的版本信息中,并增加返回version的JSON格式(当请求参数非空且为["json"]时)

2020.12.11: 0.5.3-dev, f5ee6f87b274b34c1ac9a550dfc27ef8e8c790ef
  * fixed the bugs, [#145](https://github.com/caivega/ipfslib/issues/145)

2020.12.14: 0.5.3-dev, 9a4534fab8c03280fb2ff7792b1aa5a9c6d600ed
  * 参考新的[返回错误格式](https://github.com/caivega/ipfslib/wiki/%E8%BF%94%E5%9B%9E%E9%94%99%E8%AF%AF%E4%BF%A1%E6%81%AF%E6%A0%BC%E5%BC%8F)，更新了rpc错误返回格式以试用

2020.12.15: 0.5.3-dev, 6f1c7784362ef2ca7245c0ad9cca4cc195e2a57d
  * 按[接口调用中底层币及代币数值表示 #148](https://github.com/caivega/ipfslib/issues/148)更新了一个版本试用

2020.12.16: 0.5.3-dev, be83b3f3cf9773881eb5fcf277e9b9afe8caaa8c
  * 解决压力测试中rpc不响应问题
  * 增加更详细的接口调用相关日志

2020.12.18: 0.5.3-dev, 5e33e78601f0e714aaaffdfa527c74bfd553f107
  * 解决压力测试中rpc不响应及交易处理死锁问题
  * fixed the bugs, [#150](https://github.com/caivega/ipfslib/issues/150)

2020.12.19: 0.5.3-dev, 49d38d4b40e8ddaaac5f2f37a4e738a6fd75837a
  * 修复退出共识的节点在压力测试下无法再进入共识状态的问题

2020.12.20: 0.5.3-dev, 6c8cb2a47ebd62cacb9c70cd68c0db46d7dff784
  * 修复退出共识的节点在压力测试下无法同步区块的问题

2020.12.22: 0.5.3-dev, 4d79cede520d8eb6752703f588cd4a9b83370d91
  * fixed the bugs, [#149](https://github.com/caivega/ipfslib/issues/149), [#151](https://github.com/caivega/ipfslib/issues/151)
  * 增加更详细的同步相关的日志

2020.12.23: 0.5.3-dev, c6da505c43c4adaf54df46aa26d97c96ed095d34
  * 再次修复退出共识的节点在压力测试下无法同步区块的问题, 待验证

2020.12.24: 0.5.3-dev, 093513d2273e16f9916ac9c9084bb41f9370ca48
  * 重构同步相关代码
  * 再次修复退出共识的节点在压力测试下无法同步区块的问题, 待验证

2020.12.25: 0.5.3-dev, 902249ad93c1a02566ff6551ff39df60b2eaf7e1
  * 降低大量交易积压时候占用内存及相关资源使用量

2020.12.28: 0.5.3-dev, 16ebb5ac655e047191afbb95e499766a5733049d
  * 新版本rpc格式, 更多关于新版本rpc格式讨论见 [#135](https://github.com/caivega/ipfslib/issues/135)
  * fixed the bugs, [#154](https://github.com/caivega/ipfslib/issues/154), [#155](https://github.com/caivega/ipfslib/issues/155), [#158](https://github.com/caivega/ipfslib/issues/158), [#159](https://github.com/caivega/ipfslib/issues/159)

2020.12.29: 0.5.3-dev, e6b44577a82873fc39752544df05f0d922af079f
  * fixed the bugs, [#160](https://github.com/caivega/ipfslib/issues/160), [#157](https://github.com/caivega/ipfslib/issues/157)
  * fixed the bugs, [#156](https://github.com/caivega/ipfslib/issues/156), [#161](https://github.com/caivega/ipfslib/issues/161)

2020.12.30: 0.5.3-dev, a4d79e9198c743015b3b0ba55282915316d70d72
  * fixed the bugs, [#162](https://github.com/caivega/ipfslib/issues/162)

2020.12.31: 0.5.3-dev, 6878ac22309b89ed8ce8f58b6d76e101e878082d
  * 再次修复退出共识的节点在压力测试下无法同步区块的问题, 待验证
  * 重构数值表示部分代码，以便支持多于64位的数值表示，比如256位的
  * fixed the bugs, [#164](https://github.com/caivega/ipfslib/issues/164)

2021.01.02: 0.5.3-dev, c85d82ae7cb89316bf2190fcd7450f635d5eaf98
  * 修复节点程序异常退出，快照不完整的情况下能够正常启动并进入共识状态

2021.01.03: 0.5.3-dev, bcc6a93d716c6b4916bf52f55df8fb591ab54965
  * 修复帐本同步验证的bug

2021.01.05: 0.5.3-dev, 90245c2115345d5b23c28d32bd1c74b980dac99a
  * 修复共识过程中验证区块的一个bug
  * 加强节点间通讯消息验证强度

2021.01.07: 0.5.3-dev, 780c20d1a3245c4ed02491403b15d342c3ee8635
  * fixed the bugs, [#165](https://github.com/caivega/ipfslib/issues/165), [#167](https://github.com/caivega/ipfslib/issues/167), [#168](https://github.com/caivega/ipfslib/issues/168)
  * 增加快速交易标志位，标志位为0x40000000，也即1073741824 

2021.01.08: 0.5.3-dev, 11136a72e75c20ffdf5c78fe4389b191d9a037ed
  * 修复交易签名一致性验证的一个bug

2021.01.11: 0.5.3-dev, 04c8f9a27b4f9ae2e0f7a74c592a900f7d5d8575
  * fixed the bugs, [#169](https://github.com/caivega/ipfslib/issues/169), [#166](https://github.com/caivega/ipfslib/issues/166)

2021.01.12: 0.5.3-dev, 45ccbb4a86b9a94e7a5c38fbb9910932b87d892a
  * fixed the bugs, [#170](https://github.com/caivega/ipfslib/issues/170), [#171](https://github.com/caivega/ipfslib/issues/171)

2021.01.13: 0.5.3-dev, 5aa567d27f68102434021e72cbd0bad2349ae99e
  * fixed the bugs, [#173](https://github.com/caivega/ipfslib/issues/173)

2021.01.15: 0.5.3-dev, c552afbe3e28b9fbc03a884397d38562e4a77721
  * 根据带宽限制交易的memo大小，以平衡交易处理与共识稳定之间的关系

2021.01.20: 0.5.4-dev, dced3187a9cf7f31f27fa66669a7b80fb62d94b5
  * 升级测试环境到9个共识节点
  * 修复Flags=0不返回的问题

2021.01.23: 0.5.4-dev, 88ff7726b5023cecb9713777fe480629c3dc99d4
  * 修复在5节点扩到9节点中共识暂停问题

2021.01.28: 0.5.4-dev, c7f86b8253d8858922fe8ed8c99547c1091cd329
  * 修复在某些情况下共识容易卡在prepare阶段的问题

2021.02.01: 0.5.4-dev, 6b4858238af26334e68e2b4f634551a520945ae8
  * enhancement [#163](https://github.com/caivega/ipfslib/issues/163)

2021.02.02: 0.5.4-dev, 95e57512b464d7595068a4dda3e2fe1cfae85d1b
  * fixed the bugs, [#175](https://github.com/caivega/ipfslib/issues/175), [#177](https://github.com/caivega/ipfslib/issues/177)
  * 修复非ECDSA私钥保存为ECDSA私钥导致非ECDSA帐户无法签署正确交易的问题

2021.02.03: 0.5.4-dev, 81703d5853ddae53462288d8ad202510a6d30e9b
  * bug [#177](https://github.com/caivega/ipfslib/issues/177), [#179](https://github.com/caivega/ipfslib/issues/179)

2021.02.04: 0.5.4-dev, d083a50b96df7ad31ddd275f80e260016e992ce4
  * fixed the bugs, [#180](https://github.com/caivega/ipfslib/issues/180)
  * enhancement [#178](https://github.com/caivega/ipfslib/issues/178), update [#163](https://github.com/caivega/ipfslib/issues/163)

2021.02.07: 0.5.4-dev, db1bf99761871c1bbe1b67e2bd6286eba58177fc
  * fixed the bugs, [#181](https://github.com/caivega/ipfslib/issues/181)

2021.02.08：0.5.4-dev, f080e8c2b57b52cabd3cef2718439ab6305d3f46
  * fixed the bugs, [#182](https://github.com/caivega/ipfslib/issues/182), [#183](https://github.com/caivega/ipfslib/issues/183)

2021.02.18: 0.6.4-dev, f79a420c94324f0e122b265a2e7be26573c78249
  * fixed the bugs, [#185](https://github.com/caivega/ipfslib/issues/185), [#186](https://github.com/caivega/ipfslib/issues/186), [#187](https://github.com/caivega/ipfslib/issues/187), [#188](https://github.com/caivega/ipfslib/issues/188)
  * 添加root_hash字段到帐本

2021.02.19: 0.6.4-dev, 296452520315a8b88ae584f9dbaf97df72b56c7e
  * 修复压测中出现缓冲池满导致没办法进入共识状态的问题
  * fixed the bugs, [#189](https://github.com/caivega/ipfslib/issues/189)