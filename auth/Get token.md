This API call lets a user obtain a user authentication token which can be used for authenticating future API calls. Pass it as the parameter auth_token.

## Basic information

- Path: /services/api/rest/[[response format|Response]]/?method=**auth.gettoken**
- Method: `POST`
- Requires API authentication: No
- Requires user authentication: No

## Parameters

### username

- Type: `string`
- Required: Yes

This is the username or email-address of the user on the website.

### password

- Type: `string`
- Required: Yes

The password of the user.

## [[Response codes|Response codes]]

### Success result

```xml
<?xml version='1.0' encoding='UTF-8'?>
<elgg>
	<status type="integer">0</status>
	<result type="string">the_user_token</result>
</elgg>

```

### Error codes

No other codes besides the [[default error codes|Response codes#default error codes]] will be returned.
