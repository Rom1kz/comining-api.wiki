# Mining List

Disaplay all mininig configurations, availble on the pool

Request JSON message:
```
{"method":"mining_list"}
```


Response JSON message example:
```
{
	"result": true,
	"data": [{
		"uniq": "MSPzcL8yuKEyE6zKhoFp4Vy",
		"mining": "AKA / 10G / SOLO",
		"coin": "AKA",
		"coinIconUrl": "http://comining.io/img/aka.png"
	},
        .....
	{
		"uniq": "MJDAcdzRpqBMPUYtWJSavAZ",
		"mining": "AKA / 5G / PPLNT",
		"coin": "AKA",
		"coinIconUrl": "http://comining.io/img/aka.png"
	}]
}
```
**uniq** - identificator of mining configuration
