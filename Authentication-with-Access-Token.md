# Client Secrets
The client_secret required for API access is specific to the Suva customer and must be created individually on mySuva.
# Token Endpoint-URLs
Production [https://api.suva.ch/kundenportal/token](https://api.suva.ch/kundenportal/token)

Staging [https://apitest.suva.ch/kundenportal/token](https://apitest.suva.ch/kundenportal/token)
# Classical Access Token Retrieval
To obtain an access token using client credentials, send a HTTP `POST` request to the token endpoint:
## Request
