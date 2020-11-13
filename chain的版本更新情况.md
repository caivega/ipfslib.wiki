2020.11.13: 0.5.2-dev
  * 增加启动参数 -verify, 默认为false, 直接装载快照，启动时不一一验证区块，当设置为true时，会像以前一样，启动时会从0开始一一装载并验证区块
  * 增加检测节点及共识运行负载情况，实时调节交易处理速率，保持区块链共识稳定性
  * 增加reset功能，当时判断规则为超过6个区块没有响应，节点就会进行reset操作，重新加入共识网络（因为第二项功能现在加的比较给力，导致很难还原出这个需要reset的功能，建议多测测这一块。。。)
  * 增加订阅account及token(现在只有coin)的功能，文档已经更新（见wiki右边chain rpc文档），例如jt_subscribe["account", "jHb9CJAWyB4jr91VRWn96DkukG4bwdtyTh"], jt_subscribe["token", "TEST"]等