# API reference
All requests to the API is http POST reqiest with JSPN body. Firstly you need get API KEY from your comining.io account ptofile. 
Request url format is http://api.comining.io/?key=[YOUR_API_KEY]

Request JSON message format:
`{"method":"[METHOD_NAME]"}`
All methods descriptions are below

Response JSON format
`{`
	`"result": true,`
	`"data": {`
		`[RESPONSE_DATA_OBJECT]`
	`}`
`}`

## Available Methods

* [account_login](https://github.com/Rom1kz/comining-api/wiki/Account-Login)
* coins_list
* workers_summary
* workers_hashrate
* workers_list
* workers_mining
* change_mining
* mining_list
* blocks_list

