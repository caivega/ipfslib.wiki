- [JSON RPC API](#json-rpc-api)
	- [JSON-RPC methods](#json-rpc-methods)
		* [jtm_peers](#jtm_peers)
		* [jtm_addPeer](#jtm_addPeer)
		* [jtm_removePeer](#jtm_removePeer)

## <a name="json-rpc-api"><a name="json-rpc-methods"></a>JSON RPC API Reference
***

#### <a name="jtm_peers"></a>jtm_peers 返回当前节点连接列表

返回当前节点连接列表

##### Parameters 参数
无

##### Returns 返回值

`ARRAY` - 当前节点连接信息列表

##### Example 举例
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jtm_peers","params":[],"id":1}' http://localhost:7045/v1/jsonrpc

// Result 结果
{
	"id": 1,
	"jsonrpc": "2.0",
	"result":[
	{
		"Endpoint": "",
		"Id": "12D3KooWJQ8Eg4RVNUWPAMxeXouamXBiGr5cmogEFPAXA2trDu8m",
		"Index": 0,
		"Location": "mac:7001",
		"Name": "node1",
		"PeerId": "12D3KooWJQ8Eg4RVNUWPAMxeXouamXBiGr5cmogEFPAXA2trDu8m",
		"PublicKey": "080112207f837d5ba93751d4a8243211fcf2f78d3c4d770e8747fd27b66218b1b61e7aa2",
		"Status": "consensused"
	},
	{
		"Endpoint": "/ip4/0.0.0.0/tcp/7002/p2p/12D3KooWBaR65cviWrbKKmrJuCNRVY3bYZhwXgjLeLoBkTNa4Hun",
		"Id": "12D3KooWBaR65cviWrbKKmrJuCNRVY3bYZhwXgjLeLoBkTNa4Hun",
		"Index": 1,
		"Location": "mac:7002",
		"Name": "node2",
		"PeerId": "12D3KooWBaR65cviWrbKKmrJuCNRVY3bYZhwXgjLeLoBkTNa4Hun",
		"PublicKey": "080112201a248b30beb905f23b11c19b89f9ba95e30acddc314851467974f6d9a69d61dd",
		"Status": "consensused"
	},
	...
	]
}
```

***

#### <a name="jtm_addPeer"></a>jtm_addPeer 添加新的节点到当前节点连接列表

添加新的节点到当前节点连接列表

##### Parameters 参数
`ARRAY` - 节点地址列表

##### Returns 返回值

`STRING` - 调用结果

##### Example 举例
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jtm_addPeer","params":["/ip4/0.0.0.0/tcp/7002/p2p/12D3KooWBaR65cviWrbKKmrJuCNRVY3bYZhwXgjLeLoBkTNa4Hun"],"id":1}' http://localhost:7045/v1/jsonrpc

// Result 结果
{
	"id": 1,
	"jsonrpc": "2.0",
	"result":"add done"
}
```

***

#### <a name="jtm_removePeer"></a>jtm_removePeer 从当前节点列表中删除给定的节点

从当前节点列表中删除给定的节点

##### Parameters 参数
`ARRAY` - 节点地址列表

##### Returns 返回值

`STRING` - 调用结果

##### Example 举例
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jtm_removePeer","params":["12D3KooWBaR65cviWrbKKmrJuCNRVY3bYZhwXgjLeLoBkTNa4Hun"],"id":1}' http://localhost:7045/v1/jsonrpc

// Result 结果
{
	"id": 1,
	"jsonrpc": "2.0",
	"result":"remove done"
}
```