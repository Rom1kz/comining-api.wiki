# Workers Summary

Display summary information about workers, grouped by coins

Request JSON message:
```
{"method":"workers_summary"}
```


Response JSON message example:
```
{
	"result": true,
	"data": [{
		"coin": "ETP",
		"coinName": "Metaverse",
		"coinAlgo": "ETHASH",
		"coinIconUrl": "http://comining.io/img/etp.png",
		"workers": "21",
		"workersOffline": "0",
		"workersHashrate": "5152098449",
		"accountLuck":"29%"
	}]
}
```
