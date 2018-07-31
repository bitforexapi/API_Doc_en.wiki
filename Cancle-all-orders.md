> Interface address：https://api.bitforex.com/api/v1/trade/cancelAllOrder   

> Request method：POST

> Ratelimit：1 req/10s，The transaction pairs are counted separately

> Parameters

| parameter name | Types | Is required | Defaults | Description |
| --- | --- | --- | --- |--- |
| symbol | String | Yes |-|Transaction pairs such as coin-usd-btc, coin-usd-eth, etc. |
| accessKey | String | Yes |-| API access key |
| nonce | long | Yes |-| Request timestamp, milliseconds |
| signData | String | Yes |-| Signing information |

> Example
```
# request
POST https://api.bitforex.com/api/v1/trade/cancelAllOrder
# Response
{
	"success": true,
	"data": true
}
```
> 返回值说明  
```
Data returns true to indicate that the withdrawal request has been successfully executed. If the order is withdrawn, the order inquiry interface must be called to check the order status.
```