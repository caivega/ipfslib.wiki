|用例编号|用例标题|预置条件<br>输入内容<br>预期结果|
|----------------|----------------|----------------|
|<a name="FCJT_getCurrency_000010"></a>FCJT_getCurrency_<br>000010|查询有效的全局代币|**预置条件**`假设USD是全局代币`<br><br>**输入内容**`SYMBOL参数为USD，tag包括validated和current`<br><br>**预期结果**`返回正确的USD相关信息，包括代币总量`|
|<a name="FCJT_getCurrency_000020"></a>FCJT_getCurrency_<br>000020|查询无效的全局代币_01|**预置条件**`无`<br><br>**输入内容**`SYMBOL参数为一个并不存在的全局代币，tag包括validated和current`<br><br>**预期结果**`返回相应的提示信息`|
|<a name="FCJT_getCurrency_000030"></a>FCJT_getCurrency_<br>000030|查询无效的全局代币_02|**预置条件**`无`<br><br>**输入内容**`SYMBOL参数为一个存在的全局代币，ISSUER参数为任意有效地址或任意字符串，tag包括validated和current`<br><br>**预期结果**`返回相应的提示信息`|
|<a name="FCJT_getCurrency_000040"></a>FCJT_getCurrency_<br>000040|查询有效的本地代币|**预置条件**`假设USD是本地代币`<br><br>**输入内容**`SYMBOL参数为USD，ISSUER参数为USD的发行地址，tag包括validated和current`<br><br>**预期结果**`返回正确的USD相关信息，包括代币总量`|
|<a name="FCJT_getCurrency_000050"></a>FCJT_getCurrency_<br>000050|查询无效的本地代币_01|**预置条件**`无`<br><br>**输入内容**`SYMBOL参数为一个并不存在的本地代币，ISSUER参数为空、为任意有效地址或任意字符串，tag包括validated和current`<br><br>**预期结果**`返回相应的提示信息`|
|<a name="FCJT_getCurrency_000060"></a>FCJT_getCurrency_<br>000060|查询无效的本地代币_02|**预置条件**`无`<br><br>**输入内容**`SYMBOL参数为一个存在的本地代币，但ISSUER参数不是发行地址，tag包括validated和current`<br><br>**预期结果**`返回相应的提示信息`|
