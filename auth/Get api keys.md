This method allows you to get API application tokens.

## Basic information

- Path: /services/api/rest/[[response format|Response]]/?method=**auth.get_api_keys**
- Method: `GET`
- Requires API authentication: No
- Requires user authentication: No

## Parameters

### application_id

- Type: `string`
- Required: Yes

This is a unique ID to identify your application. You can make up your own unique ID, but please make it something 
which isn't easily guessed and keep it a secret.

### title

- Type: `string`
- Required: Yes

The title of your application, this will be presented to the site administrator.

### description

- Type: `string`
- Required: No

This is a description of your application, this will be presented to the site administrator.

### icon_url

- Type: `string`
- Required: No

An URL to the icon of your application, this will be presented to the site administrator in the listing of all API applications.

### application_info

- Type: `array`
- Required: No

Any additional information you wish to add to the application.

## [[Response codes|Response codes]]

