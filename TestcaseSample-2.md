|用例编号|用例标题|预置条件<img width=800/>|输入内容<img width=800/>|预期结果<img width=800/>|
| ------------- | ------------- | ------------- | ------------- | ------------- |
|FUNC_sendTransaction_000354|发行不可增发不可销毁全局代币，发行量为正小数，total_supply格式为“100.5/USD”，小数位数小于等于decimals|发起钱包有底层币；正确的发起钱包和秘钥；正确的接收钱包地址；有效的交易额；|正确的发币参数，发行量为正小数，total_supply格式为“100.5/USD”，且USD与symbol一致，但小数位数大于decimals  aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa|接收方能收到代币，余额变化正确|
|FUNC_sendTransaction_000354|发行不可增发不可销毁全局代币，发行量为正小数，total_supply格式为“100.5/USD”，小数位数小于等于decimals|发起钱包有底层币；正确的发起钱包和秘钥；正确的接收钱包地址；有效的交易额；|正确的发币参数，发行量为正小数，total_supply格式为“100.5/USD”，且USD与symbol一致，但小数位数大于decimals|接收方能收到代币，余额变化正确|
| Content Cell| Content Cell| Content Cell| Content Cell| Content Cell|