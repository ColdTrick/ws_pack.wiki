The response format of you request can be influences by changing the request URL.

Supported reponse formats are:
- json
- xml
- php

## Samples

### json

Requested url: /services/api/rest/**json**/?method=system.api.list

Response

```json
{
	"status": 0,
	"result": {
		"auth.gettoken": {
			"description": "This API call lets a user obtain a user authentication token which can be used for authenticating future API calls. Pass it as the parameter auth_token",
			"function": "auth_gettoken",
			"parameters": {
				"username": {
					"type": "string",
					"required": true
				},
				"password": {
					"type": "string",
					"required": true
				}
			},
			"call_method": "POST",
			"require_api_auth": false,
			"require_user_auth": false
		},
		"system.api.list": {
			"description": "List all available API calls on the system.",
			"function": "list_all_apis",
			"call_method": "GET",
			"require_api_auth": false,
			"require_user_auth": false
		}
	}
}
```

### xml

Requested url: /services/api/rest/**xml**/?method=system.api.list

Response

```xml
<?xml version='1.0' encoding='UTF-8'?>
<elgg>
	<status type="integer">0</status>
	<result type="array">
		<auth.gettoken type="array">
			<description type="string">This API call lets a user obtain a user authentication token which can be used for authenticating future API calls. Pass it as the parameter auth_token</description>
			<function type="string">auth_gettoken</function>
			<parameters type="array">
				<username type="array">
					<type type="string">string</type>
					<required type="boolean">true</required>
				</username>
				<password type="array">
					<type type="string">string</type>
					<required type="boolean">true</required>
				</password>
			</parameters>
			<call_method type="string">POST</call_method>
			<require_api_auth type="boolean">false</require_api_auth>
			<require_user_auth type="boolean">false</require_user_auth>
		</auth.gettoken>
		<system.api.list type="array">
			<description type="string">List all available API calls on the system.</description>
			<function type="string">list_all_apis</function>
			<call_method type="string">GET</call_method>
			<require_api_auth type="boolean">false</require_api_auth>
			<require_user_auth type="boolean">false</require_user_auth>
		</system.api.list>
	</result>
</elgg>
```

### php

Requested url: /services/api/rest/**php**/?method=system.api.list

Response

```
O:8:"stdClass":2:{
	s:6:"status";
	i:0;
	s:6:"result";
	a:2:{
		s:13:"auth.gettoken";
		a:6:{
			s:11:"description";
			s:151:"This API call lets a user obtain a user authentication token which can be used for authenticating future API calls. Pass it as the parameter auth_token";
			s:8:"function";
			s:13:"auth_gettoken";
			s:10:"parameters";
			a:2:{
				s:8:"username";
				a:2:{
					s:4:"type";
					s:6:"string";
					s:8:"required";
					b:1;
				}
				s:8:"password";
				a:2:{
					s:4:"type";
					s:6:"string";
					s:8:"required";
					b:1;
				}
			}
			s:11:"call_method";
			s:4:"POST";
			s:16:"require_api_auth";
			b:0;
			s:17:"require_user_auth";
			b:0;
		}
		s:15:"system.api.list";
		a:5:{
			s:11:"description";
			s:43:"List all available API calls on the system.";
			s:8:"function";
			s:13:"list_all_apis";
			s:11:"call_method";
			s:3:"GET";
			s:16:"require_api_auth";
			b:0;
			s:17:"require_user_auth";
			b:0;
		}
	}
}
```