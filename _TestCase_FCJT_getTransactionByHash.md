|用例编号|用例标题|预置条件<br>输入内容<br>预期结果|
|----------------|----------------|----------------|
|<a name="FCJT_getTransactionByHash_000010"></a>FCJT_getTransactionB<br>yHash_000010|查询有效交易哈希-底层币|**预置条件**`无`<br><br>**输入内容**`查询有效交易哈希，交易内容为底层币（发币的交易、发送币的交易、底层币、代币等）`<br><br>**预期结果**`返回正确的交易信息`|
|<a name="FCJT_getTransactionByHash_000020"></a>FCJT_getTransactionB<br>yHash_000020|查询有效交易哈希-token|**预置条件**`无`<br><br>**输入内容**`查询有效交易哈希，交易内容token`<br><br>**预期结果**`返回正确的交易信息`|
|<a name="FCJT_getTransactionByHash_000030"></a>FCJT_getTransactionB<br>yHash_000030|查询有效交易哈希-memos|**预置条件**`无`<br><br>**输入内容**`查询有效交易哈希，交易内容包含memos`<br><br>**预期结果**`返回正确的交易信息和memos`|
|<a name="FCJT_getTransactionByHash_000040"></a>FCJT_getTransactionB<br>yHash_000040|查询无效交易哈希|**预置条件**`无`<br><br>**输入内容**`查询无效交易哈希：数字、字符串、参数为空等（不存在的交易哈希、乱码数字字符串等）`<br><br>**预期结果**`返回相应错误提示`|
|<a name="FCJT_getTransactionByHash_000050"></a>FCJT_getTransactionB<br>yHash_000050|查询有效交易哈希，full参数为true|**预置条件**`无`<br><br>**输入内容**`查询有效交易哈希，带full参数且full参数为true`<br><br>**预期结果**`返回正确的交易信息和meta信息`|
|<a name="FCJT_getTransactionByHash_000060"></a>FCJT_getTransactionB<br>yHash_000060|查询有效交易哈希，full参数为false|**预置条件**`无`<br><br>**输入内容**`查询有效交易哈希，带full参数且full参数为false`<br><br>**预期结果**`返回正确的交易信息，但是不返回meta信息`|
|<a name="FCJT_getTransactionByHash_000070"></a>FCJT_getTransactionB<br>yHash_000070|查询有效交易哈希，错误的full参数名称|**预置条件**`无`<br><br>**输入内容**`查询有效交易哈希，full参数名称错误，比如"fuuulll": false`<br><br>**预期结果**`返回相应的提示信息`|