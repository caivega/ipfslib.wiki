- [JSON RPC API](#json-rpc-api)
  - [JSON-RPC methods](#json-rpc-methods)
    * [jt_createWallet](#jt_createWallet)
    * [jt_createAccount](#jt_createAccount)
    * [jt_getAccount](#jt_getAccount)
    * [jt_syncing](#jt_syncing)
    * [jt_blockNumber](#jt_blockNumber)
    * [jt_getBalance](#jt_getBalance)
    * [jt_getTransactionCount](#jt_getTransactionCount)
    * [jt_getBlockTransactionCountByHash](#jt_getBlockTransactionCountByhash)
    * [jt_getBlockTransactionCountByNumber](#jt_getBlockTransactionCountByNumber)
    * [jt_getBlockByHash](#jt_getBlockByHash)
    * [jt_getBlockByNumber](#jt_getBlockByNumber)
    * [jt_getTransactionByHash](#jt_getTransactionByHash)
    * [jt_getTransactionByBlockHashAndIndex](#jt_getTransactionByBlockHashAndIndex)
    * [jt_getTransactionByBlockNumberAndIndex](#jt_getTransactionByBlockNumberAndIndex)
    * [jt_getTransactionReceipt](#jt_getTransactionReceipt)
    * [jt_accounts](#jt_accounts)
    * [jt_sign](#jt_sign)
    * [jt_sendTransaction](#jt_sendTransaction)
    * [jt_signTransaction](#jt_signTransaction)
    * [jt_sendRawTransaction](#jt_sendRawTransaction)
    * [jt_account](#jt_account)
    * [jt_issueToken](#jt_issueToken)
    * [jt_createToken](#jt_createToken)
    * [jt_removeToken](#jt_removeToken)
    * [jt_transferToken](#jt_transferToken)
    * [jt_ownerOf](#jt_ownerOf)
    * [jt_tokensOf](#jt_tokensOf)
    * [jt_getTransactionWithDataByHash](#jt_getTransactionWithDataByHash)
    * [jt_getTransactionWithDataByBlockHashAndIndex](#jt_getTransactionWithDataByBlockHashAndIndex)
    * [jt_getTransactionWithDataByBlockNumberAndIndex](#jt_getTransactionWithDataByBlockNumberAndIndex)
    * [jt_getTokenByHash](#jt_getTokenByHash)
    * [jt_getTokenByIndex](#jt_getTokenByIndex)
    * [jt_getTokenCount](#jt_getTokenCount)
    * [jt_getTokenInfoByHash](#jt_getTokenInfoByHash)
    * [jt_createData](#jt_createData)
    * [jt_removeData](#jt_removeData)
    * [jt_uploadData](#jt_uploadData)
    * [jt_downloadData](#jt_downloadData)
    * [jt_clearData](#jt_clearData)    
    * [jt_encryptData](#jt_encryptData)
    * [jt_decryptData](#jt_decryptData)
    * [jt_uploadFile](#jt_uploadFile)
    * [jt_downloadFile](#jt_downloadFile)
    * [jt_clearFile](#jt_clearFile)   
    * [jt_encryptFile](#jt_encryptFile)
    * [jt_decryptFile](#jt_decryptFile)	
    * [jt_subscribe](#jt_subscribe)
    * [jt_unsubscribe](#jt_unsubscribe)
  - [JSON RPC API Reference](#json-rpc-api-reference) 
  - [默认区块参数](#default-block-parameter)
  - [Token属性数据类型示例](#token_item_type_example)

## <a name="json-rpc-api"><a name="json-rpc-methods"></a>JSON RPC API Reference

#### <a name="jt_createWallet"></a>jt_createWallet 随机创建一个帐户并返回（因私钥会在网络上明文传输，建议仅测试环境或本机使用）

返回随机创建帐户的地址及私钥

##### Parameters 参数

元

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
  "id":1,
  "jsonrpc":"2.0",
  "result":[
    {
      address": "jEKQpmjkgEmpHtr3J9GoTtYYaWdNcV1VRn",
      "secret": "shL9cid25m1mbqssNa31n7S1dTk1P"
    }
  ],
  "status":"success"
}
```

***

#### <a name="jt_createAccount"></a>jt_createAccount 在服务器端创建一个帐户

返回给定地址的帐户地址，昵称及帐户类型

##### Parameters 参数

1. `STRING` - 所要创建的帐户的昵称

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
  ],
  "status":"success"
}
```

***

#### <a name="jt_getAccount"></a>jt_getAccount 获取帐户信息

返回给定地址的帐户信息

##### Parameters 参数

1. `DATA` - 所要查询余额的地址或昵称
2. `QUANTITY|TAG` - 区块编号, 区块哈希, 或者是字符串 `"validated"`, `"current"`, `"closed"`中的一个, 详见 [default block parameter](#the-default-block-parameter)

```js
params: [
   "j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E"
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
},
  "status":"success"
}
```

***

#### <a name="jt_syncing"></a>jt_syncing 同步

返回同步状态数据对象或`false`


##### Parameters 参数
无

##### Returns 返回值

`Object|Boolean`, 一个带有同步状态数据的对象。当未同步时，返回结果为`FALSE`:  
  - `startingBlock`: `QUANTITY` - import指令开始的区块（仅在同步信号到达其顶部时会被重置）  
  - `currentBlock`: `QUANTITY` - 当前区块, 同 jt_blockNumber  
  - `highestBlock`: `QUANTITY` - 预估最高区块

##### Example 举例
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_syncing","params":[],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id":1,
  "jsonrpc":"2.0",
  "result":
    {
      "currentBlock":4599,
      "highestBlock":850088,
      "startingBlock":20
    },
  "status":"success"
}

// Or when not syncing 未同步时的结果
{
  "id":1,
  "jsonrpc": "2.0",
  "result": false,
  "status": "success"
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
  "result": 112948,
  "status": "success"
}
```

***

#### <a name="jt_getBalance"></a>jt_getBalance 获取余额

返回给定地址的帐户余额

##### Parameters 参数

1. `DATA` - 所要查询余额的地址.
2. `QUANTITY|TAG` - 区块编号, 区块哈希, 或者是字符串 `"validated"`, `"current"`, `"closed"`中的一个, 详见 [default block parameter](#the-default-block-parameter)

```js
params: [
   "j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E",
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
  },
  "status":"success"
}
```

***

#### <a name="jt_getTransactionCount"></a>jt_getTransactionCount 获取交易数

返回某个地址*sent*（发起）的交易数


##### Parameters 参数

1. `DATA` - 地址.
2. `QUANTITY|TAG` - 区块编号, 区块哈希, 或者是字符串 `"validated"`, `"current"`, `"closed"`中的一个, 详见 [default block parameter](#the-default-block-parameter)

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
	result":1,
	"status":"success"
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
	"result":2,
	"status":"success"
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
  "result":0,
  "status":"success"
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
  },
  "status": "success"
}
```

***

#### <a name="jt_getBlockByNumber"></a>jt_getBlockByNumber 根据区块编号获取区块信息

返回区块编号所对应的区块信息

##### Parameters 参数

1. `QUANTITY|TAG` - 区块编号，或者是字符串`"earliest"`, `"latest"`, `"pending"`中的一个, 正如在 [default block parameter](#the-default-block-parameter)里的一样.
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
  },
  "status": "success"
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

1. `QUANTITY|TAG` - 区块编号，或者是字符串`"earliest"`, `"latest"`, `"pending"`中的一个, 正如在 [default block parameter](#the-default-block-parameter)里的一样.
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
  },
  "status": "success"
}
```

***

#### <a name="jt_accounts"></a>jt_accounts 账户列表

返回客户端所拥有的地址列表.


##### Parameters 参数
无

##### Returns 返回值

`Array of DATA`, 20 Bytes - 客户端所拥有的所有地址

##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_accounts","params":[],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": [
    "jPtkTgG9o4Jfq6w5G6FaNGgEnVRsSNoUuB",
    "jfRiTK5t9uBcmfYp5B95q5k3oggdwGLcSv",
    "j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E"
  ],
  "status": "success"
}
```

***

#### <a name="jt_sign"></a>jt_sign 签名

通过给消息添加前缀，使得计算出的签名可以被识别成Skywell特定签名.

##### Parameters 参数
账户，信息

1. `DATA` - 地址
2. `DATA`, N Bytes - 要签名的消息

##### Returns 返回值

`DATA`: 签名

##### Example 例子

```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_sign","params":[{"from":"jPdevNK8NeYSkg3TrWZa8eT6BrSp2oteUh","secret":"ssSLJReyitmAELQ3E3zYpZti1YuRe","message":"deadbeaf"}],"id":1}' http://localhost:7545/v1/jsonrpc


// Result 结果
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": [
        "3045022100F08B3ADD238F123DA08835D729F66379678DE9421DFAA38010D5033E4CD31FBE022007AE20FC666E66CBE3415080B4A93E0993AC8F9614F9E7A735EDF655D7A8CA66"
    ],
    "status": "success"
}
```

***

#### <a name="jt_sendTransaction"></a>jt_sendTransaction 发起交易

创建一个新交易，签名，并提交交易.

##### Parameters 参数

1. `OBJECT` - 交易对象
  - `from`: `ADDRESS` - 交易发起一方的地址
  - `to`: `ADDRESS` - (当创建新交易时可选) 交易所指向的地址
  - `fee`: `STRING`  - (可选，默认12) 执行交易所需提供的交易费用
  - `secret`: `STRING` - (可选) 注意：此时secret将在网络上明文传输，存在安全隐患
  - `value`: `STRING`  - 整数交易金额, 有如下三种格式   
  1). "100" 等同第二种格式   
  2). "100/SWT"   
  3). "100/CNY/jGr9kAJ1grFwK4FtQmYMm5MRnLzm93CV9C"   
  - `memo`: `ARRAY`   
  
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
		"to":"j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E",
		"value":"1"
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

`DATA`, 32 Bytes - 返回交易哈希，当交易不存在时返回0哈希.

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
  ],
  "status": "success"
}
```

***

#### <a name="jt_signTransaction"></a>jt_signTransaction 签名交易

创建并签署一个交易

##### Parameters 参数

1. `OBJECT` - 交易对象
  - `from`: `ADDRESS` - 交易发起一方的地址
  - `to`: `ADDRESS` - (当创建新交易时可选) 交易所指向的地址。
  - `fee`: `STRING`  - (可选，默认12) 执行交易所需提供的交易费用.
  - `secret`: `STRING` - (可选) 注意：此时secret将在网络上明文传输，存在安全隐患 
  - `value`: `STRING`  - 整数交易金额, 有如下三种格式   
  1). "100" 等同第二种格式   
  2). "100/SWT"   
  3). "100/CNY/jGr9kAJ1grFwK4FtQmYMm5MRnLzm93CV9C"   
  - `memo`: `ARRAY`   
  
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
		"to":"j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E",
		"value":"1"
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

`DATA` - 十六进制的签名交易.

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
  ],
  "status": "success"
}
```

***

#### <a name="jt_sendRawTransaction"></a>jt_sendRawTransaction 发起原始交易

提交十六进制格式的原始交易

##### Parameters 参数

1. `DATA`, 签署后的交易数据.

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
  ],
  "status": "success"
}
```

***

#### <a name="jt_account"></a>jt_account 查询帐户历史交易

查询帐户历史交易

##### Parameters 参数

1. `STRING` 	- 所要查询余额的地址.
2. `INT` 		- 起始页号，可省略，默认为0
3. `INT` 		- 每页交易数, 可省略，默认为所有
4. `BOOL` 	- 是否最新的交易在前边，可省略，默认为true
5. `STRING`  - 交易方向，可省略，默认为'both',有'in', 'out'可选


```js
params: ["j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E", 0, 2, true, "in"]
```

##### Returns 返回值

`LIST` - 交易列表

##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_account","params":["j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E", 0, 2, true, "in"],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": [
        {
            "amount": "1",
            "date": "2018-09-27T12:49:00+08:00",
            "from_address": "jHb9CJAWyB4jr91VRWn96DkukG4bwdtyTh",
            "hash": "2EBDD99F0030C42127A7EB151F4852CC45F0CBADE7AB3A9B0321845C7EDCA826",
            "to_address": "j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E",
            "type": "Payment"
        },
        {
            "amount": "1000000000000",
            "date": "2018-09-27T12:30:40+08:00",
            "from_address": "jHb9CJAWyB4jr91VRWn96DkukG4bwdtyTh",
            "hash": "6E7751B22E630888C89AFF087D8A0197BA84704F19E7865611A2124C1CE8DE01",
            "to_address": "j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E",
            "type": "Payment"
        }
    ],
    "status": "success"
}
```

***

#### <a name="jt_issueToken"></a>jt_issueToken 发行类erc721的Token

发行类似erc721的token

##### Parameters 参数

- `from`:`ADDRESS`: 发行token的帐户地址
- `to`:`ADDRESS`:创建token的帐户地址
- `token_info`:`OBJECT`: token的定义信息
	- `name`:`STRING`: 类erc721的token的名称   
	- `symbol`:`STRING`: 类erc721的token的简称
	- `total_supply`:`INT` | `unlimited`: 该token的总供应量  
	- `items`:`LIST`：定义该token的属性
  		- `name`:`STRING`: 该属性的名称  
	  	- `type`:`STRING`: 该属性的类型，现支持八种类型，boolean, integer, string, number, binary, file, list, map, 示例如下见<a href="#token_item_type_example">Token属性数据类型示例</a>
  		- `desc`:`STRING`: 该属性描述, 可以为空

1. `DATA`, 所发行Token的哈希字符串

```js
"params":[
	{
		"from":"jw27f8oUXpJtM4YeATNE9ozSrzFRRxG6R5",
		"to":"jQfvETFtVeQGXQZbMTxUm5VHgSA145ucPR", 
		"token_info":{
			"name":"TEST", 
			"symbol":"test", 
			"total_supply":100,
			"items":[
				{
					"name":"code",
					"type":"string",
					"desc":"the code of the token"
				},
				{
					"name":"quality",
					"type":"string",
					"desc":"the quality of the token"
				},
				{
					"name":"weight",
					"type":"number",
					"desc":"the weight of the token"
				}
			]
		}
	}
]
```

##### Returns 返回值

- `transaction`:`HASH` - 返回区块链上的交易哈希，当交易不存在时返回0哈希
- `hash`:`HASH` - 返回该token定义的hash, 后续jt_createToken的时候要用到
- `gas`: `OBJECT` - 对于需要消耗gas的调用，返回消耗的gas数量及对应的交易哈希

##### Example 例子
```js
// Request 请求
curl -X POST --data '{
	"jsonrpc":"2.0",
	"method":"jt_issueToken",
	"params":[
		{
			"from":"jw27f8oUXpJtM4YeATNE9ozSrzFRRxG6R5",
			"to":"jQfvETFtVeQGXQZbMTxUm5VHgSA145ucPR", 
			"token_info":{
				"name":"TEST", 
				"symbol":"test", 
				"total_supply":100,
				"items":[
					{
						"name":"code",
						"type":"string",
						"desc":"the code of the token"
					},
					{
						"name":"quality",
						"type":"string",
						"desc":"the quality of the token"
					},
					{
						"name":"weight",
						"type":"string",
						"desc":"the weight of the token"
					}
				]
			}
		}
	],
	"id":1
}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": [
        {
            "transaction": "1684C9321EA993D0C6AA558C5E0DD855F66A67C944AD1C4A7BD2CB3A59B24C69",
            "hash": "1414C09094153EAE9C1D3FB255EEDC7090167DD461F413BCA1DD5C9706283A5A"
        }
    ],
    "status": "success"
}

// 如果是需要消耗gas的话，返回结果如下
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": [
        {
            "transaction": "1684C9321EA993D0C6AA558C5E0DD855F66A67C944AD1C4A7BD2CB3A59B24C69",
            "hash": "1414C09094153EAE9C1D3FB255EEDC7090167DD461F413BCA1DD5C9706283A5A",
            "gas": {
                "gas": 1000000000,
                "transaction": "815333EAD19B4E7D839BC8B73F72E7EF148F461A1CB09BEADFCDFFAA3A18C494"
            }
        }
    ],
    "status": "success"
}
```

***

#### jt_createToken 根据发行的Token种类，创建具体每一个唯一的Token

创建类似erc721的token

##### Parameters 参数

- `from`:`ADDRESS`: 创建token的帐户地址[建议为jt_issueToken的to]
- `to`:`ADDRESS`:接收token的帐户地址
- `token`:`OBJECT`: token的定义信息
	- `info`:`HASH`: 类erc721的定义token的hash, 见jt_issueToken返回值
	- `uri`:`STRING`: 类erc721的token的uri, erc721标准属性
	- `items`:`LIST`：该token的属性
  		- `name`:`STRING`: 该属性的名称  
	  	- `value`:`STRING`: 该属性的值，要符合jt_issueToken中的定义

```js
params: [
  {
		"from":"jw27f8oUXpJtM4YeATNE9ozSrzFRRxG6R5",
		"to":"jQfvETFtVeQGXQZbMTxUm5VHgSA145ucPR",
		"token":{
			"info":"1414C09094153EAE9C1D3FB255EEDC7090167DD461F413BCA1DD5C9706283A5A", 
			"uri":"http://www.jingtum.com", 
			"items":[
				{
					"name":"code",
					"value":"002"
				},
				{
					"name":"quality",
					"value":"99.99999%"
				},
				{
					"name":"weight",
					"value":"10"
				}
			]
		}
	}
]
```

##### Returns 返回值

- `transaction`:`HASH` - 返回在区块链上的交易哈希，当交易不存在时返回0哈希
- `hash`:`HASH` - 返回该token的唯一的哈希
- `gas`: `OBJECT` - 对于需要消耗gas的调用，返回消耗的gas数量及对应的交易哈希

##### Example 例子
```js
// Request 请求
curl -X POST --data '{
	"jsonrpc":"2.0",
	"method":"jt_createToken",
	"params":[
		{
			"from":"jw27f8oUXpJtM4YeATNE9ozSrzFRRxG6R5",
			"to":"jQfvETFtVeQGXQZbMTxUm5VHgSA145ucPR",
			"token":{
				"info":"1414C09094153EAE9C1D3FB255EEDC7090167DD461F413BCA1DD5C9706283A5A", 
				"uri":"http://www.jingtum.com", 
				"items":[
					{
						"name":"code",
						"value":"002"
					},
					{
						"name":"quality",
						"value":"99.99999%"
					},
					{
						"name":"weight",
						"value":"10"
					}
				]
			}
		}
	],
	"id":1
}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": [
        {
            "transaction": "2424716B3F000B2DC6698D8FC17DDC569E78500B27DF839C88576735DE1CCC3F",
            "hash": "8C6B700771D452DD89158FF498E2114763055B1F7C0FBCE01D10BB24FF86FC68"
        }
    ],
    "status": "success"
}

// 如果是需要消耗gas的话，返回结果如下
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": [
        {
            "transaction": "2424716B3F000B2DC6698D8FC17DDC569E78500B27DF839C88576735DE1CCC3F",
            "hash": "8C6B700771D452DD89158FF498E2114763055B1F7C0FBCE01D10BB24FF86FC68",
            "gas": {
                "gas": 1000000000,
                "transaction": "815333EAD19B4E7D839BC8B73F72E7EF148F461A1CB09BEADFCDFFAA3A18C494"
            }
        }
    ],
    "status": "success"
}
```

***

#### <a name="jt_removeToken"></a>jt_removeToken 删除token

删除（销毁）类似erc721的token

##### Parameters 参数

- `from`:`ADDRESS`: 发行token的帐户地址
- `to`:`ADDRESS`:创建token的帐户地址
- `token`:`HASH`: 该token的唯一的哈希

```js
params: [
  {
		"from":"jQfvETFtVeQGXQZbMTxUm5VHgSA145ucPR", 
		"to":"jw27f8oUXpJtM4YeATNE9ozSrzFRRxG6R5",
		"token":"8C6B700771D452DD89158FF498E2114763055B1F7C0FBCE01D10BB24FF86FC68"
	}
]
```

##### Returns 返回值

同 `jt_createToken` 返回值定义

##### Example 例子
```js
// Request 请求
curl -X POST --data '{
	"jsonrpc":"2.0",
	"method":"jt_transferToken",
	"params":[
		{
			"from":"jQfvETFtVeQGXQZbMTxUm5VHgSA145ucPR", 
			"to":"jw27f8oUXpJtM4YeATNE9ozSrzFRRxG6R5",
			"token":"8C6B700771D452DD89158FF498E2114763055B1F7C0FBCE01D10BB24FF86FC68"
		}
	],
	"id":1
}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": [
        {
            "transaction": "F1EA1514085AECDA49F592E9A85C21A624A9B6C902D4A8189793370BA65A53E5",
            "hash": "8C6B700771D452DD89158FF498E2114763055B1F7C0FBCE01D10BB24FF86FC68"
        }
    ],
    "status": "success"
}

// 如果是需要消耗gas的话，返回结果如下
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": [
        {
            "transaction": "F1EA1514085AECDA49F592E9A85C21A624A9B6C902D4A8189793370BA65A53E5",
            "hash": "8C6B700771D452DD89158FF498E2114763055B1F7C0FBCE01D10BB24FF86FC68",
            "gas": {
                "gas": 1000000000,
                "transaction": "815333EAD19B4E7D839BC8B73F72E7EF148F461A1CB09BEADFCDFFAA3A18C494"
            }
        }
    ],
    "status": "success"
}
```

***

#### <a name="jt_transferToken"></a>jt_transferToken 转移token

转移类似erc721的token

##### Parameters 参数

- `from`:`ADDRESS`: 发行token的帐户地址
- `to`:`ADDRESS`:创建token的帐户地址
- `token`:`HASH`: 该token的唯一的哈希

```js
params: [
  {
		"from":"jQfvETFtVeQGXQZbMTxUm5VHgSA145ucPR", 
		"to":"jw27f8oUXpJtM4YeATNE9ozSrzFRRxG6R5",
		"token":"8C6B700771D452DD89158FF498E2114763055B1F7C0FBCE01D10BB24FF86FC68"
	}
]
```

##### Returns 返回值

同 `jt_createToken` 返回值定义

##### Example 例子
```js
// Request 请求
curl -X POST --data '{
	"jsonrpc":"2.0",
	"method":"jt_transferToken",
	"params":[
		{
			"from":"jQfvETFtVeQGXQZbMTxUm5VHgSA145ucPR", 
			"to":"jw27f8oUXpJtM4YeATNE9ozSrzFRRxG6R5",
			"token":"8C6B700771D452DD89158FF498E2114763055B1F7C0FBCE01D10BB24FF86FC68"
		}
	],
	"id":1
}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": [
        {
            "transaction": "F1EA1514085AECDA49F592E9A85C21A624A9B6C902D4A8189793370BA65A53E5",
            "hash": "8C6B700771D452DD89158FF498E2114763055B1F7C0FBCE01D10BB24FF86FC68"
        }
    ],
    "status": "success"
}

// 如果是需要消耗gas的话，返回结果如下
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": [
        {
            "transaction": "F1EA1514085AECDA49F592E9A85C21A624A9B6C902D4A8189793370BA65A53E5",
            "hash": "8C6B700771D452DD89158FF498E2114763055B1F7C0FBCE01D10BB24FF86FC68",
            "gas": {
                "gas": 1000000000,
                "transaction": "815333EAD19B4E7D839BC8B73F72E7EF148F461A1CB09BEADFCDFFAA3A18C494"
            }
        }
    ],
    "status": "success"
}
```

***

#### <a name="jt_ownerOf"></a>jt_ownerOf 查询token的拥有者

查询token的拥有者

##### Parameters 参数

1. `HASH`, 代表token的唯一哈希，同jt_createToken或者jt_transferToken返回的`hash`值

```js
params: ["C0CA0215D1530B2A138FB069DB4B9593F2A6D8F98087EA12959A51DF05ADD03D"]
```

##### Returns 返回值

`ADDRESS` - 该token的拥有者的地址

##### Example 例子
```js
// Request 请求
curl -X POST --data '{
	"jsonrpc":"2.0",
	"method":"jt_ownerOf",
	"params":["C0CA0215D1530B2A138FB069DB4B9593F2A6D8F98087EA12959A51DF05ADD03D"],
	"id":1
}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": "jQfvETFtVeQGXQZbMTxUm5VHgSA145ucPR",
    "status": "success"
}
```

***

#### <a name="jt_tokensOf"></a>jt_tokensOf 查询某个地址拥有哪些token

查询某个地址拥有哪些token

##### Parameters 参数

1. `ADDRESS`, 要查询的帐户的地址

```js
params: ["jQfvETFtVeQGXQZbMTxUm5VHgSA145ucPR"]
```

##### Returns 返回值

`LIST` - 返回token的概要信息列表
- `date`: `STRING` token的创建的日期
- `info`: `HASH` token的定义的哈希
- `invoice`:  `HASH` token的指纹信息
- `symbol`: `STRING` token所属的token类型的简称
- `token`: `HASH` token的唯一的哈希, 可在jt_getToken中用来查询token详细信息
- `tx`: `HASH` token生成所有的区块链的交易的哈希

##### Example 例子
```js
// Request 请求
curl -X POST --data '{
	"jsonrpc":"2.0",
	"method":"jt_tokensOf",
	"params":["jQfvETFtVeQGXQZbMTxUm5VHgSA145ucPR"],
	"id":1
}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": [
        {
            "date": "2018-09-30T22:54:20+08:00",
            "info": "1414C09094153EAE9C1D3FB255EEDC7090167DD461F413BCA1DD5C9706283A5A",
            "invoice": "F8F0B74598FD1E512C846697680EEA12A33EDAB618296B87D5C87CBDEBACBED9",
            "symbol": "test",
            "token": "C0CA0215D1530B2A138FB069DB4B9593F2A6D8F98087EA12959A51DF05ADD03D",
            "tx": "032276039CD21A826D9728537B44CDBFC05719C7BB909136A670366625190C77"
        }
    ],
    "status": "success"
}
```

***

#### <a name="jt_getTransactionWithDataByHash"></a> jt_getTransactionWithDataByHash 通过Transaction的哈希查询data的具体信息

查询data(包括token）的具体信息

##### Parameters 参数

1. `HASH`, transaction的唯一哈希，见jt_getTransactionByHash

```js
params: ["C0CA0215D1530B2A138FB069DB4B9593F2A6D8F98087EA12959A51DF05ADD03D"]
```

##### Returns 返回值

`type` - 类型，有jt_createInfo, jt_createToken与jt_transferToken
`data` - data的详细信息

##### Example 例子
```js
// Request 请求
curl -X POST --data '{
	"jsonrpc":"2.0",
	"method":"jt_getDataByTransactionHash",
	"params":["C0CA0215D1530B2A138FB069DB4B9593F2A6D8F98087EA12959A51DF05ADD03D"],
	"id":1
}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
    "type":"jt_createToken",
    "data":{
        "Hash": "C0CA0215D1530B2A138FB069DB4B9593F2A6D8F98087EA12959A51DF05ADD03D",
        "Id":"857DDB5EBFEBE2A92DB38D95E6F7649AD846D61F249AB7AE81D9EDD890C07041",
        "Index":2,
        "Info": "1414C09094153EAE9C1D3FB255EEDC7090167DD461F413BCA1DD5C9706283A5A",
        "Items": [
            {
                "Name": "code",
                "Value": "001"
            },
            {
                "Name": "quality",
                "Value": "99.99999%"
            },
            {
                "Name": "weight",
                "Value": "10"
            }
        ],
        "Parent":"857DDB5EBFEBE2A92DB38D95E6F7649AD846D61F249AB7AE81D9EDD890C07041",
        "TokenURI": "http://www.jingtum.com"
    }
    },
    "status": "success"
}
```

***

#### <a name="jt_getTransactionWithDataByBlockHashAndIndex"></a> jt_getTransactionWithDataByBlockHashAndIndex 根据区块哈希和索引查询data的具体信息

查询data(包括token）的具体信息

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

`type` - 类型，有jt_createInfo, jt_createToken与jt_transferToken
`data` - data的详细信息

##### Example 例子
```js
// Request 请求
curl -X POST --data '{
	"jsonrpc":"2.0",
	"method":"jt_getTransactionWithDataByBlockHashAndIndex",
	"params":["C0CA0215D1530B2A138FB069DB4B9593F2A6D8F98087EA12959A51DF05ADD03D", "0"],
	"id":1
}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
    "type":"jt_createToken",
    "data":{
        "Hash": "C0CA0215D1530B2A138FB069DB4B9593F2A6D8F98087EA12959A51DF05ADD03D",
        "Id":"857DDB5EBFEBE2A92DB38D95E6F7649AD846D61F249AB7AE81D9EDD890C07041",
        "Index":2,
        "Info": "1414C09094153EAE9C1D3FB255EEDC7090167DD461F413BCA1DD5C9706283A5A",
        "Items": [
            {
                "Name": "code",
                "Value": "001"
            },
            {
                "Name": "quality",
                "Value": "99.99999%"
            },
            {
                "Name": "weight",
                "Value": "10"
            }
        ],
        "Parent":"857DDB5EBFEBE2A92DB38D95E6F7649AD846D61F249AB7AE81D9EDD890C07041",
        "TokenURI": "http://www.jingtum.com"
    }
    },
    "status": "success"
}
```

***

#### <a name="jt_getTransactionWithDataByBlockNumberAndIndex"></a> jt_getTransactionWithDataByBlockNumberAndIndex 根据区块号和索引查询data的具体信息

查询data(包括token）的具体信息

##### Parameters 参数

1. `DATA`, 32 Bytes - 区块哈希.
2. `QUANTITY` - 交易索引.

```js
params: [
   "12",
   "0"
]
```

##### Returns 返回值

`type` - 类型，有jt_createInfo, jt_createToken与jt_transferToken
`data` - data的详细信息

##### Example 例子
```js
// Request 请求
curl -X POST --data '{
	"jsonrpc":"2.0",
	"method":"jt_getTransactionWithDataByBlockNumberAndIndex",
	"params":["12", "0"],
	"id":1
}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
    "type":"jt_createToken",
    "data":{
        "Hash": "C0CA0215D1530B2A138FB069DB4B9593F2A6D8F98087EA12959A51DF05ADD03D",
        "Id":"857DDB5EBFEBE2A92DB38D95E6F7649AD846D61F249AB7AE81D9EDD890C07041",
        "Index":2,
        "Info": "1414C09094153EAE9C1D3FB255EEDC7090167DD461F413BCA1DD5C9706283A5A",
        "Items": [
            {
                "Name": "code",
                "Value": "001"
            },
            {
                "Name": "quality",
                "Value": "99.99999%"
            },
            {
                "Name": "weight",
                "Value": "10"
            }
        ],
        "Parent":"857DDB5EBFEBE2A92DB38D95E6F7649AD846D61F249AB7AE81D9EDD890C07041",
        "TokenURI": "http://www.jingtum.com"
    }
    },
    "status": "success"
}
```

***

#### <a name="jt_getTokenByHash"></a>jt_getTokenByHash 通过Token的哈希查询token的具体信息

查询token的具体信息

##### Parameters 参数

1. `HASH`, token的唯一哈希，见jt_createToken, jt_transferToken或者jt_tokensOf中返回的hash值

```js
params: ["C0CA0215D1530B2A138FB069DB4B9593F2A6D8F98087EA12959A51DF05ADD03D"]
```

##### Returns 返回值

`OBJECT` - token的详细信息

##### Example 例子
```js
// Request 请求
curl -X POST --data '{
	"jsonrpc":"2.0",
	"method":"jt_getTokenByHash",
	"params":["C0CA0215D1530B2A138FB069DB4B9593F2A6D8F98087EA12959A51DF05ADD03D"],
	"id":1
}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
        "Hash": "C0CA0215D1530B2A138FB069DB4B9593F2A6D8F98087EA12959A51DF05ADD03D",
        "Id":"857DDB5EBFEBE2A92DB38D95E6F7649AD846D61F249AB7AE81D9EDD890C07041",
        "Index":2,
        "Info": "1414C09094153EAE9C1D3FB255EEDC7090167DD461F413BCA1DD5C9706283A5A",
        "Items": [
            {
                "Name": "code",
                "Value": "001"
            },
            {
                "Name": "quality",
                "Value": "99.99999%"
            },
            {
                "Name": "weight",
                "Value": "10"
            }
        ],
        "Parent":"857DDB5EBFEBE2A92DB38D95E6F7649AD846D61F249AB7AE81D9EDD890C07041",
        "TokenURI": "http://www.jingtum.com"
    },
    "status": "success"
}
```
***

#### <a name="jt_getTokenByIndex"></a>jt_getTokenByIndex 通过Info的Hash及Index查询token的具体信息

查询token的具体信息

##### Parameters 参数

1. `HASH`, Token Info的唯一哈希，见jt_issueToken中返回的hash值
2. `INT`, Token在所在的Token Info中Index（与创建顺序一致)

```js
params: ["C0CA0215D1530B2A138FB069DB4B9593F2A6D8F98087EA12959A51DF05ADD03D", 2]
```

##### Returns 返回值

`OBJECT` - token的详细信息

##### Example 例子
```js
// Request 请求
curl -X POST --data '{
	"jsonrpc":"2.0",
	"method":"jt_getTokenByIndex",
	"params":["C0CA0215D1530B2A138FB069DB4B9593F2A6D8F98087EA12959A51DF05ADD03D", 2],
	"id":1
}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
        "Hash": "C0CA0215D1530B2A138FB069DB4B9593F2A6D8F98087EA12959A51DF05ADD03D",
        "Id":"857DDB5EBFEBE2A92DB38D95E6F7649AD846D61F249AB7AE81D9EDD890C07041",
        "Index":2,
        "Info": "1414C09094153EAE9C1D3FB255EEDC7090167DD461F413BCA1DD5C9706283A5A",
        "Items": [
            {
                "Name": "code",
                "Value": "001"
            },
            {
                "Name": "quality",
                "Value": "99.99999%"
            },
            {
                "Name": "weight",
                "Value": "10"
            }
        ],
        "Parent":"857DDB5EBFEBE2A92DB38D95E6F7649AD846D61F249AB7AE81D9EDD890C07041",
        "TokenURI": "http://www.jingtum.com"
    },
    "status": "success"
}
```

***

#### <a name="jt_getTokenCount"></a> jt_getTokenCount 获取某种Token当前数量

返回某种Token的当前数量


##### Parameters 参数

1. `HASH` - Token Info的哈希

```js
params: [
“5FBA28FF069A25509B71ADA3CF2B3A22E00867FC54186B878117986B57509534”
]
```

##### Returns 返回值

`QUANTITY` - 该地址发起的交易数.


##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_getTokenCount","params":["5FBA28FF069A25509B71ADA3CF2B3A22E00867FC54186B878117986B57509534"],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
	"id":1,
	"jsonrpc":"2.0",
	"result":5,
	"status":"success"
}
```


***

#### <a name="jt_getTokenInfoByHash"></a>jt_getTokenInfoByHash 查询token定义的具体信息

查询token定义的具体信息

##### Parameters 参数

1. `HASH`, Token定义的Info信息，见jt_issueToken或者jt_tokensOf中返回的hash值

```js
params: ["1414C09094153EAE9C1D3FB255EEDC7090167DD461F413BCA1DD5C9706283A5A"]
```

##### Returns 返回值

`OBJECT` - token的具体定义信息

##### Example 例子
```js
// Request 请求
curl -X POST --data '{
	"jsonrpc":"2.0",
	"method":"jt_getTokenInfoByHash",
	"params":["1414C09094153EAE9C1D3FB255EEDC7090167DD461F413BCA1DD5C9706283A5A"],
	"id":1
}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
        "Name": "TEST",
        "Symbol": "test",
        "TotalSupply": 100,
        "Items": [
            {
                "Name": "code",
                "Type": "string",
                "Desc": "the code of the token"
            },
            {
                "Name": "quality",
                "Type": "string",
                "Desc": "the quality of the token"
            },
            {
                "Name": "weight",
                "Type": "number",
                "Desc": "the weight of the token"
            }
        ]
    },
    "status": "success"
}
```

***

#### <a name="jt_createData"></a>jt_createData 存证数据

存证数据并同步到各个节点

##### Parameters 参数

1. `OBJECT` - 交易对象
  - `from`: `ADDRESS` - 交易发起一方的地址
  - `to`: `ADDRESS` - (当创建新交易时可选) 交易所指向的地址
  - `fee`: `STRING`  - (可选，默认12) 执行交易所需提供的交易费用
  - `secret`: `STRING` - (可选) 注意：此时secret将在网络上明文传输，存在安全隐患
  - `data`: `ARRAY` - 一个Hash256字符串的数组，其中的数据或者文件，可通过jt_uploadFile及jt_uploadData上传, 将记录在memo数组里

 ```js
 ["646DB9E90DF8D6F31F0F04DE6A99F4F31A11712A544BBEA3DBEDFD7A7EF4F05B"]
 ```

##### Returns 返回值

- `transaction`:`HASH` - 返回区块链上的交易哈希，当交易不存在时返回0哈希
	使用 [jt_getTransactionReceipt](#jt_getTransactionReceipt) 来获取交易收据
	
- `hash`:`HASH` - 返回该数据定义的hash
- `gas`: `OBJECT` - 对于需要消耗gas的调用，返回消耗的gas数量及对应的交易哈希

##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_createData","params":[{"from":"jHb9CJAWyB4jr91VRWn96DkukG4bwdtyTh","to":"j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E","value":"1", "data":["646DB9E90DF8D6F31F0F04DE6A99F4F31A11712A544BBEA3DBEDFD7A7EF4F05B"]}],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": [
{
            "hash": "20C756B7EB35C479370FD6D4C44EAE63C7358510B1E0B3316D6628D8F73696BC",
            "transaction": "5ECE245186E97CA309947C7E06AD817BC074567C042D0C7ABB1EF038359D0C60"
        }
  ],
  "status": "success"
}
```


***

#### <a name="jt_removeData"></a>jt_removeData 删除数据

从各个节点删除数据

##### Parameters 参数

1. `OBJECT` - 交易对象
  - `from`: `ADDRESS` - 交易发起一方的地址
  - `to`: `ADDRESS` - (当创建新交易时可选) 交易所指向的地址
  - `fee`: `STRING`  - (可选，默认12) 执行交易所需提供的交易费用
  - `secret`: `STRING` - (可选) 注意：此时secret将在网络上明文传输，存在安全隐患
  - `data`: `ARRAY` - 一个Hash256字符串的数组，其中的数据或者文件，可通过jt_uploadFile及jt_uploadData上传, 并通过jt_createData记录在memo数组里

 ```js
 ["646DB9E90DF8D6F31F0F04DE6A99F4F31A11712A544BBEA3DBEDFD7A7EF4F05B"]
 ```
 
##### Returns 返回值

- `transaction`:`HASH` - 返回区块链上的交易哈希，当交易不存在时返回0哈希
	使用 [jt_getTransactionReceipt](#jt_getTransactionReceipt) 来获取交易收据
	
- `hash`:`HASH` - 返回该数据定义的hash
- `gas`: `OBJECT` - 对于需要消耗gas的调用，返回消耗的gas数量及对应的交易哈希

##### Example 例子
```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_createData","params":[{"from":"jHb9CJAWyB4jr91VRWn96DkukG4bwdtyTh","to":"j9VSrHSiZPiJBPUS6iwYiT8yfy8iFbeR4E","value":"1", "data":["646DB9E90DF8D6F31F0F04DE6A99F4F31A11712A544BBEA3DBEDFD7A7EF4F05B"]}],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": [
{
            "hash": "20C756B7EB35C479370FD6D4C44EAE63C7358510B1E0B3316D6628D8F73696BC",
            "transaction": "5ECE245186E97CA309947C7E06AD817BC074567C042D0C7ABB1EF038359D0C60"
        }
  ],
  "status": "success"
}
```


***


#### <a name="jt_uploadData"></a>jt_uploadData 上传数据

上传数据至数据缓存区，并返回数据的Hash256, 可以在<a href="#jt_createToken">jt_createToken</a>中的file类型使用

##### Parameters 参数

1. `DATA` - 十六进制字符串

##### Returns 返回值

`HASH`: 数据对应的Hash256的字符串
`INT`: 数据对应的字节数

##### Example 例子

```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_uploadData","params":["0294535FEE309F280DC4CF9F4134ECC909F8521CF51FEB7D72454E77F929DCB8C9","3044022026F2ABED3AFF2D28F1A5E5AF93C8B4FE8DF771406AF5B746F4A057582303BDC8022061A0D542BF670EF5175F084F66275561C3263A77F37E847297ED7FAE89534214"],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": [
        [
            "A4F6FEFB87AAEA5FF83D3671130C51F7F23E73612430C53EE116526275C9BE47",
            "00A3A563873C2CBE4AE003ED09B74BDCD91A32DA1C93FB24E05BD5DBC9CB6680"
        ],
        [
            33,
            70
        ]
    ],
  "status": "success"
}
```

***

#### <a name="jt_downloadData"></a>jt_downloadData 下载数据

下载数据

##### Parameters 参数

1. `HASH` - 十六进制字符串

##### Returns 返回值

`DATA`: Hash256对应的原始数据

##### Example 例子

```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_downloadData","params":["A4F6FEFB87AAEA5FF83D3671130C51F7F23E73612430C53EE116526275C9BE47",
		"00A3A563873C2CBE4AE003ED09B74BDCD91A32DA1C93FB24E05BD5DBC9CB6680"],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": [
        [
            "0294535FEE309F280DC4CF9F4134ECC909F8521CF51FEB7D72454E77F929DCB8C9",
        "3044022026F2ABED3AFF2D28F1A5E5AF93C8B4FE8DF771406AF5B746F4A057582303BDC8022061A0D542BF670EF5175F084F66275561C3263A77F37E847297ED7FAE89534214"
        ]
    ],
  "status": "success"
}
```

***

#### <a name="jt_clearData"></a>jt_clearData 清除上传的数据

清除上传的数据

##### Parameters 参数

1. `ARRAY` - 数据Hash的数组

##### Returns 返回值

无

##### Example 例子

```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_clearData","params":["A4F6FEFB87AAEA5FF83D3671130C51F7F23E73612430C53EE116526275C9BE47",
		"00A3A563873C2CBE4AE003ED09B74BDCD91A32DA1C93FB24E05BD5DBC9CB6680"],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": null,
  "status": "success"
}
```

***

#### <a name="jt_encryptData"></a>jt_encryptData 加密并上传数据

加密并上传数据

##### Parameters 参数

1. `OBJECT` - 交易对象
  - `address`: `ADDRESS` - 使用的加密密钥帐户的地址
  - `secret`: `STRING` - (可选) 注意：此时secret将在网络上明文传输，存在安全隐患
  - `data`: `HEX` - 十六进制的字符串

 ```js
 ["646DB9E90DF8D6F31F0F04DE6A99F4F31A11712A544BBEA3DBEDFD7A7EF4F05B9C2D61D2CB28A9E8185BF6C898568E25A68CA7800A2BBAF00A02337F3DB7FD48"]
 ```

##### Returns 返回值

返回对应的数据Hash及长度

##### Example 例子

```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_encryptData","params":[{"address": "test","data": "A4F6FEFB87AAEA5FF83D3671130C51F7F23E73612430C53EE116526275C9BE47"}],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": [
[
"8A51F877304471821CD0DF4E50FDE5FDDA8A26CF9DDBCBC4B999E11C62FC7464"
],
[
166
]
],
  "status": "success"
}
```

***

#### <a name="jt_decryptData"></a>jt_decryptData 数据解密

数据解密

##### Parameters 参数

1. `OBJECT` - 交易对象
  - `address`: `ADDRESS` - 使用的加密密钥帐户的地址
  - `secret`: `STRING` - (可选) 注意：此时secret将在网络上明文传输，存在安全隐患
  - `data`: `HASH` - 数据Hash

 ```js
 ["9C2D61D2CB28A9E8185BF6C898568E25A68CA7800A2BBAF00A02337F3DB7FD48"]
 ```

##### Returns 返回值

返回对应数据内容的十六进制字符串

##### Example 例子

```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_decryptData","params":[{"address": "test","data": "A4F6FEFB87AAEA5FF83D3671130C51F7F23E73612430C53EE116526275C9BE47"}],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": [
"646DB9E90DF8D6F31F0F04DE6A99F4F31A11712A544BBEA3DBEDFD7A7EF4F05B9C2D61D2CB28A9E8185BF6C898568E25A68CA7800A2BBAF00A02337F3DB7FD48"
],
  "status": "success"
}
```

***

#### <a name="jt_uploadFile"></a>jt_uploadFile 上传文件

上传文件至数据缓存区，并返回数据的Hash256, 可以在<a href="#jt_createToken">jt_createToken</a>中的file类型使用

##### Parameters 参数

1. 与网络浏览器中多文件上传接口兼容

```
<form enctype="multipart/form-data" action="/v1/jsonrpc/jt_uploadFile" method="post">
 <input type="file" name="file" multiple="multiple">
 <input type="submit" value="upload">
</form>
```
或通过访问API接口<a href="http://localhost:7544/v1/jsonrpc/jt_uploadFile">http://localhost:7544/v1/jsonrpc/jt_uploadFile</a>有简单页面，访问路径是/v1/jsonrpc/jt_uploadFile

##### Returns 返回值

`HASH`: 文件对应的Hash256的字符串
`STRING`: 文件对应的文件名
`INT`: 文件对应的字节数

##### Example 例子

```js
// Request 请求
curl -X POST http://localhost:8545/v1/jsonrpc/jt_uploadFile -F "file=@/Think.pdf"

// Result 结果
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": [
    [
        "FED6711D6963EB09EFE10561D26D0C6875443A1C283A41C1674C6489F2F8ED84",
        2837592,
        "Think.pdf"
    ]
],
  "status": "success"
}
```

***

#### <a name="jt_downloadFile"></a>jt_downloadFile 下载文件

下载文件

##### Parameters 参数

1. `HASH` - 十六进制字符串
2. `NAME` - 下载后的文件名（可选，默认为HASH值）

##### Returns 返回值

`FILE`: 文件

##### Example 例子

```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_downloadFile","params":["FED6711D6963EB09EFE10561D26D0C6875443A1C283A41C1674C6489F2F8ED84"],"id":1}' http://localhost:7545/v1/jsonrpc > /Think.pdf

// Result 结果
Think.pdf文件
```

***

#### <a name="jt_clearFile"></a>jt_clearFile 清除上传的文件

清除上传的文件

##### Parameters 参数

1. `ARRAY` - 文件Hash的数组

##### Returns 返回值

无

##### Example 例子

```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_clearData","params":["A4F6FEFB87AAEA5FF83D3671130C51F7F23E73612430C53EE116526275C9BE47",
		"00A3A563873C2CBE4AE003ED09B74BDCD91A32DA1C93FB24E05BD5DBC9CB6680"],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": null,
  "status": "success"
}
```

***

#### <a name="jt_encryptFile"></a>jt_encryptFile 加密已上传的文件

加密已上传的文件

##### Parameters 参数

1. `OBJECT` - 交易对象
  - `address`: `ADDRESS` - 使用的加密密钥帐户的地址
  - `secret`: `STRING` - (可选) 注意：此时secret将在网络上明文传输，存在安全隐患
  - `data`: `HASH` - 已经上传的文件Hash

 ```js
 ["9C2D61D2CB28A9E8185BF6C898568E25A68CA7800A2BBAF00A02337F3DB7FD48"]
 ```

##### Returns 返回值

返回对应的加密的文件的Hash及长度

##### Example 例子

```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_encryptFile","params":[{"address": "test","data": "A4F6FEFB87AAEA5FF83D3671130C51F7F23E73612430C53EE116526275C9BE47"}],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": [
[
"83CC3694AFF833C13BDEF8E6EDB0792D3DA71CDB8A0A25C1500C1FD6FF55B915"
],
[
526150
]
],
  "status": "success"
}
```

***

#### <a name="jt_decryptFile"></a>jt_decryptFile 文件解密

文件解密

##### Parameters 参数

1. `OBJECT` - 交易对象
  - `address`: `ADDRESS` - 使用的加密密钥帐户的地址
  - `secret`: `STRING` - (可选) 注意：此时secret将在网络上明文传输，存在安全隐患
  - `data`: `HASH` - 数据Hash

 ```js
 ["9C2D61D2CB28A9E8185BF6C898568E25A68CA7800A2BBAF00A02337F3DB7FD48"]
 ```

##### Returns 返回值

返回对应数据内容的十六进制字符串

##### Example 例子

```js
// Request 请求
curl -X POST --data '{"jsonrpc":"2.0","method":"jt_decryptFile","params":[{"address": "test","data": "A4F6FEFB87AAEA5FF83D3671130C51F7F23E73612430C53EE116526275C9BE47"}],"id":1}' http://localhost:7545/v1/jsonrpc

// Result 结果
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": [
"646DB9E90DF8D6F31F0F04DE6A99F4F31A11712A544BBEA3DBEDFD7A7EF4F05B9C2D61D2CB28A9E8185BF6C898568E25A68CA7800A2BBAF00A02337F3DB7FD48"
],
  "status": "success"
}
```

***

#### <a name="jt_subscribe"></a>jt_subscribe 订阅最新的区块，交易或者token信息

订阅最新的区块，交易或者token信息

##### Parameters 参数

1. `STRING` - 订阅内容，可为block, tx, token三者之一

##### Returns 返回值

`OBJECT`: 最新的信息通过websocket推送过来

##### Example 例子

```js
// Request 请求
wscat --connect ws://localhost:7545/v1/subscribe
> {"id":0,"method":"jt_subscribe","params":["block"]}

// Result 结果
< {"id":0,"jsonrpc":"2.0","result":{"ledger":{"accepted":true,"account_hash":"397EC2727C864636DC51D4C594983605B2334FB0F9DE30851FE94467D4410EC4","close_time":610775050,"close_time_human":"2019-May-10 03:44:10","close_time_resolution":10,"closed":true,"hash":"89E9FBB0C2D0930FA1B70138EDDDA094B850542FE553A6C649B6A57470757221","ledger_hash":"89E9FBB0C2D0930FA1B70138EDDDA094B850542FE553A6C649B6A57470757221","ledger_index":"12761526","parent_hash":"31200D4524067AECB8AEEF1D8F5793890FDAAACB2B6DBE3B983D37CE42B7B461","seqNum":"12761526","totalCoins":"599999999999460713","total_coins":"599999999999460713","transaction_hash":"A54BC89F0670726B7D5665F3F6A5D010EBA01FB68D04BDEE22CAB029A97BDBDB","transactions":["080EF134D42A8FE2449D52E3E1766EDDD696E4EB4678E5D69126371B1497FABB","1EF11FFAA65534EC4EA7640890ECEEBE35CD0F19AF061BC54A63821753F2B47C","2D2983AFB410E1CBB819CAC3C96928FD925005394D3B33863F49FBDDA471F8A6","33C6D09A6D24E8A2591EF9D074EBD8B86F3935406579D8C1ADF6D098DAED2D9A","667C7FA2D3A8DAE22054CF28C1A72C5CAAFC952F0DF4A71E72F7EF5C8F639BC9","EF396C45D7C71832D4EC9EB9317BB7578210D24BC38FAB8EC5C8442C315C3454"]},"ledger_hash":"89E9FBB0C2D0930FA1B70138EDDDA094B850542FE553A6C649B6A57470757221","ledger_index":12761526,"validated":true},"status":"success"}

< {"id":0,"jsonrpc":"2.0","result":{"ledger":{"accepted":true,"account_hash":"C88FD29227E084FC2D3513300CF8666EA81FEB81464F82C3FD9F4C103C1E832A","close_time":610775060,"close_time_human":"2019-May-10 03:44:20","close_time_resolution":10,"closed":true,"hash":"629BB7D4CDA5A5C2F385B2A66698410B1B1F4D1C41A1B8710CF3ADB64A87650E","ledger_hash":"629BB7D4CDA5A5C2F385B2A66698410B1B1F4D1C41A1B8710CF3ADB64A87650E","ledger_index":"12761527","parent_hash":"89E9FBB0C2D0930FA1B70138EDDDA094B850542FE553A6C649B6A57470757221","seqNum":"12761527","totalCoins":"599999999999460713","total_coins":"599999999999460713","transaction_hash":"7884EF3E9A96E098CC651A6EA95096FACA9FF38B9825D5C787CC51EDFEF077B0","transactions":["515B9DF8927DC3D7FC1D97FDAC07A928E8C50D4B977A3C570640F51415ADE29F","C38AEC230B27577F5F001CEBB037347E1C1460681E59E491FD0C3B50C9DC6658","DFB620FE9A4BDAB63D47AA9F48383709CB2F582E94A002B6C69EA6E4E8B48A75"]},"ledger_hash":"629BB7D4CDA5A5C2F385B2A66698410B1B1F4D1C41A1B8710CF3ADB64A87650E","ledger_index":12761527,"validated":true},"status":"success"}

```

***

#### <a name="jt_unsubscribe"></a>jt_unsubscribe 取消订阅最新的区块，交易或者token信息

取消订阅最新的区块，交易或者token信息

##### Parameters 参数

1. `STRING` - 取消订阅内容，可为block, tx, token三者之一
2. `INT`    - (可选) 取消订阅内容里某个订阅id, 与订阅时请求的id相同

##### Returns 返回值

`STRING`: 取消订阅成功的信息

##### Example 例子

```js
// Request 请求
wscat --connect ws://localhost:7545/v1/subscribe
> {"id":1,"method":"jt_unsubscribe","params":["block", 0]}

// Result 结果
< {"id":1,"jsonrpc":"2.0","result":"done","status":"success"}

```



## <a name="json-rpc-api-reference"></a>JSON REST API Reference JSON格式的API引用

POST or GET, /v1/jsonrpc/[JSON-RPC methods](#json-rpc-methods)?params=xxxx

比如
```js
curl -g http://localhost:7544/v1/jsonrpc/jt_getBalance?params=[%22jHb9CJAWyB4jr91VRWn96DkukG4bwdtyTh%22,%22validated%22]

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
    },
    "status": "success"
}
```

## 默认区块参数

以下方法有额外的默认区块参数

- [jt_getBalance](#jt_getBalance)
- [jt_getTransactionCount](#jt_getTransactionCount)

当请求以太的状态时，最后一个默认区块参数决定区块的高度.

以下可能是默认区块参数:

- `Block Number String` - 区块编号，整数
- `Block Hash String` - 区块哈希，字符串
- `String "current"` - 表示当前区块
- `String "validated"` - 最新生效的区块
- `String "closed"` - 最近关闭的区块

## <a name="token_item_type_example"></a>Token属性类型示例

- boolean

```
true or false
```

- integer 

```
24, 32, ...
```

- string

```
"name", "example", ...
```

- number

```
2.0, 7.2, 24, ...
```

- binary

```
"4723949fa8fffa60cff74028af14aba97fcc65312b"
```

> 16进制字符串

- file: 

```
"EB9403C9DBBDBDFB3F44524723949FA8FFFA60CFF74028AF14ABA97FCC65312B"
```
 > HASH256字符串, 通过接口
 <a href="#jt_uploadData">jt_uploadData</a> 
 
 > 或者 <a href="#jt_uploadFile">jt_uploadFile</a> 调用获得

- list: 


```
[
"EB9403C9DBBDBDFB3F44524723949FA8FFFA60CFF74028AF14ABA97FCC65312B",                    
"548D40B2B87314EC1705F4E6D27C6247C63C4E8C5946A011D9A57F671F012041"
]
```

- map: 

```
{
    "age": 18,
    "name": "name"
}   
```
