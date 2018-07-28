> Interface address：https://www.bitforex.com/api/v1/market/symbols  

> Request method：GET

> Ratelimit：1 req/10s

> Parameters  None

> Example
```
# request
GET https://www.bitforex.com/api/v1/market/symbols
# Response
{
    "success": true,
    "data": [
        {
            "symbol": "coin-cnyt-lvt",
            "pricePrecision": 4,
            "amountPrecision": 4,
            "minOrderAmount":100     
        },
        {
            "symbol": "coin-usdt-btc",
            "pricePrecision": 2,
            "amountPrecision": 4,
            "minOrderAmount":0.002   
        }
    ]
}
```
> Return value description  

| Parameter Name | Type | Description |
  | --- | --- |--- |
  | symbol | String | Transaction pair type |
  | pricePrecision | int | Price accuracy (several decimal places) |
  | amountPrecision | int | Quantity accuracy (several decimal places)） |
  | minOrderAmount | double | Minimum order quantity |