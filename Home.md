# API reference
Firstly you need get API KEY from your comining.io account ptofile. 

Request url format is http://api.comining.io/?key=[YOUR_API_KEY]. Use http POST request with JSON body.

Request JSON message format:
```
{"method":"[METHOD_NAME]"}
```
All methods descriptions are below

Response JSON format

```
{
  "result": true,
  "data": {
     [RESPONSE_DATA_OBJECT]
  }
}
```

## Available Methods

* [coins_list](https://github.com/Rom1kz/comining-api/wiki/Coins-List)
* [workers_summary](https://github.com/Rom1kz/comining-api/wiki/Workers-Summary)
* [workers_hashrate](https://github.com/Rom1kz/comining-api/wiki/_new)
* [workers_list](https://github.com/Rom1kz/comining-api/wiki/Workers-List)
* workers_mining
* change_mining
* mining_list
* blocks_list

