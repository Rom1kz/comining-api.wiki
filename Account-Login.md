# Account Login

This method will be used if you developing mobile applications

Request JSON example
`{`
	`"method": "account_login"`
	`"platform": "[PALTFORM_NAME]",`
	`"push_id": "[PUSH_ID]",`
	`"device": "[DEVICE_NAME]"`
`}`

**Parametrs**
* platform - Platform name, for ex.: "ios", "android"
* push_id - Token for push messages, received by mobile application
* device - Model and android version, for ex.: Nexus 5, Android 6.0.1