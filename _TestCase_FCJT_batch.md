|用例编号|用例标题|预置条件<br>输入内容<br>预期结果|
|----------------|----------------|----------------|
|<a name="FCJT_batch_000000~000610"></a>FCJT_batch_000000~000610|前62个用例参考：FCJT_sendTransaction_参数数组|**预置条件**`无`<br><br>**输入内容**`此部分用例参考“FCJT_sendTransaction_参数数组”的62个用例，其中的每个用例都需要多个交易参数组，在执行用例时一半交易用jt_sendTransaction，一半用jt_signTransactionn`<br><br>**预期结果**`参考“FCJT_sendTransaction_参数数组”中每个用例的输出结果`|
|<a name="FCJT_batch_000620"></a>FCJT_batch_000620|嵌套测试|**预置条件**`无`<br><br>**输入内容**`jt_batch的参数组可以仍然是jt_batch，因此jt_batch的参数组可以嵌套多层jt_batch，此用例测试jt_batch是否可以无限嵌套`<br><br>**预期结果**`不同的嵌套层级都可以返回正确的结果，不过当嵌套层级很大时，应该返回相应的错误提示信息，并且链不出故障`|
|<a name="FCJT_batch_000630"></a>FCJT_batch_000630|遍历测试|**预置条件**`无`<br><br>**输入内容**`用jt_batch遍历所有支持的接口请求，每个请求都是有效的`<br><br>**预期结果**`返回相应的正确信息`|