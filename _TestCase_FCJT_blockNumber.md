|用例编号|用例标题|预置条件<br>输入内容<br>预期结果|
|----------------|----------------|----------------|
|<a name="FCJT_blockNumber_000010"></a>FCJT_blockNumber_000<br>010|查询最新区块号，无参数|**预置条件**`无`<br><br>**输入内容**`发起查询请求，等待5秒或10秒（同步时间），再次发起查询请求`<br><br>**预期结果**`每次都能返回最新区块号，第二次返回的区块号比第一次大`|
|<a name="FCJT_blockNumber_000020"></a>FCJT_blockNumber_000<br>020|查询最新区块号，type参数为number|**预置条件**`无`<br><br>**输入内容**`type参数为number`<br><br>**预期结果**`返回最新区块号`|
|<a name="FCJT_blockNumber_000030"></a>FCJT_blockNumber_000<br>030|查询最新区块号，type参数为info|**预置条件**`无`<br><br>**输入内容**`type参数为info`<br><br>**预期结果**`返回最新区块号，以及该区块中的交易数量`|
