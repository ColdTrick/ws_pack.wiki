The API calls will report success or failure with different status codes. 
Below is an explanation as to where you can find the status code and what it represents.

The examples will use the XML output as the format, this applies to all [[response formats|Response]].

## Success example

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

As you can see under `elgg` there is an attribute `status` this contains the status code. For successfull API calls this will **always** be `0`.

## Error example

```xml
<?xml version='1.0' encoding='UTF-8'?>
<elgg>
	<status type="integer">-1</status>
	<message type="string">Method call 'system.api.listt' has not been implemented.</message>
</elgg>
```

Here under `elgg` the `status` code is `-1`, this indicates a generic error.
The `message` attribute will contain a readable explanation of the error.

### Default error codes

#### -1

This indicates a generic error, if an API call has no own error codes this is probably what you'll get.

#### -20

The user authentication token is invalid, expired or missing.

#### -30

The application API token was disabled. 

#### -31

The application API token is inactive.

#### -32

The application API token is invalid.
