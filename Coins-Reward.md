# Coins Reward
Return your coins statistics

Request JSON message:
```
{"method":"coins_reward"}
```


Response JSON message example:
```
{
	"result": true,
	"data": [{
		"coin": "AKA",
		"coinIconUrl": "http://comining.io/img/aka.png",
		"balance": "660139294886",
		"balanceImmature": "75300651",
		"reward": "662014671137",
		"reward24h": "4696017278",
		"blockCount": "897",
		"rewards": {
			"balance_usd": 1508.07740052949,
			"balance_btc": 16449692,
			"reward_usd": 1512.36166684046,
			"reward_btc": 16497040,
			"immature_usd": 0.172023103151084,
			"immature_btc": 0,
			"reward24h_usd": 10.7279745113049,
			"reward24h_btc": 114632
		}
	},

}
```
