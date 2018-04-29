# Change Mining

You can use this method for change mining configurations for your workers on the pool

Request JSON message:
```
{
	"method":"change_mining",
	"workers": ["WORKER_UNIQ_1", "WORKER_UNIQ_2",...., "WORKER_UNIQ_N"],
	"mining": "MINING_UNIQ"	
}
```
* **workers**- list of workers uniq (you can get it from [workers_list](https://github.com/Rom1kz/comining-api/wiki/Workers-List))
* **mining**- identificator of mining configuration (you can get it from [mining_list](https://github.com/Rom1kz/comining-api/wiki/Mining-List))


Response JSON message example:
```
{
	"result": true
}
```

Example:
```
curl -d '{"id":0,"jsonrpc":"2.0","method": "change_mining", "workers": ["WORKER_UNIQ_1"], "mining": "MINING_UNIQ"}' -H 'Content-Type: application/json' -X POST 'https://api.comining.io/?key=YOUR_KEY'
```