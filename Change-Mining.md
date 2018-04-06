# Change Mining

You can use this method wor change mining configurations for your workers on the pool

Request JSON message:
```
{
	"method":"change_mining",
	"workers": ["WORKER_UINIQ_1", "WORKER_UINIQ_2",...., "WORKER_UINIQ_N"],
	"mining": "WORKER_UINIQ"	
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
