## 连接方法
### RPC
命令行参数
  * -rpc 启动rpc服务，默认为false，不启动rpc服务
  * -rpcaddr 设置rpc服务的地址，默认为"localhost"
  * -rpcport 设置rpc服务的端口，默认为7545 
   
URL：http://{rpcaddr}:{rpcport}/v1/jsonrpc
   
### Websocket

命令行参数：
  * -ws 启动websocket服务，默认为false, 不启动websocket服务
  * -wsaddr 设置websocket服务的地址，默认为"localhost"
  * -wsport 设置websocket服务的端口，默认为7546

测试网页: http://{wsaddr}:{wsport}/test   
URL: ws://{wsaddr}:{wsport}/v1/jsonrpc

测试网页: http://{wsaddr}:{wsport}/subscribe   
URL: ws://{wsaddr}:{wsport}/v1/subscribe

注：两者功能一致，推荐发送命令使用/v1/jsonrpc, 订阅区块等信息使用/v1/subscribe