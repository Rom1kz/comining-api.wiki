# Coins List
Return all avaialble coins on th pool

Request JSON message:
```
{"method":"coins_list"}
```


Response JSON message example:
```
{
	"result": true,
	"data": [{
		"id": 1,
		"coin": "ETP",
		"description": "Metaverse",
		"coinIconUrl": "http://comining.io/img/etp.png",
		"siteUrl": "https://mvs.org/",
		"pendingBlockNumber": 1070814,
		"active": false,
		"workersCount": "0",
		"workersHashrate": "0",
		"blockTime": "32.8",
		"networkDifficulty": "6043518348226",
		"networkHashrate": "184029181490",
		"baseReward": "2.71",
		"priceBtc": "9718",
		"priceUsd": "0.688",
		"blockRevenueUsd": "1.9",
		"profit": {
			"hashrate": 1000000000,
			"minutes": 1440,
			"coins":38.1,
			"revenue_usd":23.42
		}
	}]
}
```
