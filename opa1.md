{
    "version": "1",
    "type": "openid",
    "openid": {
	"identity": {
	    "jwks": {
                "url": "http://localhost:port/oauth2/jwks"
            }
	},
        "policy": {
            "type": "opa",
            "opa": {
                "url": "",
                "authToken": ""
            }
        }
    },
}
