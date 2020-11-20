- [JSON RPC API](#json-rpc-api)
	- [JSON-RPC methods](#json-rpc-methods)
		* [jt_version](#jt_version)
		* [jt_createWallet](#jt_createWallet)
		* [jt_createAccount](#jt_createAccount)
		* [jt_getAccount](#jt_getAccount)
		* [jt_accounts](#jt_accounts)
		* [jt_getCurrency](#jt_getCurrency)
		* [jt_blockNumber](#jt_blockNumber)
		* [jt_getBalance](#jt_getBalance)
		* [jt_getBlockByHash](#jt_getBlockByHash)
		* [jt_getBlockByNumber](#jt_getBlockByNumber)
		* [jt_getTransactionCount](#jt_getTransactionCount)
		* [jt_getBlockTransactionCountByHash](#jt_getBlockTransactionCountByhash)
		* [jt_getBlockTransactionCountByNumber](#jt_getBlockTransactionCountByNumber)
		* [jt_getTransactionByIndex](#jt_getTransactionByIndex)
		* [jt_getTransactionByHash](#jt_getTransactionByHash)
		* [jt_getTransactionByBlockHashAndIndex](#jt_getTransactionByBlockHashAndIndex)
		* [jt_getTransactionByBlockNumberAndIndex](#jt_getTransactionByBlockNumberAndIndex)
		* [jt_getTransactionReceipt](#jt_getTransactionReceipt)
		* [jt_sign](#jt_sign)
		* [jt_sendTransaction](#jt_sendTransaction)
		* [jt_signTransaction](#jt_signTransaction)
		* [jt_sendRawTransaction](#jt_sendRawTransaction)
		* [jt_subscribe](#jt_subscribe)
		* [jt_unsubscribe](#jt_unsubscribe)
		* [jt_listSubscribe](#jt_listSubscribe)
  	- [JSON RPC API Reference](#json-rpc-api-reference) 
  	- [默认区块参数](#the-default-block-parameter)

## <a name="json-rpc-api"><a name="json-rpc-methods"></a>JSON RPC API Reference

***

#### <a name="jt_version"></a>jt_version 显示当前版本

返回当前版本号


##### Parameters 参数
无

##### Returns 返回值

`STRING` - 当前版本号

##### Example 举例
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_version","params":[],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id":1,
  "jsonrpc":"2.0",
  "result":"v0.2.1-dev"
}
```
***
#### <a name="jt_createWallet"></a>jt_createWallet 随机创建一个帐户并返回（因私钥会在网络上明文传输，建议仅测试环境或本机使用）

返回随机创建帐户的地址及私钥

##### Parameters 参数

1. 选择使用的非对称加密方法，可选参数，默认支持ECDSA，当前支持三种，ECDSA(ecdsa), Ed25519(ed25519)及SM2(sm2)

```js
每种格式如下：
ECDSA: "ECDSA", "ecdsa", "Ecdsa"
Ed25519: "ED25519", "ed25519", "Ed25519"
SM2: "SM2", "sm2", "Sm2"
```

```js
params: []
```

##### Returns 返回值

`OBJECT` - 创建的帐户的地址及私钥


##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_createWallet","params":[],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": [
        {
            "address": "jHotQgzTXafwWpV7xRqPLffMtbQ59iJBfQ",
            "secret": "ssJAzWCn6FJhr586mP6VoGdZDpdHM",
            "type": "ECDSA"
        }
    ]
}
```


##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_getAccount","params":["j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E", "validated"],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果，底层币的帐户信息
{
  "id":1,
  "jsonrpc":"2.0",
  "result":
  {
    "ledger_index": 0,
    "account_data":{
    "LedgerEntryType": "AccountRoot",
    "Account": "j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E",
    "Sequence": 28,
    "Balance": "97999599999728"
    }
  }
}

// 或者，代币的帐户信息
{
  "id":1,
  "jsonrpc":"2.0",
  "result":
  {
    "ledger_index": 0,
    "account_data":{
    "LedgerEntryType": "AccountRoot",
    "Account": "j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E",
    "Sequence": 28,
	 "Balance":{
		"currency": "Test",
		"issuer": "jjjjjjjjjjjjjjjjjjjjjhoLvTp",
		"value": "1e16"
	 }
    }
  },
}
```

***

#### <a name="jt_createAccount"></a>jt_createAccount 在服务器端创建一个帐户

返回给定地址的帐户地址，昵称及帐户类型。用jt_createAccount创建的帐户，在创建的节点上保存了完整的账户信息，在该节点转账可以不需要secret。如果不需要在节点保存账户信息，可以使用jt_createWallet创建账户。

##### Parameters 参数

1. `STRING` - 所要创建的帐户的昵称
2. 选择使用的非对称加密方法，可选参数，默认支持ECDSA，当前支持三种，ECDSA(ecdsa), Ed25519(ed25519)及SM2(sm2)


```js
params: [
   "test"
]
```

##### Returns 返回值

`OBJECT` - 创建的帐户的地址，昵称及类型

##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_createAccount","params":["test"],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id":1,
  "jsonrpc":"2.0",
  "result":[
    {
      "address": "jfrF6GSAUmSJk8XtdQxBGjhRVxDsfTjMYk",
      "nickname": "test",
      "type": "ECDSA"
    }
  ]
}
```

***

#### <a name="jt_getAccount"></a>jt_getAccount 获取帐户信息

返回给定地址的帐户信息

##### Parameters 参数

1. `DATA|ADDRESS|NICKNAME` - 所要查询余额的地址或昵称
2. `STRING|SYMBOL` - 可省略，所要查询的代币符号
3. `STRING|ISSUER` - 可省略，所要查询的代币的发行地址
4. `QUANTITY|TAG` - 可省略，详见 [默认区块参数](#the-default-block-parameter)。但如果参数3. `STRING|ISSUER`存在，则不可省略。

```js
params: [
        "j9cNXcPE7PVQpuWcTYZixThN8tWMj5mAZm",
        "TSC_123",
        "jHb9CJAWyB4jr91VRWn96DkukG4bwdtyTh",
        "validated"
    ]
```

##### Returns 返回值

`OBJECT` - 当前帐户信息


##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_getAccount","params":["j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E", "validated"],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id":1,
  "jsonrpc":"2.0",
  "result":
  {
    "ledger_index": 0,
    "account_data":{
    "LedgerEntryType": "AccountRoot",
    "Account": "j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E",
    "Sequence": 28,
    "Balance": "97999599999728"
    }
  }
}
```

***

#### <a name="jt_accounts"></a>jt_accounts 账户列表

返回客户端所拥有的地址列表.


##### Parameters 参数
无

##### Returns 返回值

`Array of STRING` - 客户端所拥有的所有地址及昵称

##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_accounts","params":[],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": [
    "jPtkTgG9o4Jfq6w5G6FaNGgEnVRsSNoUuB:test",
    "jfRiTK5t9uBcmfYp5B95q5k3oggdwGLcSv",
    "j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E"
  ]
}
```
***

#### <a name="jt_getCurrency"></a>jt_getCurrency 获取代币信息

返回给定代币的相关信息

##### Parameters 参数

1. `STRING|SYMBOL` -  所要查询的代币符号
2. `STRING|ISSUER` - 可省略，所要查询的代币的发行地址
3. `QUANTITY|TAG` - 可省略，详见 [默认区块参数](#the-default-block-parameter)。但如果参数2. `STRING|ISSUER`存在，则不可省略。

```js
params: [
        "TSC_122",
        "jjjjjjjjjjjjjjjjjjjjjhoLvTp",
        "validated"
    ]
```

##### Returns 返回值

`OBJECT` - 当前帐户信息


##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_getCurrency","params":["Test", "validated"],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
	id": 1,
	"jsonrpc": "2.0",
	"result":{
		"LedgerEntryType": "CurrencyRoot",
		"Hash": "0000000000000000000000000000000000000000000000000000000000000000",
		"Flags": 196608,
		"Account": "jHb9CJAWyB4jr91VRWn96DkukG4bwdtyTh",
		"Sequence": 5,
		"Name": "Test Coin",
		"Decimals": 8,
		"TotalSupply":{
			"value": "10000000000000000",
			"currency": "Test",
			"issuer": "jjjjjjjjjjjjjjjjjjjjjhoLvTp"
		}
	}
}
```

***

#### <a name="jt_blockNumber"></a>jt_blockNumber 区块编号

返回最新区块的编号

##### Parameters 参数
无

##### Returns 返回值

`QUANTITY` - 客户端运行的当前区块编号.

##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_blockNumber","params":[],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id":1,
  "jsonrpc": "2.0",
  "result": 112948
}
```

***

#### <a name="jt_getBalance"></a>jt_getBalance 获取余额

返回给定地址的帐户余额

##### Parameters 参数

1. `DATA|ADDRESS|NICKNAME` - 所要查询余额的地址或昵称
2. `STRING|SYMBOL` - 可省略，所要查询的代币符号
3. `STRING|ISSUER` - 可省略，所要查询的代币的发行地址
4. `QUANTITY|TAG` - 可省略，详见 [默认区块参数](#the-default-block-parameter)。但如果参数3. `STRING|ISSUER`存在，则不可省略。

```js
params: [
   "j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E",
   "SWT",
   "jjjjjjjjjjjjjjjjjjjjjhoLvTp",
   "validated"
]
```

##### Returns 返回值

`OBJECT` - 当前余额和货币列表


##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_getBalance","params":["j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E", "validated"],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id":1,
  "jsonrpc":"2.0",
  "result":
{
	"account":"j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E",
	"balance":"82002267",
	"coins":[
		{
			"account":"jGa9J9TkqtBcUoHe2zqhVFFbgUVED6o9or",
			"balance":"0.02",
			"currency":"CNY",
			"limit":"10000000000",
			"limit_peer":"0",
			"no_skywell":true,
			"quality_in":0,
			"quality_out":0
		}
	],
  "ledger_hash":"6ACD74B8C7E0E9E9DE001BD98DCCA45F26CC47BE455C681CB32440BD1BF1991D",
  "ledger_index":10449036,
  "validated":true
  }
}
```
***

#### <a name="jt_getBlockByHash"></a>jt_getBlockByHash 根据区块哈希获取区块信息
返回哈希值所对应的区块信息


##### Parameters 参数

1. `DATA`, 32 Bytes - 区块哈希
2. `Boolean` - 如果参数为true`，则返回整个交易对象，如果参数为`false`则只返回交易哈希。

```js
params: [
   "4F8040D0EF9A2360DFE5E715D3991B75340DA937F5ABA00C7686B76B1F84E26E",
   true
]
```

##### Returns 返回值

`Object` - 一个区块对象，当区块不存在时则返回`null`:


##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_getBlockByHash","params":["4F8040D0EF9A2360DFE5E715D3991B75340DA937F5ABA00C7686B76B1F84E26E", false],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": {
    "ledger": {
      "accepted": true,
      "account_hash": "63A773D95DA86938313CEB400ADC90A6AED4C087985755E1F3596041A5226258",
      "close_time": 587650500,
      "close_time_human": "2018-Aug-15 12:15:00",
      "close_time_resolution": 10,
      "closed": true,
      "hash": "4F8040D0EF9A2360DFE5E715D3991B75340DA937F5ABA00C7686B76B1F84E26E",
      "ledger_hash": "4F8040D0EF9A2360DFE5E715D3991B75340DA937F5ABA00C7686B76B1F84E26E",
      "ledger_index": "113199",
      "parent_hash": "144C61BA96372BA427DE2C1244BD8D8F6E18810E403999599F0AC9E111E8D220",
      "seqNum": "113199",
      "totalCoins": "600000000000000000",
      "total_coins": "600000000000000000",
      "transaction_hash": "0000000000000000000000000000000000000000000000000000000000000000",
      "transactions": [
		  {
		    "Account": "jHb9CJAWyB4jr91VRWn96DkukG4bwdtyTh",
		    "Amount": "1",
		    "Destination": "j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E",
		    "Fee": "12",
		    "Flags": 2147483648,
		    "Sequence": 362,
		    "SigningPubKey": "0330E7FC9D56BB25D6893BA3F317AE5BCF33B3291BD63DB32654A313222F7FD020",
		    "TransactionType": "Payment",
		    "TxnSignature": "3045022100EAAE8B2E451D784CEE5406BBFE4FDA286152AC3395F672AF09689D2F85C4510D02202EF038B5DF3088A2AC097EF1617103BDDF2513FFA11D8E5E868C6465BDDADBCC",
		    "date": 587199710,
		    "hash": "0019A03D4D5CAC27A2B25F3E2BEBBE2B0FE68C758128481E7D50FFD2D12C6F55",
		    "inLedger": 68120,
		    "ledger_hash": "3B98F9DB9BA4A91A140C5ACC8E6FAA01746408938E89F7D1963AEB257228DBBA",
		    "ledger_index": 68120,
		    "validated": true
		  }
      ]
    },
    "ledger_hash": "4F8040D0EF9A2360DFE5E715D3991B75340DA937F5ABA00C7686B76B1F84E26E",
    "ledger_index": 113199,
    "validated": true
  }
}
```

***

#### <a name="jt_getBlockByNumber"></a>jt_getBlockByNumber 根据区块编号获取区块信息

返回区块编号所对应的区块信息

##### Parameters 参数

1. `QUANTITY|TAG` - 区块编号，或者如在 [默认区块参数](#the-default-block-parameter)里的一样.
2. `Boolean` - 如果参数为true`，则返回整个交易对象，如果参数为`false`则只返回交易哈希。

```js
params: [
   "113199",
   true
]
```

##### Returns 返回值

详见 [jt_getBlockByHash](#jt_getBlockByHash)

##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_getBlockByNumber","params":["113199", false],"id":1}' http://localhost:7545/v1/jsonrpc
```

结果详见 [jt_getBlockByHash](#jt_getBlockByHash)

***

#### <a name="jt_getTransactionCount"></a>jt_getTransactionCount 获取交易数

返回某个地址*sent*（发起）的交易数


##### Parameters 参数

1. `DATA` - 地址.
2. `QUANTITY|TAG` - 可省略, 详见 [默认区块参数](#the-default-block-parameter)

```js
params: [
   'j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E',
   '113199' // the block number 区块编号
]
```

##### Returns 返回值

`QUANTITY` - 该地址发起的交易数.


##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_getTransactionCount","params":["j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E", "113199"],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
	"id":1,
	"jsonrpc":"2.0","
	result":1
}
```

***

#### <a name="jt_getBlockTransactionCountByHash"></a>jt_getBlockTransactionCountByHash 根据区块哈希获取交易数

返回给定哈希值所对应的区块的交易数


##### Parameters 参数

1. `DATA` - 区块哈希

```js
params: [
   '4F8040D0EF9A2360DFE5E715D3991B75340DA937F5ABA00C7686B76B1F84E26E'
]
```

##### Returns 返回值

`QUANTITY` - 这个区块的交易数.


##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_getBlockTransactionCountByHash","params":["4F8040D0EF9A2360DFE5E715D3991B75340DA937F5ABA00C7686B76B1F84E26E"],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
	"id":1,
	"jsonrpc":"2.0",
	"result":2
}
```

***

#### <a name="jt_getBlockTransactionCountByNumber"></a>jt_getBlockTransactionCountByNumber 根据区块编号获取交易数
> > 
返回给定编号所对应的区块的交易数


##### Parameters 参数

1. `QUANTITY|TAG` - 区块编号

```js
params: [
   '0xe8', // 232
]
```

##### Returns 返回值

`QUANTITY` - 这个区块的交易数.

##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_getBlockTransactionCountByNumber","params":["113199"],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id":1,
  "jsonrpc": "2.0",
  "result":0
}
```


***

#### <a name="jt_getTransactionByIndex"></a>jt_getTransactionByIndex 根据交易索引获取交易信息

返回交易哈希请求的交易信息


##### Parameters 参数

1. `DATA` - 所要查询交易的地址或昵称
2. `QUANTITY` - 交易索引.

```js
params: [
        "j43x4vLAy6hW6AE3r9QqFqudmH2ajBzYm9",
        1
    ]
```

##### Returns 返回值

`Object` - 返回一个交易对象，当交易不存在时返回`null`

##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_getTransactionByIndex","params": ["j43x4vLAy6hW6AE3r9QqFqudmH2ajBzYm9", 1],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
        "TransactionType": "Payment",
        "Flags": 2147483648,
        "Account": "j43x4vLAy6hW6AE3r9QqFqudmH2ajBzYm9",
        "Sequence": 1,
        "Fee": "10",
        "SigningPubKey": "02064D6800EA3FB2DE01804F4D7257088EEEC355C516548EC8C029EA9C6FC98B92",
        "TxnSignature": "30450221008D4B714A9E3BB143A7CB0E3D0EFC9D5ECBFF96BD4D541AC7270D87767BCF834C02200978799D68C8445837EEB586895C058589F3B50921FEF751E5074AB00643F2CB",
        "Memos": [
            {
                "Memo": {
                    "MemoType": "",
                    "MemoData": "4141414141414141",
                    "MemoFormat": ""
                }
            }
        ],
        "hash": "63B2FD8F40420DE5BE92E60A04961047CBAB27668F518FC4ADBA95406AE432CC",
        "Destination": "jLTnL6yUXwuhR1uL3FLTMwG1r4PxZaUECM",
        "Amount": "1",
        "date": 657620535,
        "inLedger": 1116,
        "ledger_index": 1116,
        "meta": {
            "AffectedNodes": [
                {
                    "ModifiedNode": {
                        "FinalFields": {
                            "Hash": "0000000000000000000000000000000000000000000000000000000000000000",
                            "Account": "jhCVwTcg5aYWMMdfDmwqYxBr5NMA1PDfyg",
                            "Sequence": 0,
                            "Balance": "20370"
                        },
                        "LedgerEntryType": "AccountRoot",
                        "PreviousFields": {
                            "Hash": "0000000000000000000000000000000000000000000000000000000000000000",
                            "Account": "jhCVwTcg5aYWMMdfDmwqYxBr5NMA1PDfyg",
                            "Sequence": 0,
                            "Balance": "20360"
                        }
                    }
                },
                {
                    "ModifiedNode": {
                        "FinalFields": {
                            "Hash": "0000000000000000000000000000000000000000000000000000000000000000",
                            "Account": "j43x4vLAy6hW6AE3r9QqFqudmH2ajBzYm9",
                            "Sequence": 1,
                            "Balance": "100001000011"
                        },
                        "LedgerEntryType": "AccountRoot",
                        "PreviousFields": {
                            "Hash": "0000000000000000000000000000000000000000000000000000000000000000",
                            "Account": "j43x4vLAy6hW6AE3r9QqFqudmH2ajBzYm9",
                            "Sequence": 0,
                            "Balance": "100001000022"
                        }
                    }
                },
                {
                    "CreatedNode": {
                        "LedgerEntryType": "AccountRoot",
                        "NewFields": {
                            "Hash": "0000000000000000000000000000000000000000000000000000000000000000",
                            "Account": "jLTnL6yUXwuhR1uL3FLTMwG1r4PxZaUECM",
                            "Sequence": 0,
                            "Balance": "1"
                        }
                    }
                }
            ],
            "TransactionIndex": 0,
            "TransactionResult": "tesSUCCESS"
        }
    }
}
```

***

#### <a name="jt_getTransactionByHash"></a>jt_getTransactionByHash 根据区块哈希获取交易信息

返回交易哈希请求的交易信息


##### Parameters 参数

1. `DATA`, 32 Bytes - 交易哈希

```js
params: [
   "0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238"
]
```

##### Returns 返回值

`Object` - 返回一个交易对象，当交易不存在时返回`null`

##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_getTransactionByHash","params":["0019A03D4D5CAC27A2B25F3E2BEBBE2B0FE68C758128481E7D50FFD2D12C6F55"],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": {
    "Account": "jHb9CJAWyB4jr91VRWn96DkukG4bwdtyTh",
    "Amount": "1",
    "Destination": "j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E",
    "Fee": "12",
    "Flags": 2147483648,
    "Sequence": 362,
    "SigningPubKey": "0330E7FC9D56BB25D6893BA3F317AE5BCF33B3291BD63DB32654A313222F7FD020",
    "TransactionType": "Payment",
    "TxnSignature": "3045022100EAAE8B2E451D784CEE5406BBFE4FDA286152AC3395F672AF09689D2F85C4510D02202EF038B5DF3088A2AC097EF1617103BDDF2513FFA11D8E5E868C6465BDDADBCC",
    "date": 587199710,
    "hash": "0019A03D4D5CAC27A2B25F3E2BEBBE2B0FE68C758128481E7D50FFD2D12C6F55",
    "inLedger": 68120,
    "ledger_hash": "3B98F9DB9BA4A91A140C5ACC8E6FAA01746408938E89F7D1963AEB257228DBBA",
    "ledger_index": 68120,
    "validated": true
  }
}
```

***

#### <a name="jt_getTransactionByBlockHashAndIndex"></a>jt_getTransactionByBlockHashAndIndex 根据区块哈希和索引获取交易信息

返回区块哈希和交易索引所对应的交易信息


##### Parameters 参数

1. `DATA`, 32 Bytes - 区块哈希.
2. `QUANTITY` - 交易索引.

```js
params: [
   "3B98F9DB9BA4A91A140C5ACC8E6FAA01746408938E89F7D1963AEB257228DBBA",
   "0"
]
```

##### Returns 返回值

详见 [jt_getTransactionByHash](#jt_getTransactionByHash)

##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_getTransactionByBlockHashAndIndex","params":["3B98F9DB9BA4A91A140C5ACC8E6FAA01746408938E89F7D1963AEB257228DBBA", "0"],"id":1}' http://localhost:7545/v1/jsonrpc
```

结果详见 [jt_getTransactionByHash](#jt_getTransactionByHash)

***

#### <a name="jt_getTransactionByBlockNumberAndIndex"></a>jt_getTransactionByBlockNumberAndIndex 根据区块编号和索引获取交易信息

返回区块编号和交易索引所对应的交易信息.


##### Parameters 参数

1. `QUANTITY|TAG` - 区块编号，或者如在 [默认区块参数](#the-default-block-parameter)里的一样.
2. `QUANTITY` - 交易索引.

```js
params: [
   "68120",
   "0"
]
```

##### Returns 返回值

详见 [jt_getTransactionByHash](#jt_getTransactionByHash)

##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_getTransactionByBlockNumberAndIndex","params":["68120", "0"],"id":1}' http://localhost:7545/v1/jsonrpc
```

结果详见 [jt_getTransactionByHash](#jt_getTransactionByHash)

***

#### <a name="jt_getTransactionReceipt"></a>jt_getTransactionReceipt 获取交易收据

返回交易哈希所对应的交易收据.

**注意** 无法获得正在进行中的交易的收据.


##### Parameters 参数

1. `DATA`, 32 Bytes - 交易哈希

```js
params: [
   "0019A03D4D5CAC27A2B25F3E2BEBBE2B0FE68C758128481E7D50FFD2D12C6F55"
]
```

##### Returns 返回值

`Object` - 返回一个交易收据对象，当收据不存在时返回`null`


##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_getTransactionReceipt","params":["0019A03D4D5CAC27A2B25F3E2BEBBE2B0FE68C758128481E7D50FFD2D12C6F55"],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": {
    "AffectedNodes": [
      {
        "ModifiedNode": {
          "FinalFields": {
            "Account": "jHb9CJAWyB4jr91VRWn96DkukG4bwdtyTh",
            "Balance": "244499999099995309",
            "Flags": 0,
            "OwnerCount": 0,
            "Sequence": 363
          },
          "LedgerEntryType": "AccountRoot",
          "LedgerIndex": "2B6AC232AA4C4BE41BF49D2459FA4A0347E1B543A4C92FCEE0821C0201E2E9A8",
          "PreviousFields": {
            "Balance": "244499999099995322",
            "Sequence": 362
          },
          "PreviousTxnID": "79EA2CCE7B64AADCC02CB252AE3E2E375BBEEB11A61A16B2634C4CDE54EA74CE",
          "PreviousTxnLgrSeq": 68120
        }
      },
      {
        "ModifiedNode": {
          "FinalFields": {
            "Account": "j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E",
            "Balance": "200000346",
            "Flags": 0,
            "OwnerCount": 0,
            "Sequence": 1
          },
          "LedgerEntryType": "AccountRoot",
          "LedgerIndex": "BA84D071F8AB10AA7FBA28E04EF1E75A2D36362B85BFC494FCF257C5960C8A09",
          "PreviousFields": {
            "Balance": "200000345"
          },
          "PreviousTxnID": "79EA2CCE7B64AADCC02CB252AE3E2E375BBEEB11A61A16B2634C4CDE54EA74CE",
          "PreviousTxnLgrSeq": 68120
        }
      },
      {
        "ModifiedNode": {
          "FinalFields": {
            "Account": "jBbRz4Erf7j4oBboXcChKWVgX5HhymygLT",
            "Balance": "4332",
            "Flags": 0,
            "OwnerCount": 0,
            "Sequence": 362
          },
          "LedgerEntryType": "AccountRoot",
          "LedgerIndex": "F88E3CB9279ED427BB4CF37D13840A0728489CC273AE92A5C05D5390B1FF5F2A",
          "PreviousFields": {
            "Balance": "4320",
            "Sequence": 361
          },
          "PreviousTxnID": "79EA2CCE7B64AADCC02CB252AE3E2E375BBEEB11A61A16B2634C4CDE54EA74CE",
          "PreviousTxnLgrSeq": 68120
        }
      }
    ],
    "TransactionIndex": 249,
    "TransactionResult": "tesSUCCESS",
    "hash": "0019A03D4D5CAC27A2B25F3E2BEBBE2B0FE68C758128481E7D50FFD2D12C6F55"
  }
}
```
***

#### <a name="jt_sign"></a>jt_sign 签名

通过给消息添加前缀，使得计算出的签名可以被识别成Skywell特定签名.

##### Parameters 参数
账户，信息

1. `ARRAY`
    * `OBJECT` - 交易对象
      - `from(address)`: `ADDRESS` - 交易发起一方的地址
      - `secret`: `STRING` - (可选) 注意：此时secret将在网络上明文传输，存在安全隐患
      - `message`: `STRING` - 十六进制表示的字符串   

##### Returns 返回值

`ARRAY`
  * `DATA`: 签名

##### Example 例子

```js
{
    "jsonrpc": "2.0",
    "method": "jt_sign",
    "params": [
        {
            "from": "jNA76Qd59NroA4F4Lkzj3a9xcQJ2e5JRzT",
            "secret": "saaT8MmD356s83EtbugoGL4mwu21F",
            "message": "0xdeadbeaf"
        }
    ],
    "id": 1
}
```
或者

```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_sign","params":[{"from":"root","message":"0xdeadbeaf"}],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": ["0x30450221008D119BA6ABB97D5A541D0BD5649AA0DC35E00C19E5C381A15611CD38E933B18902201E76D713F7966A1F1BAC6EFB87D0953F8697EB6DFE485F434F34D959ACD74FED"]
}
```

***

#### <a name="jt_sendTransaction"></a>jt_sendTransaction 发起交易

创建一个新交易，签名，并提交交易.

##### Parameters 参数

1. `ARRAY`
    * `OBJECT` - 交易对象
        - `from`: `ADDRESS` - 交易发起一方的地址
        - `to`: `ADDRESS` - (当创建新交易时可选) 交易所指向的地址
        - `fee`: `STRING`  - (可选，默认12) 执行交易所需提供的交易费用
        - `secret`: `STRING` - (可选) 注意：此时secret将在网络上明文传输，存在安全隐患
        - `value`: `STRING`  - 整数交易金额, 有如下三种格式   
          1). "100" 等同第二种格式   
          2). "100/SWT"   
          3). "100/CNY/jGr9kAJ1grFwK4FtQmYMm5MRnLzm93CV9C"   
        - `memo`: `ARRAY`   
        - `sequence`: `QUANTITY` - 可省略，发送交易的序列号
  ```js
  [
			{
				“type”:`STRING`,
				“format”:`STRING`,
				“data”:`STRING`
			}
		]
	```
	举例如下
	
	```js
	“memos”:[“大家好”]
	```
	
	```js
	“memos”:[
			{
				“type”:”ok”,
				“format”:”utf8”,
				“data”:”6F6BE5A4A7E5AEB6E5A5BD”
			}
		]
	```

```js
params: [
	{
		"from":"jHb9CJAWyB4jr91VRWn96DkukG4bwdtyTh",
		"secret": "...",
		"to":"j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E",
		"value":"1"
		"fee": "10",
		"sequence": 370,
	}
]
```
或者

```js
params: [
	{
		"from":"jHb9CJAWyB4jr91VRWn96DkukG4bwdtyTh",
		"to":"j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E",
		"value":"12/CNY/jGr9kAJ1grFwK4FtQmYMm5MRnLzm93CV9C"
	}
]
```

##### Returns 返回值

`ARRAY`
  * `DATA`, 32 Bytes - 返回交易哈希，当交易不存在时返回0哈希.

使用 [jt_getTransactionReceipt](#jt_getTransactionReceipt) 来获取交易收据

##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_sendTransaction","params":[{"from":"jHb9CJAWyB4jr91VRWn96DkukG4bwdtyTh","to":"j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E","value":"1"}],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": [
    "637FE35E7ECEDA862A1C51596945F69444C169796197CC174F449C176116395D"
  ]
}
```

***

#### <a name="jt_signTransaction"></a>jt_signTransaction 签名交易

创建并签署一个交易

##### Parameters 参数

1. `ARRAY`
    * `OBJECT` - 交易对象
      - `from`: `ADDRESS` - 交易发起一方的地址
      - `to`: `ADDRESS` - (当创建新交易时可选) 交易所指向的地址。
      - `fee`: `STRING`  - (可选，默认12) 执行交易所需提供的交易费用.
      - `secret`: `STRING` - (可选) 注意：此时secret将在网络上明文传输，存在安全隐患 
      - `value`: `STRING`  - 整数交易金额, 有如下三种格式   
         1). "100" 等同第二种格式   
         2). "100/SWT"   
         3). "100/CNY/jGr9kAJ1grFwK4FtQmYMm5MRnLzm93CV9C"   
      - `memo`: `ARRAY`   
      - `sequence`: `QUANTITY` - 可省略，发送交易的序列号
  
  ```js
  [
			{
				“type”:`STRING`,
				“format”:`STRING`,
				“data”:`STRING`
			}
		]
	```
	举例如下
	
	```js
	“memos”:[“大家好”]
	```
	
	```js
	“memos”:[
			{
				“type”:”ok”,
				“format”:”utf8”,
				“data”:”6F6BE5A4A7E5AEB6E5A5BD”
			}
		]
	```

        ```js
params: [
	{
		"from":"jHb9CJAWyB4jr91VRWn96DkukG4bwdtyTh",
		"secret": "...",
		"to":"j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E",
		"value":"1"
		"fee": "10",
		"sequence": 370,
	}
]
```
或者   

```js
params: [
	{
		"from":"jHb9CJAWyB4jr91VRWn96DkukG4bwdtyTh",
		"to":"j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E",
		"value":"12/CNY/jGr9kAJ1grFwK4FtQmYMm5MRnLzm93CV9C"
	}
]
```

##### Returns 返回值

`ARRAY`
  * `DATA` - 十六进制的签名交易.

##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_signTransaction","params":[{"from":"jHb9CJAWyB4jr91VRWn96DkukG4bwdtyTh","to":"j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E","value":"1"}],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": [
    "120000228000000024000003FB61400000000000000168400000000000000C73210330E7FC9D56BB25D6893BA3F317AE5BCF33B3291BD63DB32654A313222F7FD0207446304402207268AD2FC68CD6AB8157F5BD0B0884F37DFF18D01E5414D6A277E33D4328D2BD02205502FDFFF00B7F1F9D7EB75329F65B50E619B6E1F9D24BE0D65F862419398A178114B5F762798A53D543A014CAF8B297CFF8F2F937E883145D2221763934C9380F43168B760199AC8C4DC074"
  ]
}
```

***

#### <a name="jt_sendRawTransaction"></a>jt_sendRawTransaction 发起原始交易

提交十六进制格式的原始交易

##### Parameters 参数

1. `ARRAY`
     * `DATA`, 签署后的交易数据.

```js
params: ["120000228000000024000003FB61400000000000000168400000000000000C73210330E7FC9D56BB25D6893BA3F317AE5BCF33B3291BD63DB32654A313222F7FD0207446304402207268AD2FC68CD6AB8157F5BD0B0884F37DFF18D01E5414D6A277E33D4328D2BD02205502FDFFF00B7F1F9D7EB75329F65B50E619B6E1F9D24BE0D65F862419398A178114B5F762798A53D543A014CAF8B297CFF8F2F937E883145D2221763934C9380F43168B760199AC8C4DC074"]
```

##### Returns 返回值

`DATA` - 返回交易哈希，当交易不存在时返回0哈希.

在交易生效后，使用 [jt_getTransactionReceipt](#jt_gettransactionreceipt) 来获取交易收据

##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_sendRawTransaction","params":["120000228000000024000003FB61400000000000000168400000000000000C73210330E7FC9D56BB25D6893BA3F317AE5BCF33B3291BD63DB32654A313222F7FD0207446304402207268AD2FC68CD6AB8157F5BD0B0884F37DFF18D01E5414D6A277E33D4328D2BD02205502FDFFF00B7F1F9D7EB75329F65B50E619B6E1F9D24BE0D65F862419398A178114B5F762798A53D543A014CAF8B297CFF8F2F937E883145D2221763934C9380F43168B760199AC8C4DC074"],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": [
    "15392C8703C7141F3604C6DF251E5FB361FA3DF7B835843EF007EA51508FF77D"
  ]
}
```

***

#### <a name="jt_subscribe"></a>jt_subscribe 订阅最新的区块或交易信息

订阅最新的区块或交易信息

##### Parameters 参数

1. `STRING` - 订阅内容，可为block, tx, token及account四者之一
2. `STRING` - 订阅参数，可选，当前为兼容以前，只有新的token及account有参数

##### Returns 返回值

`OBJECT`: 最新的信息通过websocket推送过来

##### Example 例子

```js
// Request 请求
wscat --connect ws://localhost:7545/v1/subscribe
> {"id":0,"method":"jt_subscribe","params":["block"]}
或
> {"id":0,"method":"jt_subscribe","params":["tx"]}
> {"id":0,"method":"jt_subscribe","params":["account", "jHb9CJAWyB4jr91VRWn96DkukG4bwdtyTh"]}
> {"id":0,"method":"jt_subscribe","params":["token", "TEST"]}

// Result 结果
< {"id":0,"jsonrpc":"2.0","result":{"ledger":{"accepted":true,"account_hash":"397EC2727C864636DC51D4C594983605B2334FB0F9DE30851FE94467D4410EC4","close_time":610775050,"close_time_human":"2019-May-10 03:44:10","close_time_resolution":10,"closed":true,"hash":"89E9FBB0C2D0930FA1B70138EDDDA094B850542FE553A6C649B6A57470757221","ledger_hash":"89E9FBB0C2D0930FA1B70138EDDDA094B850542FE553A6C649B6A57470757221","ledger_index":"12761526","parent_hash":"31200D4524067AECB8AEEF1D8F5793890FDAAACB2B6DBE3B983D37CE42B7B461","seqNum":"12761526","totalCoins":"599999999999460713","total_coins":"599999999999460713","transaction_hash":"A54BC89F0670726B7D5665F3F6A5D010EBA01FB68D04BDEE22CAB029A97BDBDB","transactions":["080EF134D42A8FE2449D52E3E1766EDDD696E4EB4678E5D69126371B1497FABB","1EF11FFAA65534EC4EA7640890ECEEBE35CD0F19AF061BC54A63821753F2B47C","2D2983AFB410E1CBB819CAC3C96928FD925005394D3B33863F49FBDDA471F8A6","33C6D09A6D24E8A2591EF9D074EBD8B86F3935406579D8C1ADF6D098DAED2D9A","667C7FA2D3A8DAE22054CF28C1A72C5CAAFC952F0DF4A71E72F7EF5C8F639BC9","EF396C45D7C71832D4EC9EB9317BB7578210D24BC38FAB8EC5C8442C315C3454"]},"ledger_hash":"89E9FBB0C2D0930FA1B70138EDDDA094B850542FE553A6C649B6A57470757221","ledger_index":12761526,"validated":true}}

< {"id":0,"jsonrpc":"2.0","result":{"ledger":{"accepted":true,"account_hash":"C88FD29227E084FC2D3513300CF8666EA81FEB81464F82C3FD9F4C103C1E832A","close_time":610775060,"close_time_human":"2019-May-10 03:44:20","close_time_resolution":10,"closed":true,"hash":"629BB7D4CDA5A5C2F385B2A66698410B1B1F4D1C41A1B8710CF3ADB64A87650E","ledger_hash":"629BB7D4CDA5A5C2F385B2A66698410B1B1F4D1C41A1B8710CF3ADB64A87650E","ledger_index":"12761527","parent_hash":"89E9FBB0C2D0930FA1B70138EDDDA094B850542FE553A6C649B6A57470757221","seqNum":"12761527","totalCoins":"599999999999460713","total_coins":"599999999999460713","transaction_hash":"7884EF3E9A96E098CC651A6EA95096FACA9FF38B9825D5C787CC51EDFEF077B0","transactions":["515B9DF8927DC3D7FC1D97FDAC07A928E8C50D4B977A3C570640F51415ADE29F","C38AEC230B27577F5F001CEBB037347E1C1460681E59E491FD0C3B50C9DC6658","DFB620FE9A4BDAB63D47AA9F48383709CB2F582E94A002B6C69EA6E4E8B48A75"]},"ledger_hash":"629BB7D4CDA5A5C2F385B2A66698410B1B1F4D1C41A1B8710CF3ADB64A87650E","ledger_index":12761527,"validated":true}}

```

***

#### <a name="jt_unsubscribe"></a>jt_unsubscribe 取消订阅最新的区块或交易信息

取消订阅最新的区块或交易信息

##### Parameters 参数

1. `STRING` - 订阅内容，可为block, tx, token及account四者之一
2. `STRING` - 订阅参数，可选，当前为兼容以前，只有新的token及account有参数

##### Returns 返回值

`STRING`: 取消订阅成功的信息

##### Example 例子

```js
// Request 请求
wscat --connect ws://localhost:7545/v1/subscribe
> {"id":1,"method":"jt_unsubscribe","params":["block", 0]}

// Result 结果
< {"id":1,"jsonrpc":"2.0","result":"block unsubscribed"}

```

***

#### <a name="jt_listSubscribe"></a>jt_listSubscribe 列出当前订阅列表

列出当前订阅列表

##### Parameters 参数

1. `STRING` - 订阅内容列表，无则为所有的订阅内容，列表内容可为block, tx, token及account

##### Returns 返回值

`ARRAY`: 返回订阅列表及参数信息

##### Example 例子

```js
// Request 请求
wscat --connect ws://localhost:7545/v1/subscribe
> {"id":1,"method":"jt_listSubscribe","params":[]}
> {"id":1,"method":"jt_listSubscribe","params":["token", "account"]}

// Result 结果
< {"id":1,"jsonrpc":"2.0","result":["block", "tx", "token TEST,ABC", "account jHb9CJAWyB4jr91VRWn96DkukG4bwdtyTh"]}

```

## <a name="json-rpc-api-reference"></a>JSON REST API Reference JSON格式的API引用

POST or GET, /v1/jsonrpc/[JSON-RPC methods](#json-rpc-methods)?params=xxxx

比如
```js
curl -g http://localhost:7544/v1/jsonrpc/jt_getBalance?params=[“jHb9CJAWyB4jr91VRWn96DkukG4bwdtyTh“,”validated”]

或者

curl -X POST --data '{"params":["jHb9CJAWyB4jr91VRWn96DkukG4bwdtyTh","validated"]}' http://localhost:7544/v1/jsonrpc/jt_getBalance

{
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
        "account": "jHb9CJAWyB4jr91VRWn96DkukG4bwdtyTh",
        "balance": "244499999099986768",
        "coins": [],
        "ledger_hash": "443AADF864838F4F1C62C93F9BCA5721F987851CE1D4DB19F9CF28CB226AFE33",
        "ledger_index": 113996,
        "validated": true
    }
}
```


## <a name="the-default-block-parameter"></a> 默认区块参数

以下方法有额外的默认区块参数

- [jt_getAccount](#jt_getAccount)
- [jt_getCurrency](#jt_getCurrency)
- [jt_getBalance](#jt_getBalance)
- [jt_getTransactionCount](#jt_getTransactionCount)
- [jt_getBlockByNumber](#jt_getBlockByNumber)
- [jt_getTransactionByBlockNumberAndIndex](#jt_getTransactionByBlockNumberAndIndex)

当请求链的状态时，最后一个默认区块参数决定区块的高度.

以下可能是默认区块参数:

- `Block Number String` - 区块编号，整数
- `Block Hash String` - 区块哈希，字符串
- `String "current"` - 表示当前正在生成的区块
- `String "validated"` - 最新生效的区块
- `String "earliest"` - 表示当前最早的区块，一般指创世区块（block 0)
- `String "latest"` - 同"validated"
- `String "pending"` - 同"current"